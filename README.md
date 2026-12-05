# PagerMate for Icinga 2

[![Tests](https://github.com/pagermate/pagermate-icinga/actions/workflows/tests.yml/badge.svg)](https://github.com/pagermate/pagermate-icinga/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Connect Icinga 2 to [PagerMate](https://pagermate.com/) for on-call alerting, escalation and incident response. Host and service problems trigger incidents; recoveries automatically resolve the matching incident using a stable deduplication key.

**[PagerMate](https://pagermate.com/) · [Icinga integration guide](https://docs.pagermate.com/docs/icinga/) · [Documentation](https://docs.pagermate.com/docs/)**

## Requirements

- Icinga 2 with notifications enabled.
- Python 3.8 or later and a working system CA trust store. No Python packages are required.
- Outbound HTTPS access to `api.pagermate.com`.
- PagerMate API credentials and an active destination service with responders and an escalation policy.

## 1. Prepare PagerMate

Create API credentials under **Settings → API credentials**, then copy the public ID from the destination service. Enable **Allow auto resolve** on that service and configure its incident grouping and deduplication window.

## 2. Install

```bash
git clone https://github.com/pagermate/pagermate-icinga.git
cd pagermate-icinga
sudo install -o root -g nagios -m 0750 notify-pagermate.py /etc/icinga2/scripts/notify-pagermate.py
```

Examples use the Debian/Ubuntu Icinga service group `nagios`. Use your installation’s actual Icinga account/group and paths; some distributions use `icinga`.

Edit only the settings at the top of the installed script:

```python
CLIENT_KEY = "YOUR_PAGERMATE_CLIENT_KEY"
CLIENT_SECRET = "YOUR_PAGERMATE_CLIENT_SECRET"
SERVICE_ID = "YOUR_32_CHARACTER_PUBLIC_SERVICE_ID"
INSTANCE = "icinga-production"
CRITICAL_DEFAULT = False
```

Keep the configured script private and outside your checkout. `INSTANCE` must remain stable and be unique to this Icinga installation. No environment macros or separate configuration file are needed.

## 3. Configure Icinga 2

Install [`examples/pagermate.conf`](examples/pagermate.conf) in a configuration directory loaded by Icinga, for example:

```bash
sudo install -m 0644 examples/pagermate.conf /etc/icinga2/conf.d/pagermate.conf
```

The file contains host and service `NotificationCommand` definitions, one PagerMate `User`, and opt-in notification apply rules. Icinga passes five positional arguments directly to Python; it does not interpolate a shell command. The `--` delimiter also preserves check output beginning with a dash.

Add the following to each host or service that should report to PagerMate:

```icinga2
vars.pagermate = true
```

For Critical alerts on service `CRITICAL` or host `DOWN`, additionally set:

```icinga2
vars.pagermate_critical = true
```

The notification rules include both `Problem` and `Recovery`, and include the healthy states `OK` and `Up`. The single PagerMate user avoids sending one API event per individual responder: PagerMate chooses responders itself. The supplied rules send state changes without repeated reminders (`interval = 0`).

Keep existing notification rules. Enable the Icinga notification feature if needed, validate, and reload only after successful validation:

```bash
sudo icinga2 feature enable notification
sudo icinga2 daemon -C
sudo systemctl reload icinga2
```

Icinga still applies hard-state rules, downtime, acknowledgement, dependencies and notification filters. See [Icinga notifications](https://icinga.com/docs/icinga-2/latest/doc/03-monitoring-basics/#notifications) and [NotificationCommand](https://icinga.com/docs/icinga-2/latest/doc/09-object-types/#notificationcommand).

For distributed installations, install the script and commands on the node that executes notifications. Keep `INSTANCE` consistent across nodes reporting the same logical checks. With Icinga Director, create equivalent command and notification objects there rather than defining duplicate objects in files.

## Automatic resolution and grouping

```text
notify-pagermate.py NOTIFICATION HOST CHECK STATE OUTPUT [--critical true|false]
```

Use `-` for host availability; it is reserved and must not be used as a service name. Notification types and states are case-insensitive, so Icinga’s `Problem` and `Recovery` work directly.

| Event | PagerMate action |
| --- | --- |
| Service `WARNING`, `CRITICAL` or `UNKNOWN`; host `DOWN` | Trigger |
| Service `OK`; host `UP` | Resolve using the same deduplication key |
| Other notification types | Ignore |

The key hashes `INSTANCE + object type + host name + service name`. Host checks have a separate identity. State, output, severity and notification type are excluded. There is no resolve flag, incident ID or local state file. Keep the instance, names and destination service identical for problems and recoveries.

Recovery respects **Allow auto resolve**: when disabled, PagerMate records the recovery without closing the incident and the plugin returns an error explaining the setting. An unmatched recovery succeeds without creating an incident. Grouping and reopening follow the service settings; recovery targets the newest matching incident.

## Severity

| State | Default | With `--critical true` |
| --- | --- | --- |
| Service `WARNING` | Medium | Medium |
| Service `UNKNOWN` | High | High |
| Service `CRITICAL` | High | Critical |
| Host `DOWN` | High | Critical |
| Host `UNREACHABLE` | High | High |

Explicit `--critical` overrides `CRITICAL_DEFAULT`. Supplied Icinga commands select it through `pagermate_critical`. Recovery does not change the stored severity.

## Verify delivery

These commands trigger and resolve the same check. They can notify the configured service’s responders.

```bash
sudo -u nagios /usr/bin/python3 /etc/icinga2/scripts/notify-pagermate.py \
  Problem web-01 HTTP CRITICAL 'HTTP connection refused'
sudo -u nagios /usr/bin/python3 /etc/icinga2/scripts/notify-pagermate.py \
  Recovery web-01 HTTP OK 'HTTP 200'
```

## Delivery and troubleshooting

The plugin sends verified HTTPS form requests to PagerMate. It retries transient failures up to three times, with five-second attempt timeouts and one- then two-second delays. HTTP retries reuse an idempotency key; separate notifications receive separate keys. Redirects are blocked, proxy environment variables are ignored, and API secrets and raw API error bodies are never logged.

Exit `0` means delivery succeeded, a recovery had no matching incident, or the notification type was ignored. Exit `2` means invalid configuration/input, failed delivery or a recovery recorded without resolution.

If no event arrives, check the script permissions, Icinga notification history, notification feature, apply-rule assignment and user/object filters. If recovery does not close an incident, check **Allow auto resolve**, the destination service and stable check identity.

For multiple PagerMate destination services, use separately configured script copies and commands. An optional protected INI file is also supported through `--config`; see [`config/pagermate.ini.example`](config/pagermate.ini.example).

## Development

```bash
python3 -m unittest discover -s tests -v
```

Tests cover positional notifications, stable matching, severity, recoveries, protected configuration, encoding, retries, TLS failures, redirects and credential-safe error handling. They do not send events to PagerMate.

## Support and license

Visit [PagerMate Docs](https://docs.pagermate.com/) for product help or report defects through [GitHub Issues](https://github.com/pagermate/pagermate-icinga/issues).

Released under the [MIT License](LICENSE).

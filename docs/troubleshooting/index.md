---
description: "Find common OpenMeshTak installation, TAK and Meshtastic problems by symptom and jump to the fix."
---

# Troubleshooting

Find the symptom, then follow the link to the page that explains the fix.

For a quick check, open **Settings → System status**. It shows whether the database answers, how much space is left on the data disk, whether the TAK server is listening, when its certificate expires and graphs of CPU and memory for the last six hours, and the warnings and errors of the last seven days. In Docker, CPU and memory are those of the container. Warnings and errors are kept in `logs/problems.jsonl` in the data directory, so they survive a restart or crash. The page needs the permission to read the server log.

## Installation

| Symptom | Where to look |
| --- | --- |
| Core does not start | Run `docker compose logs core`. A port in use: [TAK ports](/installation/tak-ports#find-a-port-conflict). A missing, unreadable or doubled root key: [Install](/installation/#the-root-key). |
| The Web app is not reachable | [Reverse proxy](/installation/reverse-proxy#check) |
| Live server log only updates slowly | The proxy does not pass WebSocket upgrades: [Reverse proxy](/installation/reverse-proxy#check) |
| Password reset emails do not arrive | Email settings and test email: [Configure the installation](/installation/settings#general) |

## TAK apps

| Symptom | Where to look |
| --- | --- |
| No QR code on the dashboard | The TAK server needs a publicly trusted certificate: [Server certificate](/installation/settings#server-certificate) |
| Enrollment fails | Port `8446` must be reachable: [TAK ports](/installation/tak-ports#troubleshooting) |
| ATAK connects, but no Data Packages | [TAK ports](/installation/tak-ports#troubleshooting) |
| iTAK cannot list Data Packages | [TAK ports](/installation/tak-ports#different-data-package-port) |
| Apps stopped connecting after a settings change | Devices keep the old address and ports: [Changing ports later](/installation/tak-ports#changing-ports-later) |
| Apps keep disconnecting and reconnecting | "TAK client too slow" in the log: [Warnings](/installation/monitoring#warnings), [Server size and bandwidth](/installation/server-size) |
| History shows no tracks | The event did not record: [Recording](/events/live-history#recording) |
| Offline HQ cannot connect the radio | Use Chrome or Edge on Windows or Linux: [Offline HQ](/events/offline-hq#what-you-need) |

## Participants

| Symptom | Where to look |
| --- | --- |
| A setup or access link does not work | Links work once and expire. Create a new one: [Add members](/events/setup#_4-add-members) |
| The dashboard says "No active event" | The person is not a member yet, or the event is still a draft: [Set up an event](/events/setup) |
| A participant has no Meshtastic file | The event's Meshtastic configuration is not published yet: [Meshtastic](/events/meshtastic) |

## API

Every error response contains a `traceId`. Look it up under **Settings → Server log**. Status codes are explained in [API basics](/api/#errors).

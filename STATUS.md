# STATUS.md — Live Infrastructure (auto-updated)
_Last updated: 2026-05-19T03:32:29.285Z_

## Container
- **Name**: vk-crud-api-qr8u
- **Status**: exited
- **Started**: 2026-05-18T21:14:18.179970209Z
- **Resources**: 0.00% CPU | 0B / 0B | 0B / 0B net
- **Memory Limit**: 512MB
- **Port**: 4001

## App
- **Name**: crud-api-qr8u
- **Subdomain**: crud-api-qr8u.vibekit.bot
- **DB Status**: stopped
- **Health Failures**: 0
- **Last Healthy**: 2026-05-18T22:27:34.423+00:00


## Host
- **Disk**: 26G used / 30G total (84% full)

## Recent Logs (last 10 lines)
```
> crud-api-qr8u@1.0.0 start
> node server.js

Placeholder ready on port 4001
npm error path /app
npm error command failed
npm error signal SIGTERM
npm error command sh -c node server.js
npm error A complete log of this run can be found in: /home/appuser/.npm/_logs/2026-05-18T21_14_18_325Z-debug-0.log
```

## Recent Events
(none)

## Scheduled Tasks

**WARNING — Heartbeat task detected:**
- "Related" is running via heartbeat polling (~30min)
- This is unreliable: imprecise timing, burns context, runs can be missed
- ACTION REQUIRED: Migrate this to a cron job using the `cron` tool, then clear HEARTBEAT.md

---
_This file is overwritten before every agent interaction. Do not edit manually._

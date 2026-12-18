# Turbo ScrumBag: releases

## Turbo ScrumBag v2.5.2-alpha (2026-12-18)

Startup now waits up to 90 seconds for local storage. Before, desktop gave up after 15 seconds, which caused a startup failure on slow drives or busy hardware. You'll see a progress message, and desktop offers Try again.

If local storage stops unexpectedly, it now restarts by itself and sends your queued task changes again.

The desktop.log now stays under 1 MB (It will likely never reach this size unless you run the tool for multiple years).

The browser updater now retries files that Windows locks for a moment, such as during a virus scan. This protects your next update after 2.5.2.

## Turbo ScrumBag v2.5.1-alpha (2026-12-13)

- New system migration update. nothing changes for you. 
- Small MCP fix.

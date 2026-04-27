---
"viem": patch
---

Fixed memory leak in `observe()` where `listenersCache` and `cleanupCache` entries were not removed after all listeners unsubscribed.

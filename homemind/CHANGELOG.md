# Changelog

## 0.1.1

### Fixes and Improvements
- **Home Assistant WebSocket stability**: Fixed `ping`/`pong` response correlation and added a 5-minute full-discovery cooldown on rapid reconnects to avoid unnecessary full inventory refreshes.
- **Home Assistant OS Ingress compatibility**: Fixed the post-login `404: Not Found` redirect, fixed the model selector dropdown closing prematurely inside dialogs, and centralized clipboard copy handling with an Ingress/iframe-compatible fallback.
- **Fresh installation behavior**: Stopped automatically creating default AI providers or Ollama configurations on fresh installs while keeping local smart home control and scheduled tasks fully functional without an AI provider.
- **Intent resolution and control verification**: Routed personal temperature preferences to memory, added typo normalization for contextual follow-up commands, and enforced actual device state verification before reporting control success.
- **Queue metrics and local query speed**: Separated Redis `ready`, `delayed`, and `reserved` queue counts and reduced unnecessary database queries and Eloquent hydrations during local smart home queries.
- **Telegram and container startup**: Enabled automatic channel activation when saving a new bot token, prevented `telegram-poller` `spawn error` and transient API crashes, waited for MariaDB readiness before starting `ha-listener`, fixed the `s6-overlay` `user2` warning, and secured the `supervisord` Unix socket with a per-boot password.

## 0.1.0

- Initial Home Assistant App (`aarch64` and `amd64`) release.
- Added Ingress, MariaDB, Redis, Laravel Reverb, SSE chat streaming, and persistent `/data` storage support.

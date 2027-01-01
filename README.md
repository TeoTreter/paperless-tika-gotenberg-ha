# Paperless Tika-Gotenberg Home Assistant Add-on

Private Home Assistant add-on repository based on [BenoitAnastay's Tika-Gotenberg add-on](https://github.com/BenoitAnastay/tika-gotenberg-home-assistant-addon).

## Configuration

- `chromium_start_timeout`: maximum time Gotenberg waits for Chromium to start (default: `60s`).
- `chromium_auto_start`: start Chromium when Gotenberg starts (default: `false`). Keep disabled on memory-constrained systems unless early startup is specifically needed.

The add-on exposes Gotenberg on port 3000 and Apache Tika on port 9998.

## Notes

This add-on keeps the upstream Gotenberg 8.18.0 / Tika 3.1.0 build. It adds Home Assistant options for Chromium startup and fixes the Tika s6 service's `up` target. Test the build before replacing an existing installation.

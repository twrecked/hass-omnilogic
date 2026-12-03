# Release Notes — v0.2.2

Version `0.2.2` adds a dedicated binary sensor entity reporting whether the chlorinator salt cell is actively generating chlorine.

## What's Changed

- **Chlorinator Generating Binary Sensor:** Added a binary sensor (`Generating`, device class `running`) under the Chlorinator device. It reads the chlorinator's telemetry `status` bitmask and reports `on` (`Running`) when bit 2 (`0x04`) is set (power applied to cell / actively generating) and `off` (`Standby`) otherwise.
- **Availability Handling:** Marked unavailable if telemetry data or the status field is missing or malformed, avoiding false off states during communication issues.

## Upgrade and Verify

1. Update to `0.2.2` in HACS, or run `./scripts/install go /path/to/homeassistant/config`, then restart Home Assistant.
2. Check your pool's Chlorinator device in Home Assistant to confirm the new `Generating` binary sensor entity appears.

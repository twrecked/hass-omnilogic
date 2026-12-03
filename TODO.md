# TODO

## Chlorinator Power & Energy Tracking (Spring Investigation)

### Background
The `Generating` binary sensor introduced in v0.2.2 tracks when power is actively applied to the salt cell (`status & 0x04`). This enables virtual power modeling using `phantom_power` (e.g. associating active generation with an estimated wattage).

The Hayward app displays diagnostic cell voltage (V) and current (A). If these electrical values are exposed in the cloud responses, we can derive dynamic cell power directly (`P = V × A`) and integrate it into energy (kWh).

### Verification Steps (When Pool Opens in Spring)
1. **Inspect Cloud Telemetry:**
   - Download the Home Assistant diagnostics file or log the raw `Chlorinator` dictionary from `coordinator.data` under two conditions:
     - While actively chlorinating (panel/app shows generating, binary sensor `on`)
     - While standby/idle (binary sensor `off`)
   - Check whether voltage and amperage fields are present in the standard periodic cloud telemetry payload, or if they require a dedicated on-demand diagnostics call (e.g., equivalent to local API `get-filter-diagnostics` / chlorinator diagnostics).

2. **Evaluate Cell vs. Mains Power:**
   - Note that cell voltage and amperage reflect DC output across the electrolytic cell (e.g., ~22–25 V DC at 3–6 A DC).
   - `V × A` represents cell power consumption, which excludes controller standby draw and transformer/rectifier efficiency losses (~15–25%).
   - If tracking AC wall energy for utility monitoring, calibrate `phantom_power` against measured mains power (e.g., whole-home monitor or dedicated energy clamp) when generating.

3. **Potential Implementation:**
   - If voltage and amperage exist in standard telemetry:
     - Add `OmniLogicCellVoltageSensor` (V) and `OmniLogicCellCurrentSensor` (A).
     - Add derived `OmniLogicCellPowerSensor` (W) reporting `V × A` when generating and `0 W` when standby/disabled.
   - If not in standard telemetry:
     - Continue using `phantom_power` driven by the `Generating` binary sensor.

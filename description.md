## Fix: Time scale getLabelForValue ignores unit-specific displayFormats

### Problem
`TimeScale#getLabelForValue` always used `displayFormats.datetime`, even when a specific
time unit (e.g., `day`, `month`) was configured. This caused incorrect labels that did
not respect user-defined unit formats.

### Solution
Updated `getLabelForValue` to prefer the display format matching the resolved scale unit,
falling back to `datetime` when unavailable.

### Tests
Added a unit test in `scale.time.tests.js` that:
- Fails before the fix by expecting a unit-specific format
- Passes after the fix by validating correct formatting

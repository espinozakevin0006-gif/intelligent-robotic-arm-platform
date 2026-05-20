# Buck Converter + First Motion Bring-Up Checklist

## Stage 1 — Buck Converter Validation
- [ ] PSU unplugged before wiring
- [ ] PSU +V connected to buck IN+
- [ ] PSU -V connected to buck IN-
- [ ] Measure buck OUT+ to OUT-
- [ ] Adjust output to 5.00V before connecting electronics
- [ ] Verify stable 5V output

## Stage 2 — Common Ground Validation
- [ ] PSU -V
- [ ] Buck OUT-
- [ ] ESP32 GND
- [ ] A4988 GND
- [ ] Confirm all grounds share common reference

## Stage 3 — A4988 Power Bring-Up
- [ ] Motor connected to 1A/1B/2A/2B
- [ ] Capacitor across VMOT and GND confirmed
- [ ] PSU +V connected to VMOT
- [ ] PSU -V connected to motor GND
- [ ] ESP32 USB/logic powered
- [ ] No loose wires

## Stage 4 — First Motion Test
- [ ] Upload stable firmware
- [ ] Power logic first
- [ ] Power motor rail second
- [ ] Observe motor behavior
- [ ] Check driver temperature
- [ ] Check motor temperature
- [ ] Verify no ESP32 resets
- [ ] Log result

## Stop Conditions
Stop immediately if:
- smoke
- burning smell
- clicking PSU
- ESP32 resets repeatedly
- A4988 overheats
- motor vibrates violently
- wiring gets hot

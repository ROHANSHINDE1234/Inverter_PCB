# Rev B — planned changes (do NOT apply to Rev A)

## Architecture
- Replace Blue Pill with bare STM32F103 + 8 MHz crystal + SWD header
- Remove primary-side MCU isolation (PS1 + LM317 + Stage 1 optos); MCU on GNDPWR
- New transformer: larger core/bobbin for higher power
- Auxiliary winding on the new transformer to power the Stage 2 drivers (replaces PS2 B1212S)

## Firmware-related hardware
- H-bridge on TIM1 pins (CH1/CH1N, CH2/CH2N) for SPWM with hardware dead time
- BKIN (PB12) as hardware fault input

## Safety / robustness
- Stage 1 SD control so the push-pull can't turn on while the MCU is in reset
- PA1 (EN) 10k pull-down
- Over-current sensing and protection; low-battery cut-off
- Output voltage feedback for closed-loop control
- 100 V push-pull MOSFETs (IRF3205 drain peak ~51 V vs 55 V rating)

## Known limits of Rev A
- Bus voltage drops when the battery falls below ~12.3 V (LM2596 needs 1.5 V headroom)
- Square-wave firmware must NOT drive 230 V loads on the ~364 V doubler bus

- Bus overvoltage protection (LM2596 failing short would push the bus to ~490 V at 14.4 V input)
- Move to SMD packages (D2PAK MOSFETs, IR2110S SOIC-16 with new symbol, SMD electrolytics)
- Stage 2 optos: SMDIP-8 Clearance8mm footprint or a slot between pad rows
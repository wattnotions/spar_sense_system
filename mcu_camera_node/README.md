# MCU Camera Node PCB

## Programming

The STM32N657 MCU is programmed and debugged over SWD using a 6-pin Tag-Connect TC2030 footprint on the PCB.

- **Programmer / Debugger:** [STLINK-V3SET](https://www.st.com/en/development-tools/stlink-v3set.html)
- **Programming Cable:** [Tag-Connect TC2030-CTX-STDC14 (6-pin Plug-of-Nails™ to 14-pin STDC14)](https://www.tag-connect.com/product/tc2030-ctx-stdc14-for-use-with-stm32-processors-with-stlink-v3?utm_source=chatgpt.com)
- **Altium Footprint Library:** [`Libraries/TC2030/TC2030.PcbLib`](Libraries/TC2030/TC2030.PcbLib) — use the `TC2030-IDC` (legged) footprint for this cable.

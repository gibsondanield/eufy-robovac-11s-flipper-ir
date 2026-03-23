# Eufy RoboVac 11S — Flipper Zero IR Remote

A working `.ir` file for controlling the **Eufy RoboVac 11S** with a [Flipper Zero](https://flipperzero.one/).

## Installation

Copy `eufy_11s_pronto.ir` to `/ext/infrared/` on your Flipper Zero, then open it via **Infrared → eufy_11s_pronto**.

## Buttons

| Button | Function |
|---|---|
| `30min_Clean` | 30-minute timed clean |
| `Return_Home` | Return to charging dock |
| `Full_Clean` | Full auto clean until battery low |
| `Pause` | Pause / stop cleaning |
| `Spot_Clean` | Spiral clean one spot |
| `Edge_Clean` | Clean along walls |
| `Forward` | Move forward |
| `Backward` | Move backward |
| `Spin_Left` | Spin left in place |
| `Spin_Right` | Spin right in place |
| `Boost_Suction` | Cycle suction power: Standard → BoostIQ → Max |

> **Missing:** Power and Schedule/Timer buttons — these require capturing from a physical remote using Flipper's **Learn New Remote** feature.

## Technical Details

- **Protocol:** Custom (non-NEC), proprietary Eufy timing
- **Carrier frequency:** 38 kHz
- **Duty cycle:** 50% ← this is the critical detail; 33% and 100% do not work
- **Source:** Pronto hex captures from [indykoning's ESPHome gist](https://gist.github.com/indykoning/9033954e25c21db73352c183580c4769), decoded to raw µs timings

## Notes

- The Flipper's IR LED is on the **top edge** — point it at the robot's front IR receiver
- `Full_Clean`, `Return_Home`, and `Pause` may need to be pressed **2–3 times quickly** to register
- Tested and working on a RoboVac 11S with Flipper Zero firmware 1.3.4

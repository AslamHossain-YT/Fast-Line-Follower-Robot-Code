# How the code works

`PID_LINE_FOLLOW_CODE.ino` is a lightweight PID line follower for a 6-sensor IR array wired directly to 6 analog pins (A0–A5) — no multiplexer needed, unlike the 8/14-channel builds in this channel's other repos. Designed for the small "LFR Chassis" kit described in the comment at the top of the file.

## Pins
| Role | Pin |
|---|---|
| Right motor forward/backward | 7 / 4 |
| Left motor forward/backward | 3 / 2 |
| Right/left motor speed (PWM) | 6 / 5 |
| 6 IR sensors | A5 (leftmost, from top view) down to A0 (rightmost) |
| Buttons 1–4 | 8, 9, 10, 11 |
| LEDs | 13, 12 |

## Reading the sensors — `read_sensor()`
Each of the 6 sensors is read with `analogRead(i)` and thresholded against `threshold[i]` (default 300 for all, but **you must tune this per sensor** — see below) to get a 1 (line) / 0 (no line) value. `sensor_sum` counts how many sensors see the line, and `line_position` is a weighted sum (sensor 0 → weight 1 … sensor 5 → weight 6) used to compute `calculated_pos = line_position / sensor_sum`, a single number for where the line currently is across the array.

## The PID loop — `Line_Follow()`
- `error = center_point (3.5) - calculated_pos`
- `PID = error*kp + kd*(error - previous_error)`
- `right_motor = right_motor_speed - PID`, `left_motor = left_motor_speed + PID`

**Junction / turn handling**, checked every pass:
- If the rightmost sensor sees the line but the leftmost doesn't (or vice-versa) just before the line disappears, it remembers that as a pending left/right turn (`turn_value`).
- If **all 6 sensors go white** (line lost) — it executes the remembered turn: spins in that direction until the two middle sensors see the line again. With no remembered direction it does a default U-turn.
- If **all 6 sensors go black** (a thick cross/stop section) — it waits briefly, re-checks, and if still all black it stops the motors (treats it as a finish line); if it turns out to have been a T-junction instead (sensors go back to all-white), it defaults to turning right.

## The 4 buttons — `loop()`
- **Button 1** → starts `Line_Follow()` (blinks LED12 a few times first as a warning).
- **Button 2** → a straight-line motor test: runs both motors for 3 seconds so you can check they're both the same speed/direction.
- **Button 3** → stop mode (motors off, LED12 on).
- **Button 4** (via button3 toggling) → `display_analog_value()`, printing the 6 raw analog readings to Serial — use this to find each sensor's black/white readings.

## Before you run it
1. Wire the 6 sensors to A0–A5 in order (rightmost sensor → A0, leftmost → A5, viewed from the top).
2. Use Button 4 (or `display_analog_value()`) to read each sensor's analog value on black and on white.
3. Set `threshold[i] = (max + min) / 2` for **each** of the 6 sensors individually (the default of 300 for all 6 is just a placeholder).
4. If your sensors read *high* on white and *low* on black (opposite of what this code assumes), swap the `> threshold` comparison in `read_sensor()` as the inline comment there explains.
5. Tune `kp` (recommended range 50–90) and `kd` to adjust steering aggressiveness vs. smoothness.

This is a basic PID line follower — not built for maze-style competition tracks without further changes (see the file header for contact details if you want help extending it).

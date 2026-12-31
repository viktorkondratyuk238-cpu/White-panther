# ELRS Lite to 3 PWM outputs

*For the BetaFPV ELRS Lite flat V1.2 in the White Panther. This has not been tested on this exact board, so do it on the bench first, with no prop.*

## What you need

- The receiver, a 5 V supply and one spare servo
- Soldering iron and thin wire
- ELRS radio, plus a phone or laptop with WiFi

## 1. Check the boot pad

1. With power off, bridge the small fifth pad to GND.
2. Power on. A **solid** LED means flashing mode, so this is the boot pad (GPIO0).
3. Power off and remove the bridge. If the LED blinked normally instead, stop and check the pad.

## 2. Update and bind

Flash current ELRS with ExpressLRS Configurator, using the BetaFPV Lite target and the same major version as your radio. Set your binding phrase and check that it connects.

## 3. Open the hardware page

1. Turn the radio off and power the receiver. After about 60 seconds it starts WiFi.
2. Join **ExpressLRS RX** (password `expresslrs`).
3. Open `http://10.0.0.1/hardware.html`. On newer versions, look for **Hardware Layout**.
4. **Screenshot the whole page** before changing anything.

## 4. Remap the pins

| Setting | Change to |
| --- | --- |
| Serial RX pin | empty |
| Serial TX pin | empty |
| Button pin | empty, if it shows 0 |
| PWM output pins | `1,3,0` |

Save and reboot. This gives:

| Output | Pad | Channel | Goes to |
| --- | --- | --- | --- |
| 1 | TX | CH1 | Left servo |
| 2 | RX | CH2 | Right servo |
| 3 | Boot | CH3 | ESC |

## 5. Set the outputs

Open the WiFi page again (the **Model** tab on 3.x, **Connections** on 4.x), or use **Output Mapping** in the ELRS Lua script.

- All three at **50 Hz**, on CH1, CH2 and CH3
- CH3 failsafe at **988 µs** (motor off)
- CH1 and CH2 failsafe at **1500 µs** (centre), adjusted to your trim later

## 6. Test

1. Power off. Connect the servo signal to TX, power on and move CH1. Repeat for RX and the boot pad.
2. Connect both servos and the ESC, then power cycle several times. It must start every time.
3. Turn the radio off and check that the motor stays off.

## If something goes wrong

- **Won’t start with the ESC connected:** the ESC is probably holding the boot pad low. Move the ESC to RX or TX and put a servo on the boot pad, then change the channels to match.
- **Servo twitches at power-on:** normal for this chip. Keep the prop clear.
- **No PWM settings appear:** recheck the pin fields. If they still don’t appear, use the Happymodel EPW6 instead.
- **Want it back to normal:** restore the values from your screenshot, or reflash over WiFi.

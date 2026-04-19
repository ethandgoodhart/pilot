# pilot

BLE HID firmware for an ESP32-S3 that turns it into a wireless mouse + keyboard + media-key combo for iOS (and any other host that speaks Bluetooth HID). Includes a Python REPL for driving it over USB serial while you iterate.

## What's in here

| File | What it does |
| --- | --- |
| [`esp32-pilot.ino`](esp32-pilot.ino) | Arduino sketch. Advertises as `pilot-2`, exposes a BLE HID device (absolute mouse, keyboard, consumer/media) plus a Nordic UART Service (NUS) command channel. |
| [`mouse_control.py`](mouse_control.py) | Tiny Python REPL that talks to the ESP32 over USB serial using the same command grammar the BLE NUS channel accepts. Handy for testing without a phone app. |

## Hardware

- **Board:** Seeed Studio XIAO ESP32-S3 (Sense works too)
- **FQBN:** `esp32:esp32:XIAO_ESP32S3`
- **Status LED:** onboard (GPIO 21, active-LOW) — flashes while waiting, solid while connected

## Build & flash

Requires the Arduino ESP32 core **3.x**.

```bash
arduino-cli compile --fqbn esp32:esp32:XIAO_ESP32S3 esp32-pilot.ino
arduino-cli upload  --fqbn esp32:esp32:XIAO_ESP32S3 --port /dev/cu.usbmodem2101 esp32-pilot.ino
```

Or just open the `.ino` in the Arduino IDE, pick **XIAO_ESP32S3**, and hit upload.

On first boot the device advertises as `pilot-2`. Pair it from iOS **Settings → Bluetooth** (no PIN — just-works pairing). The status LED goes solid once connected.

## Driving it from your laptop

```bash
pip install pyserial
python3 mouse_control.py            # defaults to /dev/cu.usbmodem2101
python3 mouse_control.py /dev/cu.usbmodem1101   # or pass a port explicitly
```

You'll drop into a `>` prompt. Anything you type is forwarded to the ESP32 and echoed back with the device's response.

## Command grammar

The same commands work over **USB serial** and the **BLE NUS** channel (`6E400001-…`), one command per line, terminated by `\n`.

### Mouse (absolute; `x`, `y` are 0–100 percentages)

```
click x y          move to (x,y) and click
move x y           move cursor to (x,y)
press x y          press and hold at (x,y)
release            release the mouse button
scroll v [h]       one scroll tick  (±127; positive = up/right)
swipe dir [amt]    multi-step gesture (dir = up|down|left|right, amt = 1–100)
```

### Keyboard

```
type hello world       type a literal string
key enter              named keys: enter, space, tab, esc, backspace, delete,
                       arrows, home, end, pageup, pagedown, capslock,
                       insert, f1–f24
key cmd+space          modifiers: ctrl / shift / alt / gui|cmd (chainable)
```

### Media / consumer control

```
play | pause | next | prev | stop
volup [n] | voldown [n]      (optional repeat count, 1–100)
mute
```

### iOS shortcuts (sent as modifier+key combos)

```
home              go to home screen
spotlight         open Spotlight search
appswitcher       open app switcher
screenshot        take a screenshot
undo | redo | copy | paste | cut | selectall | find
newtab | closetab | refresh | dock | keyboard
lock              lock the screen
```

### Meta

```
status             report connection state
help               print a short command reference
```

Any unknown command returns `ERR unknown: <cmd>`. Every successful command returns `OK …` so you can script against it.

## BLE command channel (NUS)

The ESP32 also exposes a Nordic UART Service so an app (e.g. an iOS client) can send the same commands over BLE without the USB cable:

| UUID | Role |
| --- | --- |
| `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` | Service |
| `6E400002-B5A3-F393-E0A9-E50E24DCCA9E` | **RX** (write commands here) |
| `6E400003-B5A3-F393-E0A9-E50E24DCCA9E` | **TX** (subscribe for responses) |

Commands are written as UTF-8 bytes with a trailing `\n`. Responses are pushed via notifications on the TX characteristic.

## Notes

- The HID report descriptor uses an **absolute** mouse (0–10000 logical range) so `click 50 50` always means dead-center, regardless of where the cursor was. This is what makes it predictable to automate.
- NUS is created **before** `hid->startServices()` is called — doing it the other way around leaves the GATT database in a state where iOS stops recognising the HID service. If you refactor `setup()`, keep that ordering.
- Supervision timeout is bumped to 4 s on connect to ride out brief radio interference.

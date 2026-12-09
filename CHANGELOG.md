# Changelog

All test versions of LSapp. Installers are on the [Releases](https://github.com/Lupson665/LSapp/releases) page.

## 0.000.9 (test version)

- Bigger boards: Mega 2560, WeAct RA4M1, UNO R4 Minima and Pico / Pico 2 can now have up to **256 buttons and 256 lamps** (was 64 / 64). 74HC165 and 74HC595 chains on these boards can have up to 32 chips. Nano and Pro Micro stay at 64 / 64.
- New element **74HC4067 – mixed buttons / potentiometers**: one multiplexer, every channel gets a role – B button, P potentiometer or - unused.
- Encoders on board pins are read in the background (timer interrupt), so fast turning no longer loses steps while the board is busy with an OLED, a long 74HC595 chain or a 7-segment display. Encoders on a PCF8575 are read as before.
- New **LSapp WASM module (v7)**: it uses far less of the memory MSFS shares between all add-ons, so many boards no longer cause an "OUT_OF_BOUNDS" error. The installer updates the module – close MSFS before updating.
- New element **DM13A / MBI5026 chain** (Lupson Simulation LS DM13A board): 16 lamps per board, no LED resistors needed (the chip sets the current with REXT), boards chained OUT → IN with a 1:1 cable. Up to 4 boards on Nano / Pro Micro, 16 on Mega, WeAct RA4M1, UNO R4 and Pico. EN on a PWM pin dims the chain (LED brightness). Lamps 1–16 = board 1 OUT0–OUT15. Switching an existing 74HC595 chain to this element keeps the assignments.
- LSboard firmware **v10** is built into LSapp. Boards with older firmware keep working; flash them again to get the new limits, the background encoders, the mixed 74HC4067 and the DM13A / MBI5026 element.
- Board configurator: the board drawings are now shown from the front (component side) with the USB connector at the bottom. The **WeAct RA4M1 drawing is fixed**: the two pins of each pair were swapped and some power rows were missing – if you wired a WeAct by the old drawing, check the wires.
- Fix: lamps and backlights stayed on after MSFS was closed when MSFS did not send its quit message (closing the window, hang on exit). LSapp also watches the MSFS process now and switches all outputs off; when LSapp exits it switches off all lamps (also 65–256 and the second LED chain).
- New **Backlight STOP** button in the main window and in the tray menu: the backlight of all boards goes off (BL element, Brakes screen and dial lighting), whatever MSFS sends. Lamps keep working. Not saved – after a restart of LSapp the backlight follows MSFS again.
- **Assignments follow their channels**: when you change a board in the Board configurator (a mux channel from button to potentiometer, an element added in the middle of the list, more chips in a chain…), LSapp moves the assignments with their physical channels in all aircraft rules, button groups and calibration. If a channel disappears, LSapp lists the assignments that will be removed and asks first. Backups: *.bak_remap.
- Fix: "SimConnect exception 25 (ILLEGAL_OPERATION)" when a flight was loaded.
- The tray status shows the active aircraft rule ("Aircraft rule: …"); "No rule for this aircraft" appears only when an aircraft is loaded and no rule matches.

## 0.000.8 (test version)

- New boards: **WeAct RA4M1** (all pins usable, named like on the board: P100, P101…) and **Arduino UNO R4 Minima**. LSapp finds a running RA4M1 board by itself – no port needed – and installs the USB driver for the upload mode the first time (Windows asks for permission).
- **Install bootloader…** (Flash LSboard firmware, WeAct RA4M1): a new WeAct board comes without the Arduino bootloader. LSapp now installs it itself – hold BOOT, press RESET, release BOOT, click OK. No other program is needed.
- Board configurator: a **drawing of the board** next to the elements. It shows which pins are used and which are free; click a pin to put it into the pin field.
- "Read more…" for the elements now has pictures and wiring diagrams.
- **Getting started** guide for a new cockpit (opens by itself on the first start without boards), a **Help ▾** menu in the main window, and short tips in the windows (turn them off in Help ▾).
- LSapp now installs into **C:\Program Files\LSapp** ("Install for me only" is still offered). Your boards, assignments and settings are kept in **%LOCALAPPDATA%\Lupson Simulation\LSapp**; on the first start LSapp copies them there from the old program folder. New tray menu item **Open data folder**.
- Board configurator: when a board has a COM port but sends nothing, LSapp suggests unplugging its USB cable and power supply.

## 0.000.7 (test version)

- Fix: Arduino Mega 2560 clones (CH340) could not be read or written in the board configurator (`No answer to @INFO`, `@CLEAR -> no answer`). When the port opens, LSapp now ignores old data left from before the board's reset and waits until the board has really started, so commands no longer reach the bootloader.
- The serial port is opened like in Arduino IDE (DTR and RTS on).
- Board configurator: "Read board" asks the board up to 3 times.

## 0.000.6 (test version)

- PCF8575 expanders are now optional in the firmware ("PCF8575 (I2C expander)" in "Flash LSboard firmware").
- "Flash LSboard firmware": the options (OLED, 7-segment, motors, PCF8575) start unchecked - tick only what the board uses. Choices saved earlier are kept.
- "Flash LSboard firmware": USB ports are listed first, so the main-board COM1 is no longer picked by default. The empty LSboard.ino field says that the firmware built into LSapp is used.
- A freshly flashed board is announced ("New board ... on COMx"); click it to open the board configurator.
- Board configurator: shows which parts the firmware was built without, and what a board sent when it does not answer.
- Remove a board: right-click its tab in the main window -> "Remove board" (names and expressions can be deleted or moved to another board).
- New board ID in the board configurator: add it as a new board, or let it replace an existing board.
- A board connected over portless USB (HID) is no longer searched again on its COM port.

## 0.000.5 (test version)

- Portless USB connection (HID), test version, Pro Micro / Leonardo only: option "Portless USB (HID)" in "Flash LSboard firmware". LSapp then talks to the board without a COM port ("Port: USB (HID)"). The COM port stays for the board configurator and flashing.
- USB joystick buttons are now optional ("Joystick buttons (1-32)", off by default). With no axes and no buttons the board is not a joystick at all.
- Board configurator shows what the firmware has: joystick axes and buttons, portless connection.

## 0.000.4 (test version)

- USB joystick axes: choose 1-8 axes when flashing the firmware (Pro Micro / Leonardo). Axis 1 = potentiometer 1, axis 2 = potentiometer 2...
- Board package import: new column "Into your rule" - names can be imported into the rule of another aircraft (e.g. Fenix names into a Boeing rule).

## 0.000.3 (test version)

- Automatic updates from GitHub (only versions approved by the author).
- Import of MobiFlight boards (.mfmc) and MobiFlight profiles (.mfproj).
- Board packages (.lspack): export / import boards with their assignments.
- Save / load board layout to a file (.lsboard) in the board configurator.
- New aircraft rule can start with row names copied from another rule.

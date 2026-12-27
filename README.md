# TX500 Remote - Testdrive

<img src="icon.png" width="96" align="right" alt="">

A remote control for the **Lab599 TX-500MP** and the **TX-500 Discovery**, for **Android** and **Windows**. It talks
to the radio over the Lab599 CAT protocol, in the style of the radios' own blue LCD, with a layout for each model.

> **This is a beta (0.9.6).** It controls a transmitter. Read [Safety](#safety) before the first test, and
> [What has not been tested yet](#what-has-not-been-tested-yet-please-help) to see where your help is wanted.

By HB9DUT. Not affiliated with, endorsed by, or supported by Lab599. This repository holds the documentation
and the downloads only; the source code is private.

<p align="center">
  <img src="screenshots/main.png" width="250" alt="TX-500MP connected over Bluetooth, receiving on 7.195.400 LSB">
  <img src="screenshots/settings.png" width="250" alt="Settings window of the VOX key">
  <img src="screenshots/mode.png" width="250" alt="Mode window with direct choice of the mode">
</p>
<p align="center"><sub>TX-500MP over Bluetooth: the display, a settings window (long press on VOX) and the mode choice (long press on MODE).</sub></p>

## Download

Get these files from the [Releases](../../releases) page. The SHA-256 checksums are in the release notes;
compare them after the download if you like.

| Platform | File |
|---|---|
| Android | `TX500Remote-0.9.6-beta.apk` |
| Windows 10 / 11 (64 bit) | `TX500Remote-Setup-0.9.6-beta.exe` |

## Requirements

- **Android:** Android 7 or newer, a 64-bit ARM phone (practically every phone of the last years). Tested on a
  Pixel 9 Pro.
- **Windows:** Windows 10 (version 2004) or Windows 11, 64 bit. No administrator rights needed.
- A **TX-500MP** or a **TX-500 Discovery** and one of these connections:
  - **Bluetooth:** TX-500MP with a DIY599 **LiNK500MP-MK2** or **LiNK500MP-MK3** in
    **mode 3** (Bluetooth to radio CAT).
  - **Other Bluetooth serial (SPP) adapters** (Android only): can be chosen by hand, see [Connect](#connect).
    This is provided **as is and not supported**: only the LiNK500MP is supported.
  - **USB:** the radio's own USB cable (TX-500MP and Discovery), or the LiNK500MP-MK2 over USB-C. A phone
    needs USB host (OTG) support and a suitable cable.
- On the radio, menu **36 "CAT Protocol"** set to **LAB599** (not TS2000).
- A valid amateur radio licence: see the [licence](#licence).

## Install

### Android

1. Download the APK on the phone (or copy it there).
2. Open it. Android asks to allow installing apps from this source (browser or file manager): allow it.
   Google Play Protect may warn about an app it does not know; choose *Install anyway*.
3. Start **TX500 Remote**. The display shows a dozing radio while you are not connected.

An update installs over the old version without losing settings. To remove the app: *Settings > Apps >
TX500 Remote > Uninstall*.

### Windows

1. Download `TX500Remote-Setup-0.9.6-beta.exe` and run it.
2. The installer is **not code-signed**, so Windows SmartScreen may say "Windows protected your PC": click
   *More info*, then *Run anyway*.
3. Read and accept the licence agreement. The program is installed for your own user (no administrator
   rights); the installer also offers an installation for all users, a Start menu entry and, if you like, a
   desktop icon.
4. Start **TX500 Remote**. To remove it: *Settings > Apps > Installed apps > TX500 Remote > Uninstall*.

An update installs over the old version.

### Update notice and privacy

At every start the app asks GitHub whether a newer version has been released here: one request to the GitHub
API (`api.github.com`) that carries the installed version. If there is a newer one, a dialog says so and links to
the release page; nothing is downloaded or installed by itself. Without internet the check fails silently and
the app works as usual. Like any visit to a web page, GitHub sees this request and your IP address (see
GitHub's privacy statement). Apart from this check the app uses no internet connection and collects nothing;
the radio is controlled over Bluetooth or USB only.

## Connect

**To choose the link, long press on the logo ("TX500 REMOTE") at the top; on a PC, press and hold the left mouse
button on it.** This opens the link menu.
On Android the choices are **USB (automatic)**, **Bluetooth (automatic)** and **Bluetooth (choose device…)**; on Windows they are
**Bluetooth (automatic)** and **the COM ports** of the PC, which you pick by hand. The same dialog shows the
installed version at the bottom.

- **Bluetooth:** pair the phone with **`LiNK500MP`** in the Android Bluetooth settings first (the LiNK500MP
  must be in mode 3). The app then finds it by name. Android asks for the *Nearby devices* permission the first time.
- **Other Bluetooth adapters (Android):** pair the adapter in the Android Bluetooth settings, then choose
  **Bluetooth (choose device…)** and pick it from the list of paired devices that offer a serial port (SPP; name and address are shown). The
  choice is remembered. The app only accepts the device if the radio answers its identity request; otherwise the
  connection fails with a message. **As is, not supported:** only the LiNK500MP is supported. Support for
  another adapter is only possible if the hardware is made available to me.
- **USB:** plug the cable in, long press on the logo and choose **USB (automatic)**, then tap the connect switch. Android asks once for
  permission to use the USB device. When you plug the radio's cable in, Android also offers TX500 Remote in
  its list of apps.

- **Windows, USB:** connect the radio (or the LiNK500MP-MK2 over USB-C), look up its COM port in the Device
  Manager (*Ports (COM & LPT)*; the MK2 shows several ports, the CAT one answers to the radio, the other ones are
  GPS and TNC), and choose that port in the link menu (press and hold the left mouse button on the logo). The choice is remembered. Install the driver of the USB chip
  first if Windows does not offer a COM port (FTDI for the radio's own cable on the TX-500MP and the
  Discovery, Silicon Labs CP210x for the LiNK500MP-MK2).
- **Windows, Bluetooth:** pair the PC with **`LiNK500MP`** in the Windows Bluetooth settings (the LiNK500MP in mode 3).
  Windows then creates two "Standard Serial over Bluetooth" ports; "Bluetooth (automatic)" tries them and keeps
  the one that answers. If it does not find the right one, choose the first of the two COM ports by hand.

Tap the **connect switch** at the top left. Next to it you see the link and the radio model
(**TX-500MP** or **TX-500 Discovery**); the layout follows the model by itself. The app accepts only
these two radios (`ID505` and `ID500`); anything else, such as the TS2000 protocol, is refused with a message.
The radio's clock is set from the phone once per connection and read back to check it.

## Using it

- **Frequency:** turn the **rotary knob** (on a PC also with the **mouse wheel** over the knob); each click
  changes the frequency by the tuning step. **STEP + / -**
  changes the step (10 Hz to 1 MHz), an arrow under a digit shows it.
- **Type a frequency:** tap on the frequency in the display and enter it: `7.074` is read as MHz, `7074`
  as kHz, longer numbers as Hz (0.5 to 54 MHz). It goes to the active VFO.
- **Bands:** **BAND + / -** goes to the next band (160 m to 6 m). The Discovery uses its own band keys; on the
  TX-500MP the app sets the frequency and returns to the last frequency and mode you used on that band (on the
  first visit a usual frequency, in SSB with the usual sideband). A **tap on the word BAND** opens the band list.
- **Keys:** a **short press** switches or acts, a **long press** opens a settings window with sliders (keys
  with such a window have a small dot).

  | Key | Short press | Long press |
  |---|---|---|
  | VOX, MON, NR, NB, CMR, NF | on / off | settings (gain, delay, level, type) |
  | AGC | default time constant of the mode (CW 5, others 3) | time constant 1 to 10 (greyed in DIG: the radio sets it) |
  | FIL | next filter | filter choice |
  | MIC / DIG / KEY | opens the window of the mode: mic level, DIG level (DIG), keyer speed (CW) | same |
  | PRE / ATT | PRE on / off | ATT on (PRE and ATT exclude each other) |
  | RF | 100 | RF gain |
  | SQL | squelch off / last value | squelch level 0 to 100 (0 = open) |
  | MODE | next mode | direct choice of the mode |
  | VFO (Discovery) | VFO A / B | copy the active VFO into the other one |
  | SPLIT (Discovery) | split on / off | |
  | CTCSS (TX-500MP) | on / off (FM only) | tone |
  | DIF | on / off | |
  | PWR | minimum / maximum power | power slider; on the TX-500MP also the tune power (5 to 50) |
  | TUNE (TX-500MP) | tune (**the radio transmits**); again while tuning: stop | tuner bypass (while the radio transmits: only stops a tuning run) |
  | BAND + / - | band up / down | (tap on the word BAND: band list) |
  | MEM | memory channels 00 to 99 | |

  Functions that do not exist in the current mode are greyed out (for example VOX and CMR in CW). The
  TX-500MP has no CAT command to switch VFOs, so the MEM key takes the place of the VFO key there; on the
  Discovery MEM sits where the TX-500MP has TUNE.
- **Memory channels (MEM):** the list shows frequency, mode and PRE/ATT of the channels 00 to 99, read from the
  radio. A tap on a channel puts it into the VFO; a tap on a free channel stores the current frequency, mode and
  PRE/ATT (after asking); a long press offers store and erase. Every write is read back to check it. The radio
  stays in VFO mode.
- **AF** slider: volume 0 to 100; a long press on the label mutes.
- While transmitting, the display shows the output power on the meter, and the SWR with its value.
- **While the radio transmits, some controls do nothing:** the power slider and the PWR key, MODE, the rotary
  knob, typing a frequency, BAND, VFO, SPLIT, the memory channels, and starting the tuner or setting it to
  bypass. This is on purpose. A running tuning can always be stopped with TUNE.
- The display stays on while connected and dims after 60 s without touch; the first touch only wakes it.
- A **long press on the display** shows the CAT log (every command and answer), which helps with bug reports.

## Safety

This app controls a transmitter. Please read this before the first test.

- Test with a **dummy load** and the power set to **10 %** first.
- The only key that makes the radio transmit is **TUNE** on the TX-500MP (the tuner sends a short carrier).
  The app never sends the transmit command on its own, not even while connecting.
- DTR and RTS of a USB serial port are forced off, because some drivers switch them on and that keys the radio.
  The app checks this when it opens the port and refuses a port where it cannot confirm it.
- The app switches the transmit tone off and goes back to receive (`TO0;RX;`) when it connects, disconnects, goes
  to the background or loses the link. While it searches for the radio (USB on Android, "Bluetooth (automatic)" on
  Windows) every port it tries gets this command too.
- A tuning run is stopped after 15 s at the latest, also one that you started at the radio while the app is
  connected. It is also stopped when you disconnect, close the app or switch to another app. On Windows a window
  that only loses the focus keeps running; minimising or closing it stops the tuning.
- While the app is in the background it sends nothing; what you pressed just before is dropped, not sent later.
- While the radio transmits, the app does not change power, mode or frequency (see [Using it](#using-it)).
- If the link breaks while the radio transmits, the app can no longer reach it: keep the radio's own controls
  in reach.
- You are responsible for operating your station within the rules of your licence.
- Always remember: The DUT in HB9DUT stands for "Device Under Test" 😁

## What has not been tested yet (please help)

Confirmed on real radios so far: connecting over Bluetooth and USB (TX-500MP and Discovery), polling, tuning,
the keys PRE / ATT, AGC, SQL, DIF and the BAND keys of the Discovery, the settings windows of VOX, NR, NB,
CMR and MON, the mic and DIG levels, and on the TX-500MP TUNE, the tune power, the band keys, typing a frequency
and the memory channels.

**Not yet confirmed**, so please try them and report what you see:

- The **SWR** display while transmitting: since 0.9.4 it uses the scale 1 + dots / 2.92; please compare it with an external SWR meter
- The **S-meter** scale (S1 to S9, then +20, +40, +60 dB; full at 24 dots): not calibrated, a comparison with a
  signal generator would help
- Discovery: **memory channels** (MEM)
- Keyer speed and CTCSS tone
- Bluetooth with the original **LiNK500MP** (before the MK2): expected to work like the MK2 and MK3
- Discovery: **SPLIT**, VFO copy, and the VFO B mode display
- The look of the idle display and of both layouts on other phones and screen sizes
- **New safety behaviour:** the stop of a tuning run when you disconnect or leave the app, the locked controls
  while transmitting, and the stricter DTR/RTS check when a USB port opens are tested with a simulated radio
  only. Please try them with a dummy load. If USB no longer connects where it did before, report it with the
  CAT log
- **Windows:** USB (by COM port) and Bluetooth (with the LiNK500MP) have worked with the TX-500MP; the
  Discovery is expected to work like on Android but is not tried yet, nor are other USB adapters and Bluetooth setups. The program sets DTR and RTS off right after the port opens; a short blip
  while it opens can not be ruled out for every driver, so test with a dummy load first

## If something does not work

- **Cannot connect over Bluetooth:** is the LiNK500MP in mode 3? Is `LiNK500MP` paired? Is menu 36 on LAB599?
  Is the radio on?
- **Cannot connect over USB:** try another cable (charge-only cables do not work), allow the USB permission
  dialog (Android), and check that the radio is on. On Windows check the COM port in the Device Manager and that
  no other program (a terminal, the radio's own software) holds it.
- **"Radio does not answer" / "Cannot write to the radio" / "Connection lost":** the link broke; reconnect.
- **A key or the knob does nothing:** is the radio transmitting or tuning? Some controls are locked then, see
  [Using it](#using-it).
- **A message ending in "port refused":** the app could not confirm that DTR and RTS are off on this USB port
  and did not use it. If the radio transmits at that moment, unplug the cable. Please report it with the adapter
  you use.
- Report problems in the [Issues](../../issues) with:
  - radio model, link (Bluetooth or USB), phone model and Android version or Windows version, app version
    (long press on the logo)
  - what you did and what you expected
  - the **CAT log** (long press on the display, then take a screenshot of the window)

## Licence

Copyright (C) 2026 HB9DUT. Free of charge for **licensed radio amateurs**, for **non-commercial amateur
radio use only**. No sale, no redistribution and no inclusion in software collections or stores without the
explicit written consent of the author. Provided **"as is", without any liability**. The full agreement is
in [EULA.txt](EULA.txt).

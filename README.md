# Lumentra

**A hybrid USB-MIDI controller with arcade buttons and a touchless laser "theremin" channel, written in bare-metal async Rust for the Raspberry Pi Pico 2 W.**

![Lumentra](./lumentrapicture.jpeg)

Lumentra plugs into any computer as a class-compliant USB-MIDI device (no drivers needed) and works straight away in FL Studio, Ableton Live, Logic, Bitwig or any other DAW. Four mechanical arcade buttons trigger drum notes, and a VL53L0X Time-of-Flight laser sensor turns the distance of your hand into a continuous MIDI CC, so you can sweep a filter or any mapped effect by moving your hand over the device. A 1.44" ST7735 screen shows which pads are pressed and the current gesture value in real time.

Built as the final project for the Microprocessor Architecture course (PM) at UPB FILS. Full course documentation: [project page](https://github.com/UPB-PMRust-Students/fils-project-2026-TudorSN).

---

## Features

- **Plug-and-play USB-MIDI.** Shows up as *Lumentra USB MIDI* through the RP2350's native USB peripheral and the `embassy-usb` MIDI class.
- **4 tactile drum pads.** Arcade buttons send Note On/Off on MIDI channel 1, mapped to General MIDI drums:

  | Pad | Pin | Note | GM sound |
  |-----|-----|------|----------|
  | 1 | GP10 | 36 (C1) | Kick |
  | 2 | GP11 | 38 (D1) | Snare |
  | 3 | GP12 | 42 (F#1) | Closed hi-hat |
  | 4 | GP13 | 46 (A#1) | Open hi-hat |

- **Hardware TRNG humanization.** Every pad hit gets a slightly different velocity and stereo pan, drawn from the RP2350's built-in True Random Number Generator. Real hardware noise, not a software pseudo-random sequence, keeps drum patterns from sounding stiff and robotic.
- **Touchless gesture control.** The ToF sensor reads hand distance from 40 mm to 450 mm and maps it to **CC 74** (filter cutoff / "brightness") from 127 down to 0, so a closer hand gives a higher value. Only changes of 2 or more are sent, to keep the MIDI stream clean.
- **Live display.** A dashboard on the ST7735 lights up each pad in its own color when pressed and shows the CC value as a horizontal bar.
- **Audio feedback.** A buzzer plays a two-tone chirp when the DAW connects and a short click on every pad hit.
- **Robust connection handling.** The firmware waits for the host, sends All Notes Off on disconnect so no notes get stuck, and reconnects automatically. If the ToF sensor is missing, the pads keep working.

---

## Hardware

| Component | Role |
|-----------|------|
| [Raspberry Pi Pico 2 W](https://www.raspberrypi.com/products/raspberry-pi-pico-2/) (RP2350, dual Cortex-M33) | Main controller, native USB |
| [VL53L0X ToF sensor](https://www.st.com/resource/en/datasheet/vl53l0x.pdf) | Hand-distance gesture input (I2C) |
| [1.44" 128×128 LCD, ST7735](https://www.displayfuture.com/Display/datasheet/controller/ST7735.pdf) | Visual feedback (SPI) |
| 4× 24 mm arcade buttons | Drum pads |
| Passive buzzer | Audio feedback |
| Perfboard and wires | Final assembly |

### Pinout

| Signal | Pico 2 W pin | Notes |
|--------|--------------|-------|
| Pad 1–4 | GP10, GP11, GP12, GP13 | Other side of each button to GND (internal pull-ups, active low) |
| Buzzer | GP15 | |
| VL53L0X SDA | GP4 | I2C0, 400 kHz |
| VL53L0X SCL | GP5 | |
| VL53L0X XSHUT | GP6 | Reset line, toggled at boot |
| LCD SCK | GP18 | SPI0, 16 MHz |
| LCD MOSI (SDA) | GP19 | |
| LCD DC (A0) | GP16 | |
| LCD RST | GP20 | |
| LCD CS | GND | Not driven by firmware, keep the display selected |
| VCC | 3V3 | Sensor and display |

---

## Software

The firmware is a single `no_std` Rust binary built on the [Embassy](https://embassy.dev) async framework.

| Crate | Purpose |
|-------|---------|
| `embassy-executor` | Async runtime, with the USB stack running in its own task |
| `embassy-rp` (`rp235xa`) | HAL for GPIO, I2C, SPI, USB and the TRNG on the RP2350 |
| `embassy-usb` | USB device stack and MIDI class |
| `embassy-time` | Timers, polling loop and buzzer tone generation |
| `vl53l0x` | ToF sensor driver |
| `cortex-m`, `cortex-m-rt`, `panic-halt`, `static_cell` | Runtime support |

The ST7735 driver is written from scratch in `src/main.rs`: init sequence, address windows and rectangle fills in RGB565. This keeps the binary small and avoids a graphics dependency.

### How it works

1. On boot, the firmware initializes the pads, buzzer, display and ToF sensor, and spawns the USB task.
2. It waits for the host to open the MIDI connection, then beeps and draws the dashboard.
3. A loop runs about every 6 ms. Each pass checks the pads for edges and sends Note On/Off with TRNG-randomized velocity and pan, takes a ToF reading (33 ms timing budget) and sends CC 74 when the value changes, then redraws only the parts of the screen that changed.
4. On disconnect, the firmware sends Note Off for every pad and goes back to waiting.

---

## Building and flashing

### Prerequisites

```sh
rustup target add thumbv8m.main-none-eabihf
cargo install elf2uf2-rs
```

### Build

```sh
cargo build --release
```

The target and linker scripts (`memory.x`, `link-rp2350.x`) are already set up in `.cargo/config.toml` and `build.rs`.

### Create the UF2 (Windows / PowerShell)

```powershell
./scripts/make-uf2.ps1
```

This builds the release binary, converts it with `elf2uf2-rs`, and rewrites the UF2 family ID to the RP2350's (`0xE48BFF59`), producing `lumentra-rp2350.uf2`.

### Flash

1. Hold **BOOTSEL** on the Pico 2 W and plug it into USB.
2. Drag `lumentra-rp2350.uf2` onto the `RP2350` drive that appears.
3. The board reboots as **Lumentra USB MIDI**. Select it as a MIDI input in your DAW.

A prebuilt `lumentra-rp2350.uf2` is included in the repository if you want to flash without building.

---

## Using it in a DAW (FL Studio example)

1. Go to **Options → MIDI Settings** and enable *Lumentra USB MIDI* as an input.
2. Load a drum sampler or FPC. Pads 1–4 trigger kick, snare and hi-hats.
3. Right-click a knob (for example a filter cutoff), choose **Link to controller**, and move your hand over the sensor to bind it to CC 74.

---

## Repository layout

```
.
├── src/main.rs           # Firmware: USB-MIDI, pads, TRNG humanizer, ToF, ST7735 driver, buzzer
├── scripts/make-uf2.ps1  # Build + UF2 conversion with RP2350 family ID
├── .cargo/config.toml    # Target and linker flags
├── build.rs              # Copies linker scripts into the build
├── memory.x              # RP2350 memory layout
├── link-rp2350.x         # RP2350 boot/image definition linker script
├── lumentra-rp2350.uf2   # Prebuilt firmware
└── index.md              # Course project documentation
```

---

## Author

**Sandu Tudor Nicolas**, University POLITEHNICA of Bucharest, FILS

Inspired by [AirMIDI: Beyond Buttons & Knobs](https://www.instructables.com/AirMIDI-Beyond-Buttons-Knobs/).

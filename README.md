# Signed temperature display for Raspberry Pi Pico

This project builds a UF2 image for the original Raspberry Pi Pico (RP2040, 2 MiB flash). On startup, the Pico checks an RSA signature over a record of the installed MicroPython runtime and temperature application. After verification succeeds, it reads the RP2040's internal temperature sensor every five seconds. A 128×64 SSD1306 OLED shows the chip temperature in °C and a sample counter.

## Hardware and wiring

Use an original Pico, a USB data cable, and a 3.3 V-compatible I²C SSD1306 OLED at address `0x3C`. Disconnect USB while wiring. The onboard sensor measures chip temperature, so the demo requires no external temperature sensor.

| OLED pin | Pico signal | Physical pin |
| --- | --- | --- |
| VCC | 3V3(OUT) | 36 |
| GND | GND | 8 |
| SDA | GP6 (I2C1 SDA) | 9 |
| SCL | GP7 (I2C1 SCL) | 10 |

For a 128×32 SSD1306, change `HEIGHT` in `main.py` to 32 before building.

## Build on Windows

Open PowerShell in the repository folder. With Python 3.11 or 3.12 installed, create the environment and download the upstream MicroPython release used by the image builder.

```powershell
py -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
Invoke-WebRequest -Uri "https://micropython.org/resources/firmware/RPI_PICO-20241129-v1.24.1.uf2" -OutFile "RPI_PICO-20241129-v1.24.1.uf2"
.\.venv\Scripts\python build.py init
```

The builder checks the downloaded runtime against a pinned SHA-256 digest. On the first build, `init` creates a local RSA-2048 key pair and produces `temperature.uf2` and `temperature_reject.uf2`.
To sign a new version, edit `app.txt` and reuse your existing key:

```powershell
.\.venv\Scripts\python build.py build
```

## Flash and test

**Back up existing Pico files first.** Each demo image replaces the MicroPython runtime and the board's filesystem.

1. Hold **BOOTSEL** while connecting the Pico to USB. Release it when the `RPI-RP2` drive appears.
2. Copy **temperature.uf2** to the drive. The Pico reboots automatically. Watch for `IMAGE VERIFIED`, then a reading such as `CHIP 26.7 C`. The sample counter should advance every five seconds even when the reading stays steady.
3. Repeat the BOOTSEL procedure with **temperature_reject.uf2**. This image changes one application byte and keeps the original signature. The expected display reads `VERIFY FAILED` and `App blocked`.
4. Flash **temperature.uf2** again to restore the temperature display.



## How verification works

1. **Sign on the laptop.** The builder hashes the runtime and the application separately with SHA-256. It combines both hashes with the project label and runtime length, then signs this record using RSA-2048, PKCS#1 v1.5, and SHA-256.
2. **Verify on the Pico.** MicroPython starts `main.py`, which hashes the runtime bytes in flash and the application bytes in memory. It reconstructs the record and calls `verify.py` to check the signature with the packaged public key.
3. **Start the application.** A successful check allows `main.py` to execute the exact application bytes it just measured. A failed check leaves the application stopped.

### Trust boundary

This is a software-level signed startup demonstration. MicroPython is already running when verification begins. The startup code, verifier, and public key reside in writable flash. Someone who can replace the entire image can also replace the verifier or key. Older correctly signed images also pass. These properties limit what the OLED's verification message proves.

## Source files

| File | Role |
| --- | --- |
| `build.py` | Generates the key, signs the record, and packs both UF2 images |
| `main.py` | Initializes the OLED, measures the installed bytes, and gates application startup |
| `verify.py` | Checks the RSA signature against the reconstructed record |
| `app.txt` | Holds the signed Python application that reads ADC channel 4 and updates the display |
| `requirements.txt` | Lists the laptop-side build dependencies |
| `.gitignore` | Excludes private keys, downloaded and generated UF2 files, and Python environment files |

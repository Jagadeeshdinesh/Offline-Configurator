# AM32 Offline Configurator

AM32 Offline Configurator is a desktop and command-line tool for configuring
AM32 ESCs and flashing AM32 firmware. It communicates through a serial
connection to a flight controller or directly with an ESC bootloader.

The graphical application provides controls for ESC settings, firmware,
motor controls, startup tunes, servo settings, and configuration file
management. A separate headless CLI is included for scripts and protocol
testing.

## Features

- Read and write AM32 ESC EEPROM settings
- Flash Intel HEX firmware while preserving existing settings
- Preserve and initialize the EEPROM safely before and after flashing
- Verify firmware readback after programming
- Discover and select ESC channels through BLHeli 4-way interface passthrough
- Connect directly to compatible ESC bootloaders
- Support 32 KB, 64 KB, and 128 KB flash layouts, including v3 device metadata
- Load and save configuration files from the desktop interface
- Configure motor, PWM, throttle, brake, telemetry, servo, temperature,
  current, startup, and tune options
- Run protocol self-tests and end-to-end direct/4-way test suites

## Connections

The GUI offers two connection paths:

- **USB / Arduino connection** for direct serial communication
- **MSP passthrough** for communication through a Betaflight-compatible flight
  controller

Normal CLI operations use MSP passthrough through the BLHeli 4-way protocol at
115200 baud. Direct 19200-baud 1-wire operation is available to the test-suite
commands and is selected internally for `direct-suite`.

Use `--target N` or `-t N` with CLI `settings` and `flash` commands to select
a 4-way ESC channel. The channel index is zero-based: `0` is motor 1.

## Getting Started

### Desktop application

1. Install a supported Qt toolchain and the Qt Serial Port module.
2. Build `SerialPortConnector.pro` for your platform.
3. Start `SerialPortConnector`.
4. Select an ESC connection method and serial port.
5. Connect and read the ESC settings.
6. Modify the settings or load a firmware `.hex` file, then write or flash.

**Do not disconnect power or the serial connection while flashing.** The
flashing path validates the Intel HEX image, checks the target layout, saves
the EEPROM region, verifies firmware readback, and leaves the ESC in its
bootloader if verification fails.

### Command-line interface

The CLI executable is named `SerialPortConnector_CLI`.

```text
SerialPortConnector_CLI [--target N] settings <port>
SerialPortConnector_CLI [--target N] flash <firmware.hex> <port>
SerialPortConnector_CLI direct-suite <firmware.hex> <port>
SerialPortConnector_CLI fourway-suite <firmware.hex> <port>
SerialPortConnector_CLI protocol-selftest
```

Read the first ESC settings and write them to `settings.dat`:

```bash
./SerialPortConnector_CLI settings /dev/ttyACM0
```

Select a specific 4-way ESC channel:

```bash
./SerialPortConnector_CLI --target 2 settings /dev/ttyACM0
./SerialPortConnector_CLI -t 2 flash firmware.hex /dev/ttyACM0
```

Flash an Intel HEX firmware image:

```bash
./SerialPortConnector_CLI flash firmware.hex /dev/ttyACM0
```

The CLI only reports success after the firmware image is written and read back
for verification. It preserves a 1024-byte EEPROM region and restores the boot
bit after flashing.

## Building from Source

### Requirements

- A C++11-compatible compiler
- Qt 5 or Qt 6
- Qt Core, Widgets, and Serial Port modules
- `qmake` and platform build tools

The Windows, Linux, and macOS builds are produced by the repository workflow
using Qt 6.6.2 for Windows/Linux and Qt 5.15.2 for macOS.

### Linux / macOS

```bash
mkdir build
cd build
qmake ../SerialPortConnector.pro CONFIG+=release
make -j"$(nproc 2>/dev/null || sysctl -n hw.ncpu)"
```

Build the headless CLI separately:

```bash
mkdir build-cli
cd build-cli
qmake ../SerialPortConnector_CLI.pro CONFIG+=release
make -j"$(nproc 2>/dev/null || sysctl -n hw.ncpu)"
```

### Windows

Open `SerialPortConnector.pro` in Qt Creator and build a release configuration,
make sure to create the evn for building 
windeployqt - to run the EXE on another Windows PC, Qt DLLs and platform plugins must also be included
or use MinGW from a Qt command prompt:

```bat
$env:Path = "C:\Qt\Tools\mingw1510_64\bin;C:\Qt\6.12.1\mingw_64\bin;" + $env:Path
mkdir build
cd build
qmake ..\SerialPortConnector.pro CONFIG+=release
mingw32-make -j8
windeployqt release\SerialPortConnector.exe
```

Deploy Qt runtime libraries with `windeployqt` when distributing a standalone
build.

## Testing

Run the CLI protocol self-test:

```bash
./SerialPortConnector_CLI protocol-selftest
```

Run the virtual direct/4-way protocol matrix:

```bash
python3 ci/run_matrix.py --cli build-cli/SerialPortConnector_CLI
```

The matrix starts pseudo-terminal ESC bootloader simulators and covers direct
and 4-way transports, 32/64/128 KB layouts, mixed ESC generations, NXP 128 KB
targets, EEPROM preservation, readback verification, renamed targets, and
failure handling.

## Prebuilt Releases

The GitHub Actions workflow builds Windows, Linux, macOS, and CLI artifacts.
Tagged releases publish zipped Windows files, an AppImage, and a macOS DMG.
See [Releases](https://github.com/am32-firmware/Offline-Configurator/releases).

# RFID Video Cube – I2C

Arduino-based RFID video controller for an ESP32/Arduino using an Adafruit PN532 RFID reader. It detects RFID tags and sends matching commands to play videos, then returns to the idle video when playback is complete.

## Repository Files

| File | Description |
|---|---|
| `RFID_UID_READER.ino` | Reads RFID tags and prints their hexadecimal UIDs to the Serial Monitor. |
| `RFID_CUBE_CODE_WITHOUT_IDLE.ino` | Sends tag commands `A–F` but does not send a removal command. |
| `RFID_CUBE_WITH_IDLE.ino` | Sends tag commands `A–F` and `Z` when a tag is removed, allowing idle mode to resume. |
| `RFID_4&7_UID_WITH_IDLE.ino` | Supports 4-byte and 7-byte tags and sends commands in `*A#`–`*G#` format. |
| `LTS-ESP-RFID_U.ino` | Adds Wi-Fi, web configuration, serial tag management, and flash storage. |
| `RFID_WIFI.ino` | Advanced ESP32 controller with a web dashboard for tag management, settings, live events, and backup/restore. |

## Features

- PN532 RFID reading over I2C
- Support for 4-byte, 7-byte, and some 10-byte UIDs
- UID-based tag identification
- Serial commands for triggering videos
- Idle/rest mode when a tag is removed
- Optional Wi-Fi configuration and web interface
- Persistent tag storage on ESP32
- Tag addition, editing, and removal
- Read debouncing and phantom-read filtering
- Backup and restore support

## Hardware

- ESP32 development board
- Adafruit PN532 NFC/RFID reader
- RFID tags or cards

## Default I2C Pins

| Signal | ESP32 Pin |
|---|---|
| SDA | GPIO 21 |
| SCL | GPIO 22 |

## Default Serial Commands

| Command | Meaning |
|---|---|
| `A`–`G` | Play the matching video |
| `*A#`–`*G#` | Framed tag command |
| `Z` or `*Z#` | Tag removed; return to idle |
| `X` or `*X#` | Unknown tag |

## Basic Usage

1. Open the desired `.ino` file in Arduino IDE.
2. Install the **Adafruit PN532** library.
3. Select the appropriate ESP32 or Arduino board.
4. Connect the PN532 module using I2C.
5. Upload the sketch.
6. Open the Serial Monitor at the selected baud rate.
7. Place an RFID tag on the reader.
8. Read the emitted command or displayed UID.

## Tag UID Discovery

Use `RFID_UID_READER.ino` to find UIDs:

1. Upload the sketch.
2. Open the Serial Monitor at `115200` baud.
3. Scan a tag.
4. Copy its UID into the tag table of another sketch.

## Basic Tag Table

```cpp
struct RfidTag {
  const char *name;
  char command;
  uint8_t uid[4];
};

RfidTag tags[] = {
  {"Tag A", 'A', {0xC3, 0xAD, 0xC4, 0x1C}},
  {"Tag B", 'B', {0x43, 0x2E, 0x3C, 0x1B}}
};
```

## Wi-Fi Manager

`RFID_WIFI.ino` creates a setup access point by default:

- Network: `RFID-Config`
- Password: `rfid1234`
- Address: `http://192.168.4.1`

The web interface supports:

- Adding, editing, and deleting tags
- Capturing a tag UID
- Viewing live RFID events
- Changing the AP name, IP, and password
- Configuring debounce and read confirmation
- Changing Serial baud
- Exporting and importing tags
- Rebooting the ESP32

## Serial Tag Commands

The `LTS-ESP-RFID_U.ino` sketch accepts these commands:

```text
ADD
ADD A
DEL A
LIST
CLEAR
CANCEL
```

## How It Works

1. The PN532 continuously scans for RFID tags.
2. The reader obtains the tag UID.
3. The UID is compared against the configured tag table.
4. A matching letter or framed command is sent through Serial.
5. Multiple repeated reads can be required before triggering an event.
6. If no tag is detected for the configured debounce time, `Z` or `*Z#` is sent.
7. The receiving application plays the matching video or returns to idle.

## Example Serial Output

```text
A
Z
B
Z
```

Or with framing enabled:

```text
*A#
*Z#
*G#
*Z#
```

## Notes

- The `.ino` files are alternatives or development stages rather than separate libraries.
- Reserved commands are `X` for unknown tags and `Z` for removal.
- Check PN532 I2C wiring and address before flashing the final application.
- For video playback, send the Serial commands to the application or controller that manages the media files.

## License

Add your preferred license file before distributing or publishing this project.

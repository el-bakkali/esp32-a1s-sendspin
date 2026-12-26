# Sendspin player for the ESP32-A1S Audio Kit

[![ESPHome](https://img.shields.io/badge/ESPHome-2026.12.0%2B-blue.svg)](https://esphome.io/)
[![Music Assistant](https://img.shields.io/badge/Music%20Assistant-2.11.0%2B-green.svg)](https://music-assistant.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This ESPHome config turns the AI-Thinker ESP32-A1S Audio Kit into a [Sendspin](https://www.sendspin-audio.com/) player. [Music Assistant](https://music-assistant.io/) can play to it in sync with your other Sendspin speakers.

## What the config does

- Plays 48 kHz, 16-bit stereo audio through the headphone jack and speaker outputs.
- Adds a media player named "Sendspin Media Player" to Home Assistant.
- Reports the track title, artist and album as text sensors.
- Reports the six on-board keys and the headphone jack as binary sensors. The keys don't control playback unless you add automations for them.
- Adds controls for the speaker amplifier, the audio output, the microphone input and the red LED. The LED also blinks when ESPHome has a warning or error.
- Sets up the on-board microphone. Nothing records from it yet.

## Requirements

- An AI-Thinker ESP32-A1S Audio Kit with the ES8388 codec and PSRAM
- ESPHome 2026.12.0 or newer
- Home Assistant 2026.9.0 or newer
- Music Assistant 2.11.0 or newer

Sendspin is part of ESPHome, so the config needs no external components. ESPHome still [marks Sendspin as experimental](https://esphome.io/components/sendspin/), and a future release may break this config.

## Upgrading an existing board

ESPHome 2026.12.0 moved to a newer Sendspin protocol that encrypts every connection. Update Home Assistant and Music Assistant first. Then pull the latest config and flash the board again.

```bash
git pull
esphome run esp32-a1s.yaml
```

The config now encrypts over-the-air updates with the API encryption key instead of an OTA password. A board running firmware built before ESPHome 2026.9.0 can't accept an encrypted update yet. The upload stops with `the device did not offer encryption`. For that one upload, change the `ota` block to this, with `ota_password` still set to your old password:

```yaml
ota:
  - platform: esphome
    password: !secret ota_password
    encryption:
      allow_plaintext_upload: true
```

This upload travels unencrypted, like your earlier updates. After it succeeds, remove the `password` and `allow_plaintext_upload` lines. See [enabling encryption on an existing device](https://esphome.io/components/ota/esphome/#enabling-encryption-on-an-existing-device) for details.

If you keep your own copy of the config, delete any `external_components` block. Also delete the `year` and `track` text sensors, which ESPHome no longer supports.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/el-bakkali/esp32-a1s-sendspin.git
cd esp32-a1s-sendspin
```

### 2. Create your secrets file

Copy the example file:

```bash
cp secrets.yaml.example secrets.yaml
```

Fill in your own values in `secrets.yaml`:

```yaml
wifi_ssid: "Your-WiFi-Name"
wifi_password: "Your-WiFi-Password"
api_encryption_key: "your-base64-key"
ap_password: "fallback-ap-password"
```

The API encryption key is 32 random bytes in base64. It also encrypts over-the-air updates. Generate one with `openssl rand -base64 32`, or copy one from the [ESPHome API page](https://esphome.io/components/api/).

### 3. Flash the board

```bash
esphome run esp32-a1s.yaml
```

You can also use ESPHome Device Builder in Home Assistant. Copy the config into it and add the same four values to its secrets file.

### 4. Play music

1. Add the board to Home Assistant through the ESPHome integration. Enter your API encryption key if Home Assistant asks for it.
2. Open the player list in the Music Assistant settings. The board appears on its own as "ESP32-A1S".
3. Select the board as the player and start a track.

## Limit who can play

By default, any Sendspin server on your network can play to the board. To allow only paired servers, first [pair the board](https://esphome.io/components/sendspin/#pairing) with Music Assistant. Home Assistant 2026.11.0 or newer can pass the board's pairing token to the server for you. Then add this line to the config and flash again:

```yaml
sendspin:
  id: sendspin_hub
  task_stack_in_psram: true
  unpaired_access: false
```

## Pin assignments

| Function | GPIO | Notes |
|----------|------|-------|
| I2C SDA | GPIO33 | ES8388 control |
| I2C SCL | GPIO32 | ES8388 control |
| I2S LRCLK | GPIO25 | Word select |
| I2S BCLK | GPIO27 | Bit clock |
| I2S MCLK | GPIO0 | Master clock |
| I2S DOUT | GPIO26 | Speaker output |
| I2S DIN | GPIO35 | Microphone input |
| AMP Enable | GPIO21 | Amplifier switch |
| LED | GPIO22 | Red status LED |
| Jack Detect | GPIO39 | Headphone detection |
| Key 1 | GPIO36 | Button |
| Key 2 | GPIO13 | Button |
| Key 3 | GPIO19 | Button |
| Key 4 | GPIO23 | Button |
| Key 5 | GPIO18 | Button |
| Key 6 | GPIO5 | Button |

## DIP switches

Set the switches on the ESP32 Audio Kit V2.2 like this. Wrong positions can stop audio output or block flashing and serial communication.

| Switch | Position |
|--------|----------|
| 1 | ON |
| 2 | ON |
| 3 | ON |
| 4 | OFF |
| 5 | OFF |

## Troubleshooting

### No audio

1. Check that "AMP Switch" is on.
2. Check that "DAC Output" is set to `BOTH`. The config sets this on every boot.
3. Raise the volume on the media player.
4. Check the DIP switch positions.

### The build fails

1. Run `esphome version` and check that it reports 2026.12.0 or newer.
2. Run `esphome clean esp32-a1s.yaml`, then build again.
3. If ESPHome rejects `type: year` or `type: track`, your config is out of date. Run `git pull`.

ESPHome warns that GPIO0 and GPIO5 are strapping pins. The board connects the audio master clock and Key 6 to them, so these warnings are expected.

### The board is missing from Music Assistant

1. Look for "ESP32-A1S" in the player list. "Sendspin Media Player" is the name Home Assistant uses.
2. Check that Music Assistant is 2.11.0 or newer.
3. Check that your network passes mDNS traffic and allows TCP port 8928 between the board and Music Assistant.
4. If you run Music Assistant in Docker, use host network mode.
5. If discovery still fails, add the board's IP address under "Manual IP addresses for discovery" in the [Sendspin settings](https://www.music-assistant.io/player-support/sendspin/#settings).

## Contributing

Pull requests are welcome.

## License

The project uses the [MIT License](LICENSE).

## Credits

- The [ESPHome](https://esphome.io/) project and its community
- The [Open Home Foundation](https://www.openhomefoundation.org/) and the [Music Assistant](https://music-assistant.io/) team for Sendspin
- [@kahrendt](https://github.com/kahrendt) for the Sendspin component in ESPHome

## Links

- [ESPHome Sendspin documentation](https://esphome.io/components/sendspin/)
- [ESPHome ES8388 documentation](https://esphome.io/components/audio_dac/es8388/)
- [Music Assistant Sendspin documentation](https://www.music-assistant.io/player-support/sendspin/)

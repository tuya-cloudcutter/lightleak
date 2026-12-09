# Cloudcutter Lightleak

This is a somewhat universal way of exploiting [a vulnerability in Tuya Smart IoT products](https://rb9.nl/posts/2022-03-29-light-jailbreaking-exploiting-tuya-iot-devices/). Ideally, it doesn't require to have firmware dumps (and "device profiles") prior to executing.

A detailed writeup about how this works is available: [read it here](https://kuba.szczodrzynski.pl/posts/writeups/cloudcutter-lightleak/).

## How to use it

Lightleak is used together with the [Cloudcutter Android](https://github.com/tuya-cloudcutter/cloudcutter-android) application. Currently, there's no other way to use it.

Additionally, you need a device (ESP32/ESP8266/BK7231 or RTL8710B with LibreTiny) to serve as a dummy Wi-Fi Access Point - hereinafter referred to as `CustomAP device`. This will be configured and used by the Android app throughout the process. The [`platformio-custom-ap`](https://github.com/tuya-cloudcutter/lightleak/tree/master/platformio-custom-ap) directory contains a PlatformIO project that can be compiled on any of the platforms mentioned above. You need to download this code, build it, and upload to your device of choice.

Plug in the CustomAP device and make sure it works (a `LightleakIdle` Wi-Fi network should be available - scan with your smartphone or laptop). Do not connect to the network manually.

### Building and flashing the CustomAP firmware

The project contains one [PlatformIO](https://platformio.org/) environment per supported board - pick the one matching your hardware:

| Environment | Board |
| --- | --- |
| `esp32` | ESP32 Dev Module (classic ESP32, e.g. DevKitC / WROOM) |
| `esp32-c3` | ESP32-C3 DevKitC-02 |
| `esp8266` | ESP-01 / generic ESP8266 module |
| `sonoff_basic` | Sonoff Basic (ESP8266) |
| `bk7231t` | BK7231T-based device, via LibreTiny |
| `bk7231n` | BK7231N-based device, via LibreTiny |
| `rtl8710bn` | RTL8710BN (2 MB flash), via LibreTiny |

With [PlatformIO Core](https://docs.platformio.org/en/latest/core/installation/index.html) installed (the `pio` command), from the `platformio-custom-ap` directory:

```sh
# build the firmware (example: classic ESP32)
pio run -e esp32

# flash it over USB - adjust the port
# Windows: COM4 | Linux: /dev/ttyUSB0 or /dev/ttyACM0 | macOS: /dev/cu.usbserial-*
pio run -e esp32 -t upload --upload-port COM4
```

If the upload hangs at `Connecting...` or fails with `Wrong boot mode detected`, put the board into download mode manually: hold the **BOOT** button (sometimes labelled **IO0**), tap **EN** (reset), release **BOOT**, then run the upload again.

To verify the firmware is running, open the serial monitor at 115200 baud. Pass the environment explicitly - without `-e`, PlatformIO tries to resolve every platform in the project and fails if one of them isn't installed:

```sh
pio device monitor -e esp32 --port COM4 --baud 115200
```

A correctly flashed device prints:

```
Starting default AP - SSID: LightleakIdle / Password: cl0udcutt3r!@#
```

and the `LightleakIdle` network becomes visible to nearby devices. Again, do not connect to it manually - the Android app does that itself.

**Important:** if the target device was used before, or paired to **any** Wi-Fi network using the official app (Tuya Smart/SmartLife):
- Open the Tuya app.
- Choose the target device in the app (make sure it's online).
- Click the pencil icon in the top-right corner.
- Choose `Remove Device` and click `Disconnect and wipe data`.
- The device should start blinking *quickly* and disappear from the official app.

---

- [Install the app](https://github.com/tuya-cloudcutter/cloudcutter-android/blob/master/README.md).
- Go to `App Info` (Android settings), choose `Permissions` and grant the `Location` permission (it's required for Wi-Fi connecting and scanning). **The app won't ask for it yet, so you have to grant it manually.**
- Before running the process, ensure you have both Wi-Fi and Location enabled (otherwise it'll just fail silently, waiting forever and timing out).
- Open the app. Select one of the Lightleak profiles (depending on the CPU of your device). If you don't know the CPU you have, you can try all the profiles, one by one. Trying an incompatible profile will not brick the device; it will just freeze and reboot after ~60 seconds.
- Read the message about choosing device state.
	- If it's the first time exploiting a particular device, choose `Unconfigured`. Other options are too hard to explain here, so just don't use them please.
- It will first connect to and configure the CustomAP device.
- **Note 1:** Android (10+) will probably ask you when first connecting to a network. There will be a dialog message with the network name. You can just click the name or press `Connect`.
- **Note 2:** if the entire process fails at any point, please reset the CustomAP device before trying it again.
- Look carefully at the message window at the bottom, and do what it says. It will tell you when it's time to reboot the target device into AP mode.
- If the process completes successfully, another window will open. Currently, it allows you to dump flash contents of the device.
- Pressing `Read flash` should download the entire 2 MiB of flash, saving it to the directory of choice. It should take around 30-40 seconds.
- What to do next:
	- Grab the dump binary, using any decent file manager (like [X-plore File Manager](https://play.google.com/store/apps/details?id=com.lonelycatgames.Xplore)). It will be located somewhere in `Internal Storage/Android/data/io.github.cloudcutter/`. Alternatively you can connect the smartphone to your PC to get the file.
	- Either [post the file to tuya-cloudcutter issues](https://github.com/tuya-cloudcutter/tuya-cloudcutter/issues), or:
	- if you're feeling brave enough, [create the profile yourself](https://github.com/tuya-cloudcutter/tuya-cloudcutter/tree/main/profile-building).
	- After that's done, you can use tuya-cloudcutter to detach the device from cloud, or [flash custom firmware](https://github.com/tuya-cloudcutter/tuya-cloudcutter/blob/main/INSTRUCTIONS.md#flashing-custom-firmware).

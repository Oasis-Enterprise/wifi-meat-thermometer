# DIY WiFi meat thermometer (ESP32 + ESPHome)

My Bluetooth meat thermometer died, so I built a WiFi one for my smoker. This isn't a finished product or an integration. It's my notes, wiring, a starting ESPHome config and case files so you can build your own version.

I'm not posting my app code. You don't need it. ESPHome and Home Assistant are enough to get temps, graphs and alerts.

I used Claude for help with the case design, the firmware and the app. I did the wiring and soldering.

<!-- Add photos here: inside wiring, finished box, probes in use -->

## What's here

| Path | What |
| --- | --- |
| `esphome/meat-thermometer.yaml` | Working four-probe ESPHome config |
| `esphome/secrets.example.yaml` | The secrets it needs |
| `case/` | Print files (3MF) and editable CAD (STEP), see [Case](#case) |

## What's measured and what isn't

Read this before you trust a number in here.

**Measured on my box**

- The 3.3V rail: 3.30 V powered from a computer's USB port, 3.26 V from a wall charger through the case's USB-C port.
- All four probes at three temperatures, against references: an ice bath (32°F), hot tap water (about 105°F) and water on a hot plate (178°F). The two hot points were read off an instant-read kitchen thermometer that showed 32°F in the ice bath.
- From those points the probes work out to about 48k at 77°F with a B value of about 3930. The four probes were within a few percent of each other.
- After calibration each probe reads within about 1°F of the reference at 32°F and 178°F, and within about 2°F at 105°F.
- WiFi transmits pull the rail down about 0.1 V for a moment. Unfiltered, that read about 9°F warm.
- The case and part dimensions.

**Calculated**

- The rows of the reference table between and above the three measured points. Nothing above 178°F has been checked against a reference, so smoker-temperature readings rely on the curve carrying on as fitted.

## How it works

Probe > voltage divider > ADS1115 > ESP32-S3 (ESPHome) > Home Assistant

The probes are thermistors, so their resistance drops as they heat up. A 10k resistor turns that into a voltage, the ADS1115 measures it, and ESPHome converts it to a temperature.

In my setup the ESP32 also sends readings over MQTT to a small web app I host on Proxmox. That part is optional.

## Parts

| Part | Qty | Notes |
| --- | --- | --- |
| ESP32-S3 dev board | 1 | Mine is the N16R8, 57 x 28 mm. Most ESP32 boards will work, but the pins and case fit will change |
| ADS1115 module | 1 | 4 channels, one per probe |
| Inkbird IBT-4XS / 6XS replacement probes | 4 | 3 meat, 1 ambient. About $30 for the set |
| 2.5 mm mono female audio cable, bare wire end | 4 | Probe jacks. These are audio jacks, not DC barrel jacks. I bought the wrong ones first |
| 10k resistor | 4 | 1% if you have them |
| 100 nF ceramic capacitor (marked 104) | 4 | One per probe |
| 47 uF electrolytic capacitor | 1 | Across 3.3V and GND |
| USB-C female module with solder pads | 1 | Power in |
| Perfboard | 1 | Mine ended up 24 x 30 mm |

About $50 total, not counting tools, filament or a server.

## Wiring

Each probe gets its own copy of this:

```
3.3V --- 10k resistor ---+--- probe jack tip
                         |
                         +--- ADS1115 input (A0 to A3)
                         |
                         +--- 100 nF capacitor --- GND

GND ------------------------- probe jack sleeve
```

| From | To |
| --- | --- |
| ADS1115 VDD | 3.3V (not 5V) |
| ADS1115 GND and ADDR | GND (sets the address to 0x48) |
| ADS1115 SDA | GPIO8 |
| ADS1115 SCL | GPIO9 |
| USB-C module V / G | ESP32 5V / GND |

On the N16R8 board, leave GPIO35, 36 and 37 alone. The PSRAM uses them.

**Don't power the board from its own USB port and the case's USB-C port at the same time.**

## Reference values

The rows marked "measured" are what my four probes averaged. The rest are **calculated** from the curve fitted to those three points (48.2k at 77°F, B 3932), with a 10k resistor and a 3.3V supply. Use them to check your wiring, then calibrate your own probes.

I assumed 100k at first, because that's what I'd read online, and the readings were well off: a 100k probe would sit near 3.0 V at room temperature. Mine sat at 2.8 V.

| Temp | Probe resistance | Voltage at the ADS1115 | |
| --- | --- | --- | --- |
| No probe plugged in | - | about 3.3 V (your rail) | measured |
| 32°F | 161k | 3.11 V | measured |
| 77°F | 48k | 2.73 V | calculated |
| 100°F | 28k | 2.43 V | calculated |
| 105°F | 25.4k | 2.37 V | measured |
| 140°F | 12.1k | 1.80 V | calculated |
| 165°F | 7.5k | 1.42 V | calculated |
| 178°F | 5.9k | 1.22 V | measured |
| 203°F | 3.9k | 0.93 V | calculated |
| 225°F | 2.8k | 0.72 V | calculated |
| 250°F | 1.9k | 0.53 V | calculated |

The voltages are scaled to a 3.3 V supply. If yours is different, every voltage scales with it.

## ESPHome

`esphome/meat-thermometer.yaml` is a complete config for four probes. It compiles on ESPHome 2026.12. Copy `secrets.example.yaml` to `secrets.yaml`, fill it in, and change the board settings if yours isn't an N16R8.

Each probe is three sensors chained together:

```yaml
sensor:
  - platform: ads1115
    id: probe1_voltage
    name: "Probe 1 Voltage"
    multiplexer: A0_GND
    gain: 4.096
    update_interval: 1s
    filters:
      - quantile:
          window_size: 10
          send_every: 5
          send_first_at: 5
          quantile: 0.9

  - platform: resistance
    id: probe1_resistance
    sensor: probe1_voltage
    configuration: DOWNSTREAM
    resistor: 10kOhm
    reference_voltage: 3.3V   # use what your 3.3V rail actually measures

  - platform: ntc
    sensor: probe1_resistance
    name: "Probe 1 Temperature"
    calibration:
      b_constant: 3930
      reference_temperature: 25°C
      reference_resistance: 48kOhm
```

ESPHome reports in °C. Home Assistant shows °F if that's your unit setting.

### Three things the config does that you'll want

**1. It filters out WiFi dips.** This was the biggest surprise. With all four probes hanging in the same room, each one jumped between about 67°F and 76°F every so often. The cause was the 3.3V rail sagging about 0.1 V whenever the ESP32 transmitted. The 47 uF capacitor didn't stop it.

A median filter didn't fix it either, because too many samples landed in a dip. The dips only ever pull the voltage down, so the fix is to sample every second and keep a high value: the 0.9 quantile of the last 10 samples. After that, each probe stayed within about 1°F over a couple of minutes.

**2. It uses the measured rail voltage.** The math depends on the real supply voltage, not the nominal 3.3 V. You don't need a multimeter: an empty jack reads the rail, so unplug every probe and read the voltage the box reports. Put that in `vref`. Mine moved 0.05 V between two power supplies, so measure it again if you change the charger or cable.

**3. It reports "unknown" for an empty jack.** An unplugged probe reads within about 0.5% of the rail and converts to a nonsense temperature. The config returns no value above that cutoff.

It also uses the onboard RGB LED as a connection light: dim green when Home Assistant is connected, dim red when it isn't. The LED is a WS2812 on GPIO48 on most S3 dev boards and GPIO38 on some.

### Calibrating

The defaults in the config are my probes' numbers. They should get you close with the same Inkbird probes, but check yours.

1. **Set `vref` first.** Unplug every probe and read the rail voltage off the box. If it's wrong, every resistance you write down is wrong too.
2. **Ice bath.** Pack a glass full of ice, add water to just below the top of the ice and stir for a minute. Done right it is 32°F, so it also tests your reference thermometer. My multimeter's temperature probe read 44°F in it, so I stopped using that.
3. **One or two hot points.** Hot tap water and water held on a hot plate or stove. Read a thermometer you trust. A rolling boil is a known temperature too: 212°F at sea level, about 1°F less for every 500 ft above it.
4. Write down the resistance at each point and replace the `calibration` block:

```yaml
    calibration:
      - 161kOhm -> 0°C
      - 12.1kOhm -> 60°C
      - 3.5kOhm -> 99°C
```

Those are numbers from my curve. Use yours.

What I'd do differently:

- **Clip the probes to the container** so you aren't holding four of them still. It gets old fast.
- **Use a bath that holds its temperature.** A mug of hot water cools about 1°F a minute, which was my least reliable point. Water sitting on a hot plate stays put.
- **Don't fit more than your data supports.** ESPHome's three-point calibration passes exactly through every point, including any error in them. When I tried that, my four probes disagreed by up to 17°F at 300°F. Fitting just the two B-value numbers kept them within about 3°F of each other. If your points are rough, work out a B value and 77°F resistance and use the `b_constant` form.

## Case

| Path | What |
| --- | --- |
| [`case/print/`](case/print) | 3MF files ready to slice: a test piece, two PETG plates and one TPU plate |
| [`case/step/`](case/step) | STEP files you can edit, one per part plus the full assembly |

See [`case/README.md`](case/README.md) for what's on each plate and the slicer settings.

The case is built around my exact parts, so **expect to edit it.** Measure your own before printing:

| What | Mine |
| --- | --- |
| Perfboard | 24 x 30.35 mm, 16 mm thick with parts on |
| ESP32 board | 57 x 28 mm, 13 mm thick, antenna sticks out 6 mm |
| Probe jack barrel | 9.3 mm diameter, 27.25 mm long |
| Probe plug grip | 6.3 mm at the widest |
| USB-C cutout | 9.4 x 3.4 mm, 1.5 mm corner radius |
| Magnets | 20 x 7 mm, countersunk M4 hole |

Print the test piece first. It's small and tells you if the jacks and USB-C port fit before you print the whole thing.

- **Material:** PETG for the case, TPU for the gasket
- **Supports:** only in the recess at the bottom of the shell
- **Inserts:** 11x M3 (5 mm long, about 4.2 to 4.6 mm wide) and 4x M4 (5 mm long, about 6 mm wide)
- **Screws:** 8x M3 x 8 mm, 3x M3 x 10 mm, 4x M4 x 12 mm countersunk
- The colored rings match the probe colors, so each probe goes in the same jack every time

## Things I learned

- Get 2.5 mm **audio** jacks, not 2.5 mm DC barrel jacks.
- Don't trust the probe specs you read online. Plug one in at room temperature and compare the voltage with the table before anything else.
- Test your reference thermometer in an ice bath before you calibrate against it.
- Rule out power first. A bad cable looked like a dead board, and a weak charger (4.95 V at the plug, 3.13 V on the 3.3V rail) looked like a firmware fault.
- WiFi transmits sag the 3.3V rail. Filter for it in firmware (see above).
- Measure everything before you design the case.
- Test every probe before closing the lid. Pinch each tip and make sure only that one changes.
- Flash it over USB while the case is open. After that, update over WiFi.
- If you have more than one ESP32 plugged into your computer, check the board's MAC address before flashing so you don't overwrite the wrong one.
- Point the jacks down so water doesn't run in.

## Before you rely on it

This is a hobby build. It's calibrated at three points up to 178°F and not checked above that, and I haven't tested it for waterproofing or long-term use near heat. Keep the box off hot surfaces, use an outdoor-rated power supply, and double check meat with an instant-read thermometer.

## License

MIT. See `LICENSE`. Use the files however you like.

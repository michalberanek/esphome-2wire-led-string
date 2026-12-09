# Two‑wire LED Christmas string in Home Assistant (ESP32‑C3 + L298N + ESPHome)

A guide to turning an ordinary two‑wire LED string with a built‑in effect controller into a Home Assistant light: on and off, smooth dimming, 8 programs and adjustable effect speed. The original controller, which forgets its mode after every power cut, is replaced with an ESP32‑C3 board and an L298N H‑bridge.

![Wiring diagram](docs/schema.svg)

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Compatibility](#compatibility)
- [What you need](#what-you-need)
- [Wiring](#wiring)
- [Step by step](#step-by-step)
- [ESPHome](#esphome)
- [Home Assistant](#home-assistant)
- [Troubleshooting](#troubleshooting)
- [More than one string](#more-than-one-string)
- [Files in this repository](#files-in-this-repository)

## Features

- **A light in Home Assistant** with dimming and smooth transitions.
- **8 programs:** Steady, Waves, Slow alternate, Blink, Breathe, Twinkle, Fast alternate, Flash.
- **Effect speed** on a slider from 0.2× to 3×.
- **Two strings on one module**, each with its own light, program and speed. See [More than one string](#more-than-one-string).
- **Remembers its state.** After a power cut it returns to the last program and speed, and the light is restored to its last state.
- **No cloud.** ESPHome talks to Home Assistant directly on the local network.

## How it works

The string has two wires and its LEDs are wired anti‑parallel, in two halves. With one polarity half A lights up, with the opposite polarity half B. The original controller flips the polarity quickly, and that is how it makes the effects.

An L298N H‑bridge can flip the polarity in the same way. The ESP32 sends it two PWM signals at 1000 Hz, shifted by half a period. In the first half of the period only half A can be lit, in the second only half B. The ratio of the two pulses sets the brightness of each half separately, and that produces the effects. The duty cycle is capped at 48 %, so the pulses never overlap.

The original adapter with the controller is not used. It does not give a steady DC voltage and after every power cut it starts in its default effect. The whole build is powered by a separate supply with a DC output.

## Compatibility

### Tested

The guide has been verified on a single setup:

| Part | Type |
|---|---|
| String | EMOS D4CW03, icicle lights, 600 LEDs, warm white, 2 wires, 11 W according to the label |
| Supply | EMOS power supply for connectable Standard/Profi strings, 30 V DC, 12 W, IP44 |
| Control | ESP32‑C3‑DevKitM‑1, L298N module, ESPHome with the esp‑idf framework |

### Should work

The wiring does not depend on the brand. Any string that meets all of these conditions should work. Apart from the setup above, though, this has not been verified.

| Condition | Why |
|---|---|
| **2 wires** lead to the string | Three or more wires mean a different way of driving it. |
| The LEDs are wired **anti‑parallel in two halves** | With one polarity roughly half of the LEDs light up, with the opposite polarity the other half. |
| The supply is **DC, 35 V at most** | The limit of the L298N module and of the converter for the ESP. At least about 9 V because of the converter. |
| The current is **under 2 A** | The limit of one L298N channel. |

Typically these are strings, curtains, nets and icicle lights with a plug‑in adapter that has a button for switching 8 functions and an output of around 24–31 V. Many strings from brands other than EMOS work the same way.

**How to check your string:** disconnect it from the controller and connect it directly to a DC supply of the right voltage. About half of the LEDs must light up. After swapping the wires, the other half must light up. Details in [step 4](#4-check-that-the-string-is-anti-parallel).

**Supply:** you need a supply that gives clean DC at the same voltage as the original adapter and has enough power. The original adapter with the built‑in controller cannot be used. A string made for 30 V will not light up on a 24 V supply.

### Does not work

| Type | Reason |
|---|---|
| Strings with 3 or more wires | They have separately wired circuits or a data wire. |
| Addressable LEDs (WS2811, WS2812 and similar) | They are driven by a data signal; ESPHome has other components for them. |
| RGB and multicolour strings with their own controller | Different wiring. |
| Strings that light up completely with one polarity | They are not anti‑parallel. A single MOSFET is enough for them, an H‑bridge is unnecessary. This includes EMOS Standard and Profi connectable strings without a controller. |
| EMOS Premium | According to the seller's data it runs on 80 V DC, which is above the limit of both the L298N and the converter. |
| Strings directly on mains voltage without an adapter | Dangerous voltage, this guide does not apply to them. |
| Battery or USB strings (3–5 V) | The L298N drops about 2 V and the converter needs at least 9 V. They would need a different bridge (for example a DRV8833) and a different supply for the ESP. Not tested. |

## What you need

### Parts

| Part | Note |
|---|---|
| Power supply with a DC output | Same voltage as the original adapter, power with some headroom above the string's consumption. In the tested setup an EMOS 30 V DC, 12 W. |
| ESP32‑C3‑DevKitM‑1 | Another ESP32 board will do too, just change `board` and the pin numbers. |
| L298N module | Channel A drives the string. Channel B can drive a [second string](#more-than-one-string). |
| Step‑down converter 9–40 V → USB 5 V | With a fixed output, there is nothing to adjust on it. |
| Electrolytic capacitor 100–220 µF, at least 50 V | Goes into the L298N power terminals. |
| IP65 enclosure | 120 × 120 × 60 mm in the tested setup, which leaves plenty of room. |
| 2× PG7 cable gland | |
| Dupont jumper wires F‑F | |
| Short micro‑USB cable | From the converter to the ESP. |

### Tools

Multimeter, wire strippers and cutters, a small flat screwdriver, a drill with a 12.5 mm bit (ideally a step bit), heat‑shrink tubing or electrical tape, double‑sided foam tape or standoffs.

## Wiring

The diagram is at the top; here is the same thing connection by connection. The layout of the parts in the enclosure is shown in the [interactive 3D model](docs/index.html) (download the file and open it in a browser).

| From | To | Wire |
|---|---|---|
| Supply **+** | L298N terminal `+12V` | supply cable, the wire marked as plus |
| Supply **−** | L298N terminal `GND` | supply cable |
| L298N `+12V` | Step‑down `IN+` | short wire, in the same terminal as the supply wire |
| L298N `GND` | Step‑down `IN−` | short wire, in the same terminal |
| Capacitor **+** (longer leg) | L298N `+12V` | leg straight into the terminal |
| Capacitor **−** (striped side) | L298N `GND` | leg straight into the terminal |
| Step‑down USB | ESP32‑C3 micro‑USB | USB cable |
| ESP32‑C3 `GND` | L298N `GND` | dupont, one end cut off and stripped |
| ESP32‑C3 `5V` | L298N `+5V` | dupont, one end cut off and stripped |
| ESP32‑C3 `GPIO4` | L298N `IN1` | dupont F‑F |
| ESP32‑C3 `GPIO5` | L298N `IN2` | dupont F‑F |
| L298N `OUT1` | String wire 1 | string cable |
| L298N `OUT2` | String wire 2 | string cable |

On the L298N module you must **remove the “5V‑EN” jumper** and **keep the ENA jumper**.

## Step by step

> [!WARNING]
> Connect and reconnect everything only with the supply unplugged from the wall socket. Never open the supply or the original adapter, there is mains voltage inside. You only work with the low DC voltage at the supply output. Cutting the cable voids the warranty on the string. You do everything at your own risk.

### 1. Try the set with the original adapter

Before you cut anything, let the string run for at least a few hours, ideally a day, the way it came. If the unit is faulty, you can still return it under warranty.

The original adapter with the controller is not used any more. Keep it as a spare.

### 2. Check the new supply

Do not cut anything yet; you measure directly in the connector at the end of the supply cable.

- Find the OUTPUT line on the supply label. It must show the same voltage as the original adapter (30 or 31 V in the tested setup) and the DC symbol (⎓). If it says anything else, stop.
- Multimeter: black probe into COM, red probe into the voltage socket, dial on **V⎓, range 200**.
- Plug the supply into the wall socket and put the probes on the two contacts of the connector. The probes must not touch each other.
- Write the value down. With no load it tends to be a little higher than on the label. **Up to 35 V is fine.** If it is more, stop.
- Unplug the supply, wait 10 seconds and plug it in again. The voltage must come up by itself, without pressing a button. If the supply has a timer, leave it off, otherwise it would switch off the ESP as well after a few hours.

### 3. Cut the cables and mark plus

- Unplug the supply from the wall socket.
- Cut the **string cable** between the connector to the adapter and the first LED. Leave at least 20 cm on the string side. Keep the half with the connector together with the original adapter.
- Cut the **supply cable** about 10 cm before the connector.
- Strip about 7 mm from the ends of both the supply and the string wires and twist the strands.
- Spread the supply wires apart, plug the supply in and measure the voltage again (V⎓, range 200). If the multimeter shows a **positive** number, the wire under the red probe is **plus**. If the number has a minus sign, plus is under the black probe. Mark plus with a knot or a piece of tape.
- Unplug the supply again.

### 4. Check that the string is anti-parallel

- Hold (do not twist permanently) the **supply plus on wire 1** and the **minus on wire 2** and plug the supply in. **About half** of the LEDs should light up.
- Unplug the supply, swap the polarity and plug it in again. The **other half** should light up.

> [!IMPORTANT]
> If everything lights up with one polarity and nothing with the other, the string is not anti‑parallel and this guide does not apply to it. Such a string is driven with a single MOSFET.

### 5. Prepare the L298N module

- **Remove the “5V‑EN” jumper** (next to the three‑way terminal block, often labelled “5V_EN”, beside the 78M05 regulator). Without it the on‑board regulator is not connected to the supply voltage and the `+5V` terminal works as an input.
- **Keep the ENA jumper in place**; channel A then stays permanently enabled.
- Look at the large capacitor on the module. If it says “25V” and your supply has more, you have to desolder it. “35V” will do for a 30 V supply, “50V” or more is ideal.

### 6. Flash ESPHome to the ESP32‑C3

You flash the firmware over USB from a computer before wiring anything. At that point the board is powered from USB only. The procedure is in the [ESPHome](#esphome) section.

### 7. Wire the power section (without the ESP for now)

- The supply wire marked **plus** goes into the L298N `+12V` terminal, the other wire into the `GND` terminal. Swapping them would destroy both the L298N and the capacitor, so verify the polarity beforehand as described in step 3.
- Add short wires to the converter into the same terminals (`+12V` → `IN+`, `GND` → `IN−`). Twist the ends of the two wires for one terminal together first.
- Put the capacitor legs into the same terminals: **longer leg (+) into `+12V`**, **striped side (−) into `GND`**. An electrolytic capacitor connected the wrong way round bulges or bursts.
- Plug the supply in and measure the converter output with the multimeter (V⎓, range 20). It should be **5.0 to 5.3 V**. The easiest place to measure is on the ESP between the `5V` and `GND` pins once the USB cable is connected. If the converter has a display, it may show the input voltage, so do not rely on it. Then unplug the supply again.

### 8. Wire the ESP32‑C3 and the outputs

- `GPIO4` → `IN1` and `GPIO5` → `IN2`, both with dupont F‑F wires.
- `GND` on the ESP → `GND` terminal on the L298N, and `5V` on the ESP → `+5V` terminal on the L298N. Cut one end off each of these two dupont wires and strip it for the terminal.
- `OUT1` → wire 1 and `OUT2` → wire 2 of the string. The order does not matter.
- USB cable from the converter to the ESP.
- Check everything once more against the [connection table](#wiring).

### 9. First test

- Plug the supply in. The ESP connects to Wi‑Fi within a few seconds and the device shows as online in Home Assistant.
- Select the **Steady** program and turn the light on. **Both halves** must be lit.
- Go through the other programs and try the brightness and speed sliders.
- Let the string run for 15–20 minutes at full brightness and touch the L298N heatsink. It should be warm at most. Check the temperature of the supply as well.
- Unplug the supply and plug it in again. The build should start up and reconnect by itself.

### 10. Fit it into the enclosure

- Drill two 12.5 mm holes in the **bottom** wall of the enclosure and screw in the PG7 glands. Cables entering from below do not let water in.
- Run the supply cable through one gland and the string cable through the other. Tighten the glands so that the cable cannot be moved.
- Stick the boards down with double‑sided foam tape or screw them onto standoffs. **They must not touch each other**; the undersides of the boards have exposed solder joints.
- Put the L298N on standoffs and glue their feet to the bottom; do not drill into the bottom. Lay the ESP with its pins facing up, so you can push the dupont sockets on from above.
- Turn the ESP antenna (the end of the board with the zigzag trace) towards the wall, not towards metal or the L298N heatsink.
- Mount the enclosure under a roof overhang and lead the cables to it with a **drip loop** (the cable first drops below the enclosure and then rises into the gland). Protect the IP44 supply from direct rain.

## ESPHome

The configuration is in [`led-string.yaml`](led-string.yaml).

1. In Home Assistant open **ESPHome Device Builder** → **New device** → name `led-string` → type **ESP32‑C3**.
2. The wizard generates YAML with the keys `api: encryption: key` and `ota: password`. Copy both into `secrets.yaml` in the ESPHome Device Builder under the names `api_key` and `ota_password`. A template is in [`secrets.yaml.example`](secrets.yaml.example).
3. Replace the whole generated YAML with the contents of `led-string.yaml`.
4. Click **Install → Plug into this computer** and connect the board to the computer with a micro‑USB cable. This works in Chrome or Edge and only over HTTPS. Otherwise choose **Manual download** and flash the file through [web.esphome.io](https://web.esphome.io).
5. After flashing, a new device appears in Home Assistant. Add it.

What you can change in the configuration:

| Setting | Where | Note |
|---|---|---|
| Pins | `output:` → `pin` | GPIO4 and GPIO5 by default. |
| PWM frequency | `frequency` on both outputs | If the LEDs flicker on a phone camera, try `2000Hz`. |
| Maximum power | `max_power` on both outputs | 0.48 at most, so that the pulses do not overlap. A lower value reduces both brightness and heat. |
| Framework | `esp32:` → `framework` | Must be `esp-idf`; `phase_angle` does not work with Arduino. |
| Names | `esphome:` → `name`, `friendly_name`, the `select` options and the `number` name | Rename them freely, for example into your own language. Keep the order of the programs, the code selects them by position. |

Three entities appear in Home Assistant: the light `light.led_string`, the select `select.led_string_program` and the number `number.led_string_speed`. Check the real names in the device settings.

## Home Assistant

An example automation is in [`home-assistant/automations.yaml`](home-assistant/automations.yaml): a quarter of an hour before sunset it turns the string on with the Waves program at 80 %, and at 23:00 it fades it out.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Nothing lights up, the ESP is online | The L298N logic has no power | Check the wire ESP `5V` → L298N `+5V` and that the ENA jumper is in place. |
| Only one half lights up | One signal is missing | Check `GPIO5` → `IN2` (or `GPIO4` → `IN1`) and look for an `ledc` error in the ESPHome log. |
| It lights up, but nothing blinks in the programs | The program is “Steady”, or the speed is at its minimum | Switch the program and set the speed to 1. |
| The build fails with an error at `phase_angle` | Arduino framework | `esp32:` must contain `framework: type: esp-idf`. |
| The ESP keeps restarting | Weak power or a faulty USB cable | Replace the USB cable and measure whether the converter gives 5 V. |
| The LEDs flicker or show stripes on a phone camera | Low PWM frequency | Set `frequency: 2000Hz` on both outputs. |
| The lights go out after a few hours and the ESP is unreachable | The timer on the supply is on | Turn the timer on the supply off. Switching on and off is Home Assistant's job. |
| The string does not light up at all on the new supply | The supply has a lower voltage than the original adapter | The LEDs are in series and need the full voltage. Use a supply with the same voltage. |
| Slightly dimmer than with the original adapter | The L298N drops about 2 V | That is normal. A DRV8871 module, for example, has a smaller drop. |
| The L298N is hot | A short circuit or a high current | Disconnect at once and check that the OUT1 and OUT2 wires are not touching. |
| The supply is hot or cuts out | The supply is overloaded | Compare the power of the supply with the consumption of the string. Lower `max_power`, or use a stronger supply. |

## More than one string

### Two strings on one L298N, controlled independently

The L298N has two channels and the basic build uses only channel A. A second string of the same type goes on channel B. In Home Assistant it shows up as a second light with its own program and speed.

This runs in the tested setup: two strings on the one 30 V DC, 12 W supply, with the whole build drawing about 9 W.

**Extra parts:** one more PG7 cable gland and two dupont F‑F wires. No second ESP, converter or capacitor.

**Extra wiring:**

| From | To | Wire |
|---|---|---|
| ESP32‑C3 `GPIO6` | L298N `IN3` | dupont F‑F |
| ESP32‑C3 `GPIO7` | L298N `IN4` | dupont F‑F |
| L298N `OUT3` | Second string, wire 1 | string cable |
| L298N `OUT4` | Second string, wire 2 | string cable |

The **ENB jumper stays in place**, the same as ENA. It sits at the other end of the pin row `ENA – IN1 – IN2 – IN3 – IN4 – ENB` and usually comes fitted.

**Configuration:** use [`led-string-dual.yaml`](led-string-dual.yaml) instead of `led-string.yaml`. It adds a second pair of `ledc` outputs on LEDC channels 2 and 3, and each string keeps its own effect timing.

| Entity | What it does |
|---|---|
| `light.led_string` | String 1: on, off, brightness. Unchanged, so existing automations keep working. |
| `select.led_string_program`, `number.led_string_speed` | Program and speed of string 1. |
| `light.led_string_string_2` | String 2: on, off, brightness. |
| `select.led_string_program_2`, `number.led_string_speed_2` | Program and speed of string 2. |

**Things to check:**

- **Same voltage.** Both channels share one power input, so both strings must run on the same supply voltage.
- **Supply power.** The supply has to cover both strings. Measure the consumption with both strings at 100 % brightness on the “Steady” program; the effects draw less. If the first string dims when you switch on the second, the supply is at its limit.
- **Heat.** The L298N dissipates about twice as much. After an hour at full brightness the heatsink may be warm, but you should be able to keep a finger on it.
- **String type.** Check the second string the same way as the first before cutting it ([step 4](#4-check-that-the-string-is-anti-parallel)).

If you want both strings to always do the same thing, you do not need any of this: connect the second string in parallel to `OUT1` and `OUT2` and keep `led-string.yaml`. If the two strings alternate against each other in the effects, swap the wires of one of them. This variant has not been tested.

### A second string with its own supply

This has not been tested; it is a proposal.

- It needs a second L298N module with its own capacitor. The same ESP drives it from two more pins.
- The minus wires of both supplies are joined, the plus wires never.
- The ESP `5V` pin also feeds the `+5V` terminal of the second module, and its “5V‑EN” jumper is removed as well.

### Count strings in watts, not in LEDs

What matters is the measured consumption against the power of the supply, not the number of LEDs or the figure on the adapter label.

## Files in this repository

| File | Contents |
|---|---|
| [`led-string.yaml`](led-string.yaml) | ESPHome configuration for one string. |
| [`led-string-dual.yaml`](led-string-dual.yaml) | ESPHome configuration for two independently controlled strings on one L298N. |
| [`secrets.yaml.example`](secrets.yaml.example) | Template for `secrets.yaml`. |
| [`home-assistant/automations.yaml`](home-assistant/automations.yaml) | Example automation. |
| [`docs/schema.svg`](docs/schema.svg) | Wiring diagram of the single‑string build. |
| [`docs/index.html`](docs/index.html) | The guide as a standalone page with an interactive 3D model of the build and step checkboxes. It loads the Three.js library from a CDN. |

## License

[MIT](LICENSE). You use this guide at your own risk.

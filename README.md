# Projector lift in Home Assistant (Vogel's PPL 2035 + Shelly + ESP32 infrared)

One **Projector** switch that does everything, from a dashboard or by voice:

- **On:** the lift comes down, then the projector is switched on by infrared.
- **Off:** the projector is switched off, cools down for 5 minutes, and only then the lift goes up.
- **Optional:** "Hey Google, turn on the projector" on a [Google Nest](#voice-control-with-google-nest), and an [amplifier that switches on and off with it](#amplifier-and-tv).

It works without soldering and runs locally, only the optional voice control goes through Google. The wall buttons keep working. My projector is a 20-year-old Sony without a network connection or 12 V trigger output. The lift is a [Vogel's PPL 2035](https://vogels.com/en/p/ppl-2035-projector-lift-system), but any lift or screen with a 230 V up/down motor and built-in end stops should work the same way.

![The lowered lift with the projector](images/lift-down.jpg)

*The junction box with the 230 V wiring is still open in this photo. Always close it with a cover.*

> [!CAUTION]
> The lift part is 230 V wiring. Switch the breaker off, check with a voltage tester, and hire an electrician if you are not qualified. Projectors get hot: never let a lift close before the projector has cooled down. You use this at your own risk.

## How it works

```mermaid
flowchart LR
  V[Dashboard] --> S[Projector switch in Home Assistant]
  S -->|Wi-Fi| SH[Shelly 2PM Gen3]
  SH -->|230 V| L[Lift motor]
  S -->|Wi-Fi| A[AtomS3 + IR unit]
  A -->|infrared| P[Projector]
  G[Google Nest, optional] -.-> S
  S -.->|optional| AMP[Amplifier and TV]
  W[Wall buttons] --> SH
```

## Hardware

| Part | Notes |
| --- | --- |
| Projector lift with a 230 V up/down motor | Mine: Vogel's PPL 2035. It must have its own end stops |
| [Shelly 2PM Gen3](https://kb.shelly.cloud/knowledge-base/shelly-2pm-gen3) | About €20. Drives the motor, reads the wall buttons |
| Up/down push button | Momentary type. Mine is an EFAPEL |
| M5Stack AtomS3 or AtomS3 Lite | About €11 |
| M5Stack Unit IR | About €5, Grove cable included. Sends and receives infrared |
| USB-C cable and 5 V phone charger | Power for the AtomS3 |
| Original remote of the projector | Only once, to learn the code |

You also need Home Assistant with ESPHome Device Builder.

## Wiring

![Wiring diagram](wiring.svg)

| Shelly terminal | Connect to |
| --- | --- |
| L | Phase, and the common contact of the push button |
| N | Neutral, and the common wire of the motor |
| O1 | Motor wire for **down** |
| O2 | Motor wire for **up** |
| S1 | Push button **down** |
| S2 | Push button **up** |

- Find out which motor wire is which in the manual of your lift. Do not trust wire colours.
- Earth goes straight to the lift. The Shelly has no earth terminal.
- Was there a 12 V trigger relay (Vogel's PPA 905) between the supply and the lift? The Shelly replaces it.
- **No neutral (3 x 230 V grid)?** That is what I have. The second phase takes the place of the neutral. Both wires are then live, so the circuit needs a two-pole breaker.

The infrared part needs no wiring: click the Unit IR into the Grove port of the AtomS3 with the supplied cable. It uses GPIO1 (receive) and GPIO2 (send). Mine sits on the front of the projector, next to the lens:

<img src="images/ir-module.jpg" width="320" alt="The Unit IR on the front of the projector">

## Installation

### 1. Shelly

Do this **before you connect the motor**, because in the default switch mode both outputs can be on at once.

1. Power the Shelly, add it to your Wi-Fi and update it.
2. Set the device profile to **Cover**.
3. Set the input mode to two separate inputs (dual), type **Button**.
4. Set the maximum running time to **15 seconds** in both directions. My lift needs about 10. Measure yours and add a few seconds.
5. Breaker off, connect the motor, breaker on, and test with the wall buttons.
6. **Open must mean down.** If the lift goes the wrong way, reverse the direction in the Shelly settings.
7. Add the Shelly integration in Home Assistant and rename the cover to `cover.projector_lift`.

### 2. Infrared module

1. Open **Secrets** in ESPHome Device Builder and add the lines from [`secrets.example.yaml`](secrets.example.yaml) with your own values. Skip names that are already there.
2. Create a new device and paste [`projector-ir.yaml`](projector-ir.yaml).
3. Connect the AtomS3 by USB. Hold its reset button for about 2 seconds until the green LED lights up. That is download mode. Then choose **Install**. Later updates go over Wi-Fi.
4. Add the discovered device in Home Assistant.

### 3. Learn the code of your remote

1. Open the ESPHome log of the device.
2. Aim the remote at the Unit IR and press POWER.
3. Look for a line such as `Received Sony: data=0x0000542A, nbits=15`.
4. Fill in both values at the top of `projector-ir.yaml` and install again.
5. Press the button on the AtomS3. The projector should switch on.

Another brand? Set `dump: all` while learning, and replace `transmit_sony` with the [matching transmit action](https://esphome.io/components/remote_transmitter).

### 4. Position

The module must see the projector **when the lift is down**. Keep it within about 5 metres.

### 5. Home Assistant

1. Enable packages in `configuration.yaml` if you have not done so:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Copy [`projector_package.yaml`](projector_package.yaml) to `/config/packages/`.
3. Check the values in the table below, check the configuration and restart.
4. Put `input_boolean.projector` on your dashboard.

## Optional add-ons

### Voice control with Google Nest

I say "Hey Google, projector on" to any Nest in the house. It uses the free Google Assistant integration of Home Assistant, without a subscription. The full description is in [VOICE-CONTROL.md](VOICE-CONTROL.md), with [`google_assistant.example.yaml`](google_assistant.example.yaml) as an example.

### Amplifier and TV

[`amplifier_addon.yaml`](amplifier_addon.yaml) lets the rest of the room follow the Projector switch:

- **On:** the amplifier switches on and goes to the right input. The TV switches off.
- **Off:** the amplifier switches off straight away, while the projector cools down.
- **The TV stays off** while the projector is on, also when HDMI-CEC wakes it up. It can flash on for a few seconds.

It works one way: the projector is in charge. Switching on the amplifier for music does not lower the lift.

1. Add your amplifier to Home Assistant. Mine is a Denon AVR-X4300H, with the [Denon integration](https://www.home-assistant.io/integrations/denonavr/). Other brands work too, if they appear as a media player that can switch on and choose a source.
2. Let the amplifier listen in standby, otherwise it cannot be woken up. On my Denon: Setup > Network > **Network Control** > **Always On**. This uses a few watts more.
3. Look up the exact name of the input in **Developer tools > States**, under `source_list`.
4. Copy the file to `/config/packages/`, fill in the three values, check the configuration and restart.

No TV in the same room? Delete the parts marked `TV`.

## What you have to fill in

Search the files for `FILL IN`.

| Where | What |
| --- | --- |
| `secrets.yaml` | Wi-Fi name and password, API key, passwords |
| `projector-ir.yaml` | `sony_data` and `sony_nbits` of your own remote |
| `projector_package.yaml` | Entity IDs of the lift and the two buttons, if yours differ |
| `projector_package.yaml` | Times: 12 s lift travel, 90 s warm-up, 300 s cooling |
| `amplifier_addon.yaml`, optional | Your amplifier, its input and your TV |
| `google_assistant.example.yaml`, optional | Your Google project ID |

## Good to know

- A Sony projector needs POWER **twice** to switch off, and ignores it while warming up. The script handles both.
- Infrared is one-way. Home Assistant only knows what it sent, not whether the projector really reacted. If you use the original remote, the two can get out of step.
- Every 2 minutes, a safety check raises the lift if the switch is off and the lift is down. So if you lower the lift with the wall button only, it goes back up by itself.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| No code in the log | Swap GPIO1 and GPIO2 in `projector-ir.yaml` |
| Projector does not react | Hold the module 50 cm from the projector's IR window. Does it work there? Then it is range or aim |
| Projector asks to confirm, but stays on | Change the 1500 ms delay between the two presses |
| Lift stops halfway | Increase the maximum running time in the Shelly |
| One wall button does nothing | Look at the input state in the Shelly app. No change when you press: check the wire and the button |

## Based on and related projects

The automation and the infrared config are my own. They stand on:

- [ESPHome remote transmitter](https://esphome.io/components/remote_transmitter): sends and receives the infrared codes
- [Google Assistant integration for Home Assistant](https://www.home-assistant.io/integrations/google_assistant/): the voice control
- [Shelly integration for Home Assistant](https://www.home-assistant.io/integrations/shelly/): controls the lift as a cover

Useful if your hardware is different:

- [homeassistant-xyscreens](https://github.com/rrooggiieerr/homeassistant-xyscreens): projector screens and lifts with an RS485 connection
- [Projector Screen with Shelly](https://community.home-assistant.io/t/projector-screen-with-shelly/352355): a forum topic about a motorised screen
- [BenQ Projector Infrared](https://www.home-assistant.io/integrations/benq_projector_infrared): ready-made integration for BenQ projectors

## Support

Did this save you some time? You can [buy me a coffee](https://buymeacoffee.com/steviev). Questions and improvements are welcome as an issue.

## Status

The files here are a cleaned-up English version of what runs in my house. They pass the ESPHome 2026.12 and Home Assistant configuration checks, but I have not flashed them in exactly this form. If something is wrong, please open an issue.

License: [MIT](LICENSE). Not affiliated with Vogel's, Shelly, Sony or M5Stack.

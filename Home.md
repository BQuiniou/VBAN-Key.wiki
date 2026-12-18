# VBAN-Key

VBAN-Key turns a handful of push buttons and a few euros of ESP32-C3 into a
physical control surface for [Voicemeeter](https://vb-audio.com/Voicemeeter/index.htm),
MT128 and [Matrix](https://vb-audio.com/Matrix/index.htm) — over Wi-Fi, with no
driver, no plug-in, and no software running on the audio machine.

- [VB-Audio ecosystem integration](#vb-audio-ecosystem-integration) — what it
  replaces and how the configuration maps to Macro Buttons.
- [Building a prototype](#building-a-prototype) — parts, wiring, and a working
  example on a breadboard, including [output LEDs](#wire-outputs).
- [Firmware setup and usage](https://github.com/BQuiniou/VBAN-Key#building-and-using)
  — testing, configuration, Wi-Fi provisioning, and flashing.

---

# VB-Audio ecosystem integration

VBAN-Key is a hardware companion to [Voicemeeter](https://vb-audio.com/Voicemeeter/index.htm),
[MT128](https://vb-audio.com/mt128/MT128pro.htm), [Matrix](https://vb-audio.com/Matrix/index.htm).
It speaks the same VBAN TEXT protocol that VB Audio software already listens to, so it needs no driver,
no plug-in, and no software running on the audio machine.

## A hardware replacement for Macro Buttons

[Voicemeeter Macro Buttons](https://vb-audio.com/Voicemeeter/macrobuttons.htm)
put a grid of scriptable buttons on screen: each one sends a request script to
Voicemeeter when pressed and, optionally, another one when released.

Any on-screen Macro Button can be replicated on a VBAN-Key keyboard. A physical
button, a few euros of ESP32-C3 and switches, sends the very same request over
Wi-Fi — with no window to keep visible, no mouse to reach for, and no focus
stolen from the game or the meeting.

The two mechanisms coexist. VBAN-Key does not replace or reconfigure the Macro
Buttons application; it simply sends the same requests from the outside, so a
button on the keyboard and a button on screen can drive the same action.

## The configuration syntax is compatible

VBAN-Key sends the payload of a `SendText()` instruction to Voicemeeter
verbatim, as a VBAN TEXT packet. That payload is the Voicemeeter request script
language — exactly what a Macro Button request field contains.

Building a keyboard is therefore mostly copy and paste: take the script from a
Macro Button's request field, drop it inside `SendText("vban1", ... )` in
`config/device/config.toml`.

| Macro Button          | VBAN-Key `[[button]]`   |
| --------------------- | ----------------------- |
| Request on button ON  | `on = '''...'''`        |
| Request on button OFF | `off = '''...'''`       |
| 2 positions button    | `type = "latch"`        |
| Push button           | `type = "momentary"`    |

For example, a Macro Button whose ON request is:

    Strip(0).mute = 1;
    Strip(1).mute = 1;

becomes:

    [[button]]
    id      = 1
    type    = "latch"
    gpi_pin = 4
    on = '''
    SendText("vban1",
      Strip(0).mute = 1;
      Strip(1).mute = 1;
    );
    '''
    off = '''SendText("vban1", Strip(0).mute = 0; Strip(1).mute = 0;);'''

Line breaks, indentation, and comments inside the payload are preserved and
parsed by Voicemeeter, so long scripts can be pasted as they are.

## Beyond copy and paste

A VBAN-Key button script is a small sequence, not a single request. It can
chain several `SendText()` calls to different Voicemeeter machines, insert a
`Wait(500)` between them, and emit MIDI with `SendMidi()` — useful to trigger
to drive any other MIDI listener on the network.

## Voicemeeter drives the keyboard's outputs

VBAN-Key also listens. Each `[[gpo]]` block turns a GPIO into an output, and a
`[[text_in]]` block accepts VBAN TEXT packets on a stream name. Every
`GPO[<id>] = 1;` or `GPO[<id>] = 0;` statement in such a packet switches that
output, so a Macro Button can light a lamp or close a relay next to the
keyboard.

    [[text_in]]
    stream_name = "GPO1"

    [[gpo]]
    id      = 1
    gpo_pin = 10

In the Macro Buttons VBAN configuration dialog, set one outgoing TEXT stream to
the keyboard's IP address with the stream name `GPO1`, then send the statements
from a button's request field:

    BEGIN_SECTION("vban1")
    GPO[1] = 1;
    END_SECTION

The same output can also follow a keyboard button with `gpo = 1` in its
`[[button]]` block, and one keyboard can drive another's outputs with
`SendText("vban1", GPO[1] = 1;)`. Every output is off at power-up.

## Requirements

- Voicemeeter with VBAN switched **On**, an incoming TEXT stream enabled for the
  commands, and an incoming MIDI stream if `SendMidi()` is used.
- A TEXT payload fits one VBAN packet: 1436 bytes maximum. Split very long
  scripts across several `SendText()` calls.

---

# Building a prototype

This guide shows how to assemble a simple VBAN-Key prototype on a breadboard.
The [README](https://github.com/BQuiniou/VBAN-Key#building-and-using) covers
testing, configuration, Wi-Fi provisioning, and flashing.

## Parts

- ESP32-C3 SuperMini board
- Two header strips
- One normally-open push button per input
- Breadboard and hookup wire
- Soldering iron
- Data-capable USB cable

The reference board is marked **TENSTAR ROBOT**, **ESP32-C3**, and
**Super Mini**.

<img src="assets/prototype-board.jpg" alt="ESP32-C3 SuperMini and header strips" width="600">

## Prepare the board

Disconnect USB power before soldering or changing the wiring.

Solder the two header strips to the board. Keep them perpendicular so the board
fits cleanly into the breadboard.

<img src="assets/prototype-soldered-headers.jpg" alt="Soldered header strips" width="600">

## Select GPIO pins

Recommended button inputs are:

`GPIO0`, `GPIO1`, `GPIO3`, `GPIO4`, `GPIO5`, `GPIO6`, `GPIO7`, and `GPIO10`.

`GPIO20` and `GPIO21` may also be used when UART0 is not needed.

Avoid:

- `GPIO2`, `GPIO8`, and `GPIO9`: startup strapping pins
- `GPIO8`: also connected to the board LED
- `GPIO9`: also connected to the BOOT button
- `GPIO12`–`GPIO17`: used by flash
- `GPIO18` and `GPIO19`: used by native USB

See the
[ESP32-C3 GPIO documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/peripherals/gpio.html)
and
[hardware design guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/schematic-checklist.html)
for the electrical details.

## Wire the buttons

Connect one terminal of every button to `G` (ground). Connect the other terminal
of each button to its selected GPIO pin.

The firmware enables the ESP32-C3 internal pull-up resistors, so no external
resistors are required. A released button reads high; pressing it connects the
input to ground.

<img src="assets/prototype-switch-wiring.jpg" alt="Buttons wired to a shared ground" width="600">

Install the controller on the breadboard and connect each button wire to its
configured GPIO.

<img src="assets/prototype-complete.jpg" alt="Breadboard prototype" width="600">

## Wire outputs

Outputs use the same recommended pins as buttons, but a pin is either an input
or an output. The firmware refuses outputs on `GPIO2`, `GPIO8`, `GPIO9`, and
`GPIO11`–`GPIO19`. Never configure an output on a pin wired to a button:
pressing it would short the driven pin to ground.

Test outputs with an LED and a 150 Ω resistor. With a red LED such as the
[Kingbright WP7113ID](https://www.kingbrightusa.com/images/catalog/SPEC/WP7113ID.pdf)
(1.9 V at 10 mA), 150 Ω from 3.3 V gives about 9 mA. Wire it according to the
output's `active_low` setting so that a lit LED means the output is on:

| `active_low` | Wiring                                         |
| ------------ | ---------------------------------------------- |
| `false`      | GPIO → 150 Ω → LED anode → LED cathode → `G`   |
| `true`       | `3V3` → LED anode → LED cathode → 150 Ω → GPIO |

An ESP32-C3 pin sources at most 40 mA
([datasheet](https://documentation.espressif.com/esp32-c3_datasheet_en.pdf),
§5). Anything larger, such as a relay coil, needs a transistor driver and a
flyback diode across the coil; see Omron's notes on
[transistor drive](https://components.omron.com/eu-en/faq/relays/FAQE10040) and
[coil surge suppression](https://components.omron.com/sg-en/faq/relays/FAQE10041).
Ready-made relay modules include both.

## Configure and test

Follow the README’s
[Test the inputs](https://github.com/BQuiniou/VBAN-Key#1-test-the-inputs)
step first.

The repository ships two tracked starting points in `config/examples/`:

- `voicemeter-4mutes.toml` — four buttons on `GPIO4`–`GPIO7` driving Voicemeeter
  mute, including a two-second unmute burst. This guide uses it.
- `voicemeter-2buttons.toml` — a commented reference of every configuration key,
  with one latch button, one momentary button, and both a TEXT and a MIDI
  stream.
- `gpo-button-and-remote.toml` — one output following a button and one driven
  by incoming `GPO[n]` commands.

Copy one to the device configuration and edit it:

    mkdir -p config/device
    cp config/examples/voicemeter-4mutes.toml config/device/config.toml

Determine the IP address of the computer running Voicemeeter. In
`config/device/config.toml`:

- Set `[wifi].ssid` to the Wi-Fi network used by the device.
- Set `[global].default_ip_address` to the Voicemeeter computer’s IP address.
  It applies to every stream; a `[[text_out]]` or `[[midi_out]]` block may
  override it with its own `ip_address`.
- Keep the example stream name `Command1` and UDP port `6980`.
- Set each button’s `gpi_pin` to match the prototype wiring.

Do not copy the IP address shown in the screenshot; it is specific to that
network.

In Voicemeeter:

1. Open the **VBAN** configuration window.
2. Switch global VBAN **On**.
3. Enable the incoming TEXT stream named `Command1`.
4. Keep UDP port `6980`. The source address may remain unrestricted.

`voicemeter-4mutes.toml` sends no MIDI. If you start from
`voicemeter-2buttons.toml` instead, also enable the incoming MIDI stream named
`MIDI1`.

<img src="assets/voicemeeter-vban-settings.png" alt="Voicemeeter VBAN configuration" width="600">

Complete the README’s
[Wi-Fi provisioning](https://github.com/BQuiniou/VBAN-Key#2-configure-and-provision-wi-fi)
and
[firmware flashing](https://github.com/BQuiniou/VBAN-Key#3-build-and-flash-vban-key)
steps.

## Expected result

With `voicemeter-4mutes.toml`:

- Button 1 (`GPIO4`) unmutes `Strip(0)` on the first press and mutes it on the
  next one.
- Button 2 (`GPIO5`) does the same on `Strip(1)`.
- Button 3 (`GPIO6`) is momentary: `Bus(0)` is unmuted while the button is held
  and muted again on release.
- Button 4 (`GPIO7`) unmutes `Bus(1)`, waits two seconds, then mutes it. A latch
  emits no event on release, so the wait always runs to completion and every
  press produces the same two-second burst.

[Watch the prototype control Voicemeeter](https://youtube.com/shorts/hoob8VXe7G8).

---

# GPO implementation demonstrator

This demonstrator switches a USB-powered LED "On Air" sign through a relay
driven by output GPO 1. A keyboard button and a Voicemeeter Macro Button both
turn the sign on and off.

The button and the output sit on the same board only to keep the test bench
small. The button does not drive the output directly: it sends a
`GPO[1] = 1;` / `GPO[1] = 0;` VBAN TEXT packet over Wi-Fi to the board's own IP
address, and the output follows the packet it receives on the `GPO1` stream.
The same packet from another VBAN-Key or from a Macro Button has the same
effect.

## Parts

- The prototype above, with one push button on `GPIO4`
- A breadboard 5 V power module and its external supply
- TE Connectivity **IM03** signal relay (5 V monostable coil, 178 Ω, about 28 mA)
- A small NPN transistor (2N2222, BC547, …) and a 1 kΩ resistor
- A 1N4148 diode
- A 5 V LED sign that lights when powered; its controller input is `I+` / `I−`

## Schematic

<img src="assets/gpo-relay-schematic.png" alt="GPO 1 drives a relay that powers an LED sign" width="800">

Source: [`assets/gpo-relay-schematic.svg`](assets/gpo-relay-schematic.svg).

## Wiring

1. Power module `+5V` and `GND` to the breadboard rails.
2. SuperMini `5V` to the +5 V rail and `G` to the GND rail.
3. Relay pin 1 (coil +) to the +5 V rail; relay pin 8 (coil −) to the NPN
   collector; NPN emitter to the GND rail.
4. `GPIO10` (output GPO 1) → 1 kΩ → NPN base.
5. Diode across the coil: band (cathode) on pin 1, other end on pin 8.
6. Relay pin 3 (COM) to the +5 V rail; relay pin 4 (NO) to the sign's `I+`;
   sign's `I−` to the GND rail.
7. Push button between `GPIO4` (input button 1) and the GND rail. It has no
   electrical link to the relay circuit: its only path to GPO 1 is the VBAN
   packet.

The IM relay coil is polarized. Seen from the top, the coil pins sit beyond the
wide 3.2 mm gap, and pin 1 is bottom-left: pins 1-2-3-4 form the bottom row and
8-7-6-5 the top row. With the coil reversed, the relay stays at rest even though
it receives 5 V.

On the Tenstar SuperMini, the `5V` pin is tied to USB VBUS
([analysis](https://sigmdel.ca/michel/ha/esp8266/super_mini_esp32c3_en.html)).
Remove the `5V` wire whenever USB is connected for flashing or logging, and keep
`G` connected.

## Configuration

Set `default_ip_address` to the board's own IP address, shown in the log at
boot:

    [global]
    default_ip_address = "192.168.1.57"
    default_port       = 6980

    [[text_out]]
    id          = 1
    stream_name = "GPO1"

    [[text_in]]
    stream_name = "GPO1"

    [[gpo]]
    id         = 1
    gpo_pin    = 10
    active_low = false

    [[button]]
    id      = 1
    type    = "latch"
    gpi_pin = 4
    on  = '''SendText("vban1", GPO[1] = 1;);'''
    off = '''SendText("vban1", GPO[1] = 0;);'''

To drive the output of another board instead, set `default_ip_address` to that
board's address; the wiring stays the same.

## Expected result

- Each press of the button toggles the sign; the log shows `Button 1 ON`, then
  `GPO 1 WRITE HIGH (GPIO10)` once the packet comes back, and the reverse on
  the next press.
- A Macro Button sending `GPO[1] = 1;` or `GPO[1] = 0;` on the `GPO1` stream
  switches the sign remotely.
- The sign is off at power-up.

<img src="assets/gpo-demonstrator.jpg" alt="GPO demonstrator: relay on the breadboard switching the LED sign" width="600">

## Voicemeeter Macro Button

In Macro Buttons, open the system menu and choose **VBAN Configuration**. Under
**VBAN-TEXT output Streams**, enable the first stream (`vban1` in scripts), name
it `GPO1`, set **IP Address To** to the board's IP address and keep UDP port
`6980`. The stream name must match the board's `[[text_in]]` exactly, case
included.

<img src="assets/macro-buttons-vban-config.png" alt="Macro Buttons VBAN configuration: TEXT output stream GPO1 to the board" width="600">

The addresses in the screenshot are examples: `192.168.1.57` is the board,
`192.168.1.36` the computer running Macro Buttons. Use your own network's
addresses.

Then configure a button:

1. **Button Type**: `2 Positions`.
2. **Request for Button ON / Trigger IN**: `SendText("vban1", GPO[1] = 1;);`
3. **Request for Button OFF / Trigger OUT**: `SendText("vban1", GPO[1] = 0;);`

<img src="assets/macro-button-gpo1.png" alt="Macro Button configuration sending GPO[1] = 1; and GPO[1] = 0;" width="600">

Each click toggles the sign.

[Watch the Macro Button switch the sign](https://youtube.com/shorts/y_ju_Tb3MF8).


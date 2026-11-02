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

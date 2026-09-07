# VB-Audio ecosystem integration

VBAN-Key is a hardware companion to
[Voicemeeter](https://vb-audio.com/Voicemeeter/index.htm). It speaks the same
VBAN TEXT and MIDI protocols that Voicemeeter already listens to, so it needs no
driver, no plug-in, and no software running on the audio machine.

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

## Requirements

- Voicemeeter with VBAN switched **On**, an incoming TEXT stream enabled for the
  commands, and an incoming MIDI stream if `SendMidi()` is used.
- A TEXT payload fits one VBAN packet: 1436 bytes maximum. Split very long
  scripts across several `SendText()` calls.

See [Building a prototype](Building-a-prototype) for the wiring, the Voicemeeter
VBAN settings, and a working example.

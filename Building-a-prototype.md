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

![ESP32-C3 SuperMini and header strips](assets/prototype-board.jpg)

## Prepare the board

Disconnect USB power before soldering or changing the wiring.

Solder the two header strips to the board. Keep them perpendicular so the board
fits cleanly into the breadboard.

![Soldered header strips](assets/prototype-soldered-headers.jpg)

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

![Buttons wired to a shared ground](assets/prototype-switch-wiring.jpg)

Install the controller on the breadboard and connect each button wire to its
configured GPIO.

![Breadboard prototype](assets/prototype-complete.jpg)

## Configure and test

Follow the README’s
[Test the inputs](https://github.com/BQuiniou/VBAN-Key#1-test-the-inputs)
step first.

Determine the IP address of the computer running Voicemeeter. In
`config/device/config.toml`:

- Set `[wifi].ssid` to the Wi-Fi network used by the device.
- Set `ip_address` in both `[[text]]` and `[[midi]]` to the Voicemeeter
  computer’s IP address.
- Keep the example stream names `Command1` and `MIDI1`.
- Set each button’s `gpi_pin` to match the prototype wiring.

Do not copy the IP address shown in the screenshot; it is specific to that
network.

In Voicemeeter:

1. Open the **VBAN** configuration window.
2. Switch global VBAN **On**.
3. Enable the incoming MIDI stream named `MIDI1`.
4. Enable the incoming TEXT stream named `Command1`.
5. Keep UDP port `6980`. The source address may remain unrestricted.

![Voicemeeter VBAN configuration](assets/voicemeeter-vban-settings.png)

Complete the README’s
[Wi-Fi provisioning](https://github.com/BQuiniou/VBAN-Key#2-configure-and-provision-wi-fi)
and
[firmware flashing](https://github.com/BQuiniou/VBAN-Key#3-build-and-flash-vban-key)
steps.

## Expected result

With the example configuration:

- Successive presses of button 1 toggle mute on the first Voicemeeter strip.
- Button 2 unmutes the first strip while held and mutes it when released.
- The `MIDI1` row shows the MIDI message sent by button 1.

[Watch the prototype control Voicemeeter](assets/prototype-demo.mp4).

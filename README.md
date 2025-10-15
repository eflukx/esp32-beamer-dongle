# ESP32 Serial Dongle

This repository contains the KiCad project files for an ESP32-based serial dongle. This device is designed to provide a versatile serial communication interface, leveraging the ESP32's Wi-Fi and Bluetooth capabilities for wireless serial bridging and integration with smart home systems.

![ESP32 Serial Dongle Render](rendertje.png)

## Features

*   **ESP32-S3-MINI-1 Module:** A powerful Wi-Fi and Bluetooth LE module from Espressif, enabling advanced connectivity features.
    **USB-C Connector:** For power and data communication, connected to the native USB interface of the ESP32-S3.
*   **DB9 Connector:** A standard RS232 serial port connector, for compatibility with traditional serial devices like beamers.
*   **User Button:** For potential user interaction, such as resetting the device or entering a programming mode.
*   **RGB LED:** For visual feedback and status indication.
*   **6 External IO Pins:** Additional pins for connecting external components or sensors, expanding the dongle's functionality.

## Intended Use

This ESP32 Serial Dongle is primarily intended for:

*   **Beamer Control:** Interfacing with and controlling projectors (beamers) via their RS232 serial port.
*   **Home Assistant Integration:** Seamlessly integrating serial-controlled devices into a Home Assistant smart home setup, enabling automation and remote control.

## Project Files

The project is designed using KiCad and includes the following main files:

*   `esp32_serial_dongle.kicad_pro`: KiCad project file.
*   `esp32_serial_dongle.kicad_sch`: Schematic diagram of the dongle.
*   `esp32_serial_dongle.kicad_pcb`: PCB layout file.

## Schematic

![Schematic of the ESP32 Serial Dongle](esp32_serial_dongle.svg)

## Optoma RS232 Control Protocol

This section details the RS232 commands for controlling Optoma projectors, which is a primary use case for this ESP32 dongle.

### Communication Settings

Before sending any commands, the serial interface must be configured with the correct parameters. While these can vary slightly between models, the most common settings are:

  * **Baud Rate:** 9600 (some models may use 19200, 38400, or 115200)
  * **Data Bits:** 8
  * **Parity:** None
  * **Stop Bits:** 1
  * **Flow Control:** None

### Command Syntax

Optoma commands follow a straightforward ASCII-based structure. All commands must end with a **carriage return** character (`\r`).

  * **Set (Write) Command:** Used to change a setting on the projector.

      * **Format:** `~<ID><Command><Value>\r`
      * **Example (Power On):** `~001 1\r`

  * **Get (Read) Command:** Used to query the current status of a setting.

      * **Format:** `~<ID><Command>?\r`
      * **Example (Query Power Status):** `~001 0?\r`

**Components:**

  * `~`: The start character for most commands. Some legacy models may use a different prefix.
  * `<ID>`: A two-digit projector ID, typically `00`. For this project, you can hardcode it to `00` unless you are controlling multiple projectors.
  * `<Command>`: A numeric code representing the function to control (e.g., `1` for Power).
  * `<Value>`: The parameter for the command (e.g., `1` for 'On').
  * `?`: The character used to signify a 'Get' request.
  * `\r`: The carriage return character, which executes the command.

### Responses

After a command is sent, the projector will respond over the serial line.

  * **Success:** For a 'Set' command, the projector might respond with `OK` or `P` (Pass). For a 'Get' command, it will return the requested value, often echoing the command format (e.g., `~001 0 1\r` indicating power is on).
  * **Failure/Error:** If the command is invalid or the value is out of range, the projector will typically respond with `FAIL`, `F`, or `INV` (Invalid).

### Common Commands

The following table lists some of the most frequently used commands. Please **refer to your specific projector's user manual** for a complete and accurate command list, as they can vary between models.

| Function         | Command Code | Value/Parameter                                     | Type  | Description                                                                 |
| ---------------- | ------------ | --------------------------------------------------- | ----- | --------------------------------------------------------------------------- |
| **Power** | `0`          | `0`: Off<br>`1`: On                                 | R/W   | Turns the projector on or off.                                              |
| **Picture Mute** | `2`          | `0`: Mute Off<br>`1`: Mute On<br>`2`: Mute Invert    | R/W   | Blanks or un-blanks the screen (also called AV Mute).                       |
| **Input Source** | `3`          | `1`: VGA1<br>`2`: VGA2<br>`3`: HDMI1<br>`4`: S-Video<br>`5`: Composite<br>`8`: HDMI2 | R/W   | Selects the active video input source.                                      |
| **Aspect Ratio** | `4`          | `1`: 4:3<br>`2`: 16:9<br>`3`: Native<br>`4`: Auto     | R/W   | Changes the display's aspect ratio.                                         |
| **Lamp Hours** | `5`          | N/A (Read-only)                                     | Read  | Queries the total number of hours the lamp has been in use.                 |
| **Volume** | `8`          | `0`-`10`: Sets the volume level                     | R/W   | Sets the internal speaker volume.                                           |
| **Audio Mute** | `9`          | `0`: Mute Off<br>`1`: Mute On                        | R/W   | Mutes or un-mutes the internal speaker.                                     |
| **Brightness** | `12`         | `0`-`100`: Brightness level (often in steps of 10)  | R/W   | Adjusts the image brightness. The default value is typically 50.            |
| **Contrast** | `13`         | `0`-`100`: Contrast level (often in steps of 10)    | R/W   | Adjusts the image contrast. The default value is typically 50.              |
| **Model Name** | `97`         | N/A (Read-only)                                     | Read  | Queries the projector's model name.                                         |

### Practical Examples

Here are a few examples of complete command strings you would send from the ESP32.

  * **Turn the projector ON:**

    ```
    ~000 1\r
    ```

  * **Switch to the HDMI 1 input:**

    ```
    ~003 3\r
    ```

  * **Query the current lamp hours:**

    ```
    ~005?\r
    ```

      * *Expected Response (e.g., 1234 hours):* `~005 1234\r`

-----

## ESPHome Integration

[ESPHome](https://esphome.io/) is a framework for programming ESP32 and ESP8266 devices using simple YAML configuration files. It's the perfect way to make this dongle a native, first-class citizen in Home Assistant. 🏠

By flashing the dongle with an ESPHome firmware, you can create custom switches, sensors, and selectors that directly translate to RS232 commands, allowing for seamless automation and control from your dashboard.

### Example Configuration Files

Below are two examples for configuring the dongle with ESPHome to control an Optoma projector.

**Note:** The `tx_pin` and `rx_pin` values are placeholders. You must assign them to the GPIOs connected to the MAX3232 chip on the PCB.

#### 1\. Basic Configuration

This is the simplest configuration to get started. It sets up the device on your Wi-Fi and creates two template switches in Home Assistant: one for power and one for AV Mute. These are "optimistic" switches, meaning Home Assistant assumes the command was successful without waiting for feedback.

```yaml
# esp32-projector-basic.yaml
esphome:
  name: projector-control
  friendly_name: Projector Control

esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: arduino

# Enable Wi-Fi
wifi:
  ssid: "YourWiFi_SSID"
  password: "YourWiFi_Password"

# Enable Home Assistant API
api:

# Enable over-the-air updates
ota:

# Configure the UART for RS232 communication
uart:
  id: projector_serial
  tx_pin: GPIO17 # Change to the correct TX pin
  rx_pin: GPIO18 # Change to the correct RX pin
  baud_rate: 9600

# Create switches that will appear in Home Assistant
switch:
  - platform: template
    name: "Projector Power"
    icon: "mdi:power"
    optimistic: true
    turn_on_action:
      - uart.write: "~000 1\r"
    turn_off_action:
      - uart.write: "~000 0\r"

  - platform: template
    name: "Projector AV Mute"
    icon: "mdi:video-off"
    optimistic: true
    turn_on_action:
      - uart.write: "~002 1\r" # Mute ON
    turn_off_action:
      - uart.write: "~002 0\r" # Mute OFF
```

#### 2\. Advanced Configuration with Feedback

This configuration provides a more robust integration. It reads and parses responses from the projector to accurately reflect its state in Home Assistant. It includes a power switch, an input source selector, and a sensor for lamp hours.

```yaml
# esp32-projector-advanced.yaml
esphome:
  name: projector-control-advanced
  friendly_name: Projector Control Advanced

# (Add wifi, api, ota, and esp32 sections from the basic example)
# ...

# Configure the UART
uart:
  id: projector_serial
  tx_pin: GPIO17 # Change to the correct TX pin
  rx_pin: GPIO18 # Change to the correct RX pin
  baud_rate: 9600
  stop_bits: 1 # Explicitly define for clarity

# This text sensor captures all line-based responses from the projector
text_sensor:
  - platform: uart
    uart_id: projector_serial
    name: "Projector Serial Response"
    internal: true # Hide from Home Assistant UI, used for automation only
    on_value:
      then:
        # Lambda to parse responses and update entity states
        - lambda: |-
            // Example response for power OFF: ~000 0
            if (x.rfind("~000 0", 0) == 0) {
              id(projector_power).publish_state(false);
            }
            // Example response for power ON: ~000 1
            else if (x.rfind("~000 1", 0) == 0) {
              id(projector_power).publish_state(true);
            }
            // Example response for lamp hours: ~005 1234
            else if (x.rfind("~005", 0) == 0) {
              // Extract the numeric value after the space and publish it
              auto val = x.substr(5);
              id(projector_lamp_hours).publish_state(atoi(val.c_str()));
            }

# A sensor to display the lamp hours
sensor:
  - platform: template
    name: "Projector Lamp Hours"
    id: projector_lamp_hours
    unit_of_measurement: "h"
    icon: "mdi:lamp"

# A switch to control power that updates its state based on feedback
switch:
  - platform: template
    name: "Projector Power"
    id: projector_power
    icon: "mdi:power"
    # This switch is not optimistic; its state is controlled by the lambda above
    turn_on_action:
      - uart.write: "~000 1\r"
    turn_off_action:
      - uart.write: "~000 0\r"

# A dropdown menu (select) to change the input source
select:
  - platform: template
    name: "Projector Source"
    id: projector_source
    optimistic: true # For simplicity, we can keep this optimistic
    options:
      - "HDMI 1"
      - "HDMI 2"
      - "VGA"
    set_action:
      - lambda: |-
          if (x == "HDMI 1") {
            id(projector_serial).write("~003 3\r");
          } else if (x == "HDMI 2") {
            id(projector_serial).write("~003 8\r");
          } else if (x == "VGA") {
            id(projector_serial).write("~003 1\r");
          }

# A button to manually ask the projector for its current status
button:
  - platform: template
    name: "Projector Refresh Status"
    icon: "mdi:refresh"
    on_press:
      then:
        # Send query commands for power and lamp hours
        # A small delay helps prevent overwhelming the projector
        - uart.write: "~000?\r"
        - delay: 200ms
        - uart.write: "~005?\r"
```

-----


## License

This project is licensed under the [MIT License](LICENSE).

# Hand-Gestured Controlled Robotic Arm

An ESP32-based robotic arm controlled by hand orientation and finger flexion. A glove-mounted ESP32 reads an MPU6050, a flex sensor, and a mode button, then sends the measurements over ESP-NOW to a second ESP32 that drives the arm.

## How It Works

The project contains two Arduino sketches:

- **Sender:** Reads glove orientation from the MPU6050 Digital Motion Processor (DMP), samples a flex sensor, and transmits the data wirelessly.
- **Receiver:** Converts the received gesture data into step and direction signals for the base, shoulder, and elbow motors, plus a PWM angle for the gripper servo.

The mode button selects whether wrist roll controls the shoulder or the elbow. Wrist pitch controls the base, and the flex sensor controls the gripper.

## Features

- Low-latency, connectionless communication between two ESP32 boards using ESP-NOW
- MPU6050 yaw, pitch, and roll acquisition through the DMP
- Gesture control for three stepper-driven axes
- Flex-sensor control of a servo-driven gripper
- Shoulder and elbow homing with limit switches
- Step limits and motion thresholds to restrict travel
- Serial output for setup and sensor diagnostics

## Hardware

The firmware expects the following components:

- Two ESP32 development boards
- MPU6050 accelerometer and gyroscope module
- One flex sensor with a suitable voltage-divider circuit
- One mode-selection button
- Three stepper motors with step/direction/enable drivers
- One servo motor for the gripper
- Two limit switches for shoulder and elbow homing
- A robotic arm mechanism and appropriate external motor power supplies

### Sender Pinout

| Component | ESP32 pin |
|---|---:|
| Mode button | GPIO 18 |
| Flex sensor analog output | GPIO 36 |
| MPU6050 SDA | Default ESP32 I2C SDA (typically GPIO 21) |
| MPU6050 SCL | Default ESP32 I2C SCL (typically GPIO 22) |

The sender configures the mode button as a plain `INPUT`, so the external circuit must provide a defined high or low level.

### Receiver Pinout

| Axis/component | Enable | Direction | Step/PWM |
|---|---:|---:|---:|
| Base stepper driver | GPIO 21 | GPIO 19 | GPIO 18 |
| Shoulder stepper driver | GPIO 25 | GPIO 26 | GPIO 27 |
| Elbow stepper driver | GPIO 5 | GPIO 17 | GPIO 16 |
| Gripper servo | - | - | GPIO 33 |

| Limit switch | ESP32 pin | Input mode |
|---|---:|---|
| Shoulder | GPIO 12 | `INPUT_PULLUP` |
| Elbow | GPIO 13 | `INPUT_PULLUP` |

> [!CAUTION]
> The receiver moves the gripper and homes the shoulder and elbow during startup. Keep the mechanism clear, verify the limit switches, and be ready to disconnect motor power before uploading or resetting the board.

## Software Requirements

- Arduino IDE or another environment capable of building Arduino sketches for ESP32
- ESP32 board support, providing `WiFi.h`, `esp_now.h`, and `Wire.h`
- I2Cdevlib MPU6050 support, providing:
  - `I2Cdev.h`
  - `MPU6050_6Axis_MotionApps612.h`
- ESP32Servo, providing `ESP32Servo.h`

The repository includes [`Library_ESP32_Servo.rar`](ESP32Reciever/data/Library_ESP32_Servo.rar). The receiver sketch still requires the ESP32Servo library to be extracted or otherwise installed where the Arduino toolchain can find it.

## Getting Started

1. Install ESP32 board support in your Arduino environment.
2. Install the I2Cdevlib MPU6050 library and ESP32Servo library.
3. Wire the sender and receiver hardware according to the pin tables above.
4. Open [`ESP32Reciever.ino`](ESP32Reciever/ESP32Reciever.ino), select the receiver ESP32 board and port, and upload the sketch.
5. Determine the receiver ESP32 station MAC address.
6. Open [`ESP32Sender.ino`](ESP32Sender/ESP32Sender.ino) and replace `broadcastAddress` with that MAC address:

   ```cpp
   uint8_t broadcastAddress[] = {0xD4, 0x8A, 0xFC, 0xC8, 0x00, 0x30};
   ```

7. Select the sender ESP32 board and port, then upload the sender sketch.
8. Open each board's Serial Monitor at `115200` baud to check MPU6050 initialization, ESP-NOW delivery, and received sensor values.

## Controls

| Input | Result |
|---|---|
| Wrist pitch above or below the motion threshold | Rotates the base |
| Wrist roll with the mode input high | Moves the shoulder |
| Wrist roll with the mode input low | Moves the elbow |
| Flex sensor movement | Opens or closes the gripper |

Pitch and roll values must pass the receiver's `0.7` movement threshold before a stepper moves. The receiver maps flex readings from `250..700` to gripper angles from `70..0` degrees and constrains values outside that range.

## Calibration

The checked-in values are specific to the hardware used during development. Review these constants before operating a different build:

- MPU6050 accelerometer and gyroscope offsets in `ESP32Sender.ino`
- `ROLL_OFFSET` and the pitch/roll motion thresholds
- Flex-sensor range (`250..700`) and gripper angle range (`0..70`)
- `BASE_MAX_STEP`, `SHOULDER_MAX_STEP`, and `ELBOW_MAX_STEP`
- Motor direction levels and homing-switch polarity

Both sketches define the transmitted `Data` structure. Keep its field order and field types compatible when changing the wireless protocol.

## Project Structure

```text
.
|-- ESP32Sender/
|   `-- ESP32Sender.ino          # Glove sensors and ESP-NOW transmitter
|-- ESP32Reciever/
|   |-- ESP32Reciever.ino        # Arm control and ESP-NOW receiver
|   `-- data/
|       `-- Library_ESP32_Servo.rar
|-- LICENSE
`-- README.md
```

The `ESP32Reciever` directory name is intentionally shown with its existing spelling so paths match the repository.

## Verification

This repository does not include automated tests. Verify a build incrementally:

1. Confirm the sender reports a successful MPU6050 connection and DMP initialization.
2. Confirm sender messages report `Delivery Success`.
3. Confirm the receiver prints changing pitch, roll, flex, and mode values.
4. Test homing and each axis at low motor power before operating the complete arm.

## License

This project is distributed under a custom non-commercial license that requires attribution. See [`LICENSE`](LICENSE) for the complete terms.

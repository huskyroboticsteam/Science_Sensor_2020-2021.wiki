## Overview

This repo contains the code for the 2020-2021 science board based on around the AT90CAN128 microcontroller. The board supports 3 DC motors, 3 servos, 2 limit switches, 2 encoders, 2 analog sensors (moisture and gas sensor) and 1 I2C sensor (UV sensor).

## Motor, encoder and limit switch configuration

The motors are 0 indexed in firmware, compared to the 1 index on the silkscreen. That means the connector marked "motor 1" is controlled by sending CAN commands for motor 0.

As it is currently configured, limit switches will stop the corresponding motor from running in reverse while the switch is closed. The encoder count is also reset to 0. The motors, limit switches and encoders are currently configured as follows. They may be reconfigured but it will require a minor firmware change.
Motor #|CAN motor ID|limit switch #|encoder #|encoder CAN ID|
---|---|---|---|---|
1|0|1|1|0|
2|1|1|2|1|
3|2|None|None|None|

Motor PWM values are 10 bits and positive values run the motor forwards while negative values run the motor in reverse.

The motor controls are safety protected so that if a motor doesn't receive a PWM set command for 2 seconds, the power for that motor is set to 0.

## Sensors

The board is designed to support 3 sensors: a Mikroe-1630 gas sensor, an analog moisture sensor and a Adafruit VEML6070 I2C UV sensor.

The analog sensors are sampled at 10-bits with a range of 0-5.0V. The raw ADC (unconverted) value is returned to the requesting bus device.

The UV sensor connects via I2C returns a 9-bit value which is also sent without conversion over CAN to the requesting bus device.

## Servos

There are three 5V servo outputs which are marked 1-3 on the silk screen. However, the CAN commands for the servos are also 0 indexed.

The servo output range is a 500-1500mS pulse at 50Hz corresponding from 0-179 degrees.

## LEDs

There are three status LEDs; red error, green debug, blue CAN activity.

Whenever the board receives a valid CAN message matching the board's address, the CAN LED will briefly blink.

If the board receives an unknown or malformed CAN message, the red error LED will illuminate. The error LED will also light up in case of an I2C communication error.

The debug LED will light up in case one of the limit switches are closed.

The board is also equipped with 3 RGB LEDs. The RGB LEDs will go through a sequence at board reset and then they should go dark. In the default mode, the RGB LEDs will indicate the motor power of the 3 DC motors. Motor 1 -> LED 1, Motor 2 -> LED 2 and so on. The LED will illuminate green with a brightness proportionate to the motor power.

The RGB LEDs can also be overriden with the LED set CAN command. Setting the RGB values over CAN will disable the LEDs from displaying the motor power and will instead display the given colors.
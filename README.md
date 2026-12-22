
# Automatic Solar Light Tracker Using STM32

## Overview

This project implements an automatic solar light tracking system using an STM32 microcontroller. The system detects the direction of maximum light intensity using Light Dependent Resistors (LDRs) and adjusts the solar panel orientation using a servo motor.

The objective is to improve solar energy collection by automatically aligning the panel towards the direction of maximum available sunlight.

## Objectives

- Detect variations in light intensity using LDR sensors.
- Compare light intensity from different directions.
- Control a servo motor based on the difference in sensor readings.
- Automatically adjust the solar panel orientation towards the brighter direction.
- Explore microcontroller-based sensor interfacing and PWM control.

## Hardware Components

- STM32 NUCLEO-F103RB development board
- 2 Light Dependent Resistors (LDRs)
- Servo motor
- Resistors for LDR voltage-divider circuits
- Connecting wires and power supply

## Working Principle

1. Two LDR sensors detect light intensity from different directions.
2. The LDR voltage-divider circuits produce analog voltage signals.
3. The STM32 reads these signals using its ADC peripheral.
4. The microcontroller compares the two ADC readings.
5. Based on the difference in light intensity, the STM32 adjusts the servo motor position using PWM signals.
6. The process repeats continuously to maintain alignment with the brighter light source.

## Pin Configuration

| Component | STM32 Pin | Function |
|---|---|---|
| LDR 1 | PA0 | ADC Input |
| LDR 2 | PA1 | ADC Input |
| Servo Motor | PA8 | TIM1 PWM Output |

## Technologies Used

- Embedded C
- STM32F103RB
- STM32CubeIDE
- STM32 HAL Library
- ADC
- PWM
- GPIO
- Timer peripherals

## Key Learning Outcomes

- Interfacing analog sensors with STM32 ADC.
- Understanding voltage-divider circuits.
- Generating PWM signals using STM32 timers.
- Controlling servo motors using PWM.
- Implementing sensor-based decision-making using Embedded C.
- Integrating hardware and firmware in an embedded system.

## Applications

- Solar panel orientation systems
- Renewable energy applications
- Automatic light tracking
- Embedded control systems


Electronics and Communication Engineering  
Government Engineering College, Thrissur

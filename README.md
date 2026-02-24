# HUMAN FOLLOWING ROBOT USING ARDUINO UNO

![alt text](https://i.ytimg.com/vi/yAV5aZ0unag/maxresdefault.jpg)

## Introduction

- In this high technology, a robot must be able to detect and follow
humans. A robot that can detect and follow human or obstacle within a
specific range is called 'Human Following Robot'.


- The robot needs a mechanism which can make decision for it to take
actions accordingly so that the task can be performed correctly.


-  The involved mechanism is sensor that can detect obstacles or object
around the robot itself.


- In this project, Ultrasonic sensor is used. Ultrasonic sensor is a device
that able to measure the distance to an obstacles by using sound wave

## Scope

- Human following robots are currently being used in a number of
areas in our world today. As well as being proposed for used in other
sectors too. These sector include service areas,household, travel and
shopping;


- Human following robot include detecting the target
person,preventing permanent loss of the target person


- Determining the distance from detect person and navigating with
respect to the target person

## Objective

- A Human following robot requires several techniques, such as Human
target detection


- Robot control algorithm and obstacle avoidance. Various approaches of
following robots have been proposed such as using ultrasonic sensor

## Working

- When you put your hand near to the ultrasonic sensor the robot will start
forward. And if you turn your hand to the left side Arduino robot moves
one the left side, and if you put your hand in the right The robot will moves
in the right direction


- When you put your hand in front of the left side of ultrasonic sensor then
the sensor detect your hand send this information to arduino.


- The two IR sensor, one is at the left side of ultrasonic sensor and other is
the right side of the ultrasonic sensor

## Features

-  Follows a person or object using three IR sensors
-  Smart decision-making: turns left, right, or moves straight
-  Controlled by L298N Motor Driver
-  Real-time detection using digital IR sensors
-  Easy to build and modify

## Hardware Components

### Arduino Uno

- Arduino uno is microcontroller board based on ATmega328


- It has 14 digital input/output pins, 6 analog input


### IR and Ultrasonic Sensor

#### IR Sensor
- Proximity sensor is used to detect object & obstacles in front of sensor


- Digital low output on detecting objects in front


#### Ultrasonic Sensor

- An ultrasonic sensor measures the distance if a target object by emitting
ultrasonic sound waves

- For ultrasonic senso
Copyfish



### Servo Motor

-  Micro servo motor is a tiny and lightweight sever motor with high output
power

-  Servo can rotate approximately 180 degree

 ### Motor driver shield and DC gear motor

 #### Motor driver shield
 - Motor allows you to use Arduino to control the working speed and
direction of the motor


- The motor driver shield can control four servo once

#### DC gear motor

A gear motor is a component whose mechanism adjust the speed of the
motor

## Software Requirements

- Arduino IDE
- Arduino Board Library
- USB Cable for Arduino
- Serial Monitor (for debugging, optional)

## Advantages 

- A Human following robot requires several techniques such as humans
target detection,robot control algorithm and obstacle avoidance


- It can be used for home for floor cleaning


- In hotel they are being used for the transfer of things from one place to
another following a straight path

## Pin Configuration
| Function              | Arduin Pin  |
|-----------------------|-------------|
| Left IR Sensor        | D3          |
| Right IR Sensor       | D2          |
| Middle IR Sensor      | D4          |
| Left Motor Enable     | D10         |
| Left Motor IN1        | D9          |
| Left Motor IN2        | D8          |
| Right Motor Enable    | D5          |
| Right Motor IN1       | D7          |
| Right Motor IN2       | D6          |

## Function Description

- `goForward()` Sets both motors to move forward at defined speed 
- `turnLeft()` Rotates the robot to the left
- `turnRight()` Rotates the robot to the right
- `stopMotors()`  Halts all motor movement

## How to Run

- Assemble all components as per the wiring table.
- Open Arduino IDE and paste the code.
- Upload the code to your Arduino UNO board.
- Place the robot in front of a human leg or dark object.
- Power the robot and watch it follow the target!

## Future Improvements

- Implements **PID Control** for smoother and more accurate tracking
- Upgrade to **vision-based tracking** using openCV or AI camera

## Troubleshooting / Common Issues

-  **Robot not moving** Check motor power supply and enable pins.  
-  **Sensors not responding** Ensure proper alignment and correct logic levels.
-  **Wrong turns** Swap motor direction pins or verify sensor logic.  
-  **Low speed or stalling** Check battery voltage and motor connections.  

Developed By  **Muhammad Ikram Ullah**



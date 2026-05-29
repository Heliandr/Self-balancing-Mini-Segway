# Mini Segway Self-Balancing Robot

An experimental implementation of a two-wheel self-balancing robot based on inverted pendulum dynamics using Arduino and IMU sensors.

The project focused on real-time balance stabilization using PID feedback control and sensor fusion techniques. Orientation data from the MPU6050 IMU sensor was processed and used to continuously stabilize the robot during operation.

## Features

* PID-based balance control
* MPU6050 IMU integration
* Complementary and Kalman filtering
* Real-time stabilization
* MATLAB/Simulink modeling and simulation
* Embedded control implementation using Arduino

## Hardware Components

* Arduino UNO
* MPU6050 (GY-521) IMU sensor
* DC motors
* L298N motor driver
* Mechanical chassis and wheels

## Control System

The robot was modeled as an inverted pendulum system and stabilized using a PID controller. Sensor measurements from the IMU were filtered and processed to estimate the robot orientation in real time.

## Project Goals

* Explore inverted pendulum stabilization
* Implement real-time embedded feedback control
* Apply sensor fusion techniques
* Gain hands-on experience with robotics and dynamic systems

## Challenges

* PID tuning and stabilization
* Sensor noise and drift
* Mechanical balancing limitations
* Real-time response constraints

## Future Improvements

* State-space controller implementation
* Improved system identification
* Better mechanical design
* Advanced state estimation methods

## Technologies Used

* Arduino
* MATLAB / Simulink
* C/C++
* PID Control
* Kalman Filter
* Embedded Systems

<img width="636" height="732" alt="Screenshot 2026-05-29 160918" src="https://github.com/user-attachments/assets/2d4f101f-dea9-4f18-9a1c-559529e51da3" />


A short demonstration video of the robot operation is included in this repository.

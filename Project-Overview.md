# Overview
This project is an attitude and heading reference system (AHRS) that reads accel, gyro, and baro values from mpu9250 and displays them on an LCD.

MPU 9250 ---I2C----> Bealgebone black ---I2C---> LCD

Motivation: AHRS is essential to various vehicles that help them localize in space, ensuring them can navigate to their correct destination.

# Target Build System
Buildroot build system

# Hardware Platform
Hardware used in this project is the Beaglebone black

# Open Source Projects Used
[ssd1306](https://github.com/vkomenda/ssd1306)

[Madgwick filter](https://github.com/bjohnsonfl/Madgwick_Filter)

# Previously Discussed Content
Buildroot script and driver structure

# New Content
NA

# Shared Material
NA

# Source Code Organization
Buildroot Repository will be hosted at [buildroot repo](https://github.com/cu-ecen-aeld/final-project-tuanti1997qn)

Application code will be hosted in a repository at [simple_AHRS](https://github.com/tuanti1997qn/simple_AHRS)

# Team project members:
tuanti1997qn

# Schedule Page
[Schedule Page.](https://github.com/cu-ecen-aeld/final-project-tuanti1997qn/wiki/Schedule-Page)
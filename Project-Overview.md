# Overview

`This is a Solo Project so you won't find any Group related sections`

For the final project, I'm creating a navigation system using Infrared sensor to help people in zero visibility environment or with visual impairment to understand their surrounding. The project will use a Buzzer to alert the user of upcoming obstacles.

## Project Goals & Motivation
1. Create custom linux image (Buildroot)
2. Interface with the Infrared sensor to detect obstacles (GPIO)
3. Interface with the Buzzer to trigger alert from user space (GPIO)
4. Write a user space application to handle the logic for the navigation system

## Block Diagram
<img width="761" height="371" alt="aesd-final-project-block-diagram" src="https://github.com/KrishnenduMarathe/aeld-final-project-krishnendumarathe/blob/main/data/aesd-final-project-block-diagram.png?raw=true" />


# Target Build System

I'll be using buildroot as our target build system because of the hardware constraints and requirement of optimized kernel image.

# Hardware Platform

Since this is an Coursera course, I've bought Raspberry Pi Zero W. I'll be using this device as the hardware platform for this project.

# Open Source Projects Used

Not using any open source projeccts for this project

# Previously Discussed Content

1. Buildroot Kernel images
2. Linux Device Drivers
3. Scripts to initiate device nodes

# New Content

1. Custom linux embedded linux image using Buildroot for Raspberry PI Zero W
2. Linux Device Driver for KY012 Buzzer sensor (GPIO)
3. Linux Device Driver for KY032 Avoidance sensor (GPIO)

# Shared Material

Not using any material from any other course work or personal project

# Source Code Organization

Buildroot will be hosted at [Stepsafe-Buildroot](https://github.com/KrishnenduMarathe/stepsafe-buildroot)

Linux Drivers for KY012 Buzzer and KY032 Avoidance sensor will be hosted at [Stepsafe-Drivers-and-App](https://github.com/KrishnenduMarathe/stepsafe-drivers-and-app)

User Application code will be hosted at [Stepsafe-Drivers-and-App](https://github.com/KrishnenduMarathe/stepsafe-drivers-and-app)

# Schedule Page

[Schedule Page](https://github.com/users/KrishnenduMarathe/projects/1/views/1)

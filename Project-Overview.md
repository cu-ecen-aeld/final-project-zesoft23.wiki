# Overview

## Morse Code Converter Driver
This project shall create a driver within Linux that takes a string input and [converts it to Morse Code](https://en.wikipedia.org/wiki/Morse_code) at a set 13 WPM, which is the [previous speed that General](http://arrl.org/learning-morse-code) Licensee had to meet. The GPIO pin on the system will be toggled on or off at the correct rhythm to indicate a specific character within the Morse code Lexicon. A functional setup would also include this GPIO pin being passed into a transceiver and sent out on a particular frequency [under "Continuous Wave" operations.](https://en.wikipedia.org/wiki/Continuous_wave) This will be stretch and/or future work, only the GPIO falls under the scope of this project.

## Target Build System

The project shall [use Buildroot as](https://buildroot.org/) its Build System.

## Hardware Platform

The project shall use [the BeagleBone Black Microcontroller](https://www.beagleboard.org/boards/beaglebone-black) which is supported by [the Build Root Project.](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki)

![image](https://github.com/user-attachments/assets/ec404538-95d1-4370-b034-f64a69bf4639)


## Open Source Projects Used

[The Linux GPIO lib](https://www.kernel.org/doc/html/latest/driver-api/gpio/index.html) shall be used to toggle the GPIO pins on and off.

## Previously Discussed Content

aesdchar will be used to "read" the text passed into the driver from userspace.

## New Content

- Toggling GPIO pins i.e. using the Linux GPIO Library

## Shared Material

N/A

## Source Code Organization

Buildroot Repository code will be hosted at https://github.com/cu-ecen-aeld/final-project-zesoft23
Algorithm + GPIO toggling algorithm will be hosted at https://github.com/zesoft23/morse-code-driver
This project is also where the Sprint Schedule is

Application code will be hosted in in a repository at https://github.com/cu-ecen-aeld/final-project-zesoft23

## Schedule Page

https://github.com/users/zesoft23/projects/1
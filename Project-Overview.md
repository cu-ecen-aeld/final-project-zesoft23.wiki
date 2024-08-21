# Overview

## Morse Code Converter Driver
This project shall create an application program that runs on an Embedded Linux OS created in Build Root that takes a string input and [converts it to Morse Code](https://en.wikipedia.org/wiki/Morse_code) at a WPM rate that is also inputted. The User LED will be used to flash the Morse Code function. Further work in this project would include a functional setup with a GPIO pin being set high and low and connected to a transceiver and sent out on a particular frequency [under "Continuous Wave" operations.](https://en.wikipedia.org/wiki/Continuous_wave) This will be stretch and/or future work, only the LED flash falls under the scope of this project


#### This is the original project description and is now future work!

~This project shall create a driver within Linux that takes a string input and [converts it to Morse Code](https://en.wikipedia.org/wiki/Morse_code) at a set 13 WPM, which is the [previous speed that General](http://arrl.org/learning-morse-code) Licensee had to meet. The GPIO pin on the system will be toggled on or off at the correct rhythm to indicate a specific character within the Morse code Lexicon. A functional setup would also include this GPIO pin being passed into a transceiver and sent out on a particular frequency [under "Continuous Wave" operations.](https://en.wikipedia.org/wiki/Continuous_wave) This will be stretch and/or future work, only the GPIO falls under the scope of this project.~

## Target Build System

The project shall [use Buildroot as](https://buildroot.org/) its Build System.

## Hardware Platform

The project shall use [the BeagleBone Black Microcontroller](https://www.beagleboard.org/boards/beaglebone-black) which is supported by [the Build Root Project.](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki)

![image](https://github.com/user-attachments/assets/ec404538-95d1-4370-b034-f64a69bf4639)


## Open Source Projects Used

The project shall use the [BeagleBone Black Single Board Computer](https://docs.beagleboard.org/latest/intro/beagle101/blinkLED.html) which has a method for flashing an LED on or off dynamically.

## Previously Discussed Content

The BuildRoot system from the aesdchar project will be used, but no user/kernel code from it will be used.

## New Content

- Toggling a file at dynamic rate
- Longopts to a C Function

## Shared Material

N/A

## Source Code Organization

Buildroot Repository code will be hosted at https://github.com/cu-ecen-aeld/final-project-zesoft23
Algorithm + GPIO toggling algorithm will be hosted at https://github.com/zesoft23/morse-code-driver
This project is also where the Sprint Schedule is

Application code will be hosted in in a repository at https://github.com/cu-ecen-aeld/final-project-zesoft23

## Schedule Page

https://github.com/users/zesoft23/projects/1

## Final Video

https://github.com/cu-ecen-aeld/final-project-zesoft23/wiki/Jack's-Final-Project-Video
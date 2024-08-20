Overview

This page provide's an overview of Jack's contribution to the AESD Final Project. This is a morse code program that flashes the BeagleBone Black in a corresponding Morse Code to what is passed in.

Video Outline

[Youtube Link](https://www.youtube.com/watch?v=laY0UJMuGS0&feature=youtu.be)

The video demonstrates:

    Tour through the source code
    Connecting to a BeagleBone Black
    Explaining WPM
    Running basic characters and comparing to Morse Code
    Running "I LOVE EMBEDDED PROGRAMMING:

Challenges

My most difficult challenge when implementing this project were:

    Kernel Programming is hard. I did not end up with enough time to properly make a driver so I ended up just using a user space version of the program that is included in the BuildRoot repo
    BuildRoot sometimes feels esoteric in how it works. I would have used Yocto which seems more well supported by the BeagleBone Black
    I should have researched much more on U-BOOT, I really didn't understand how to get the SD card flashed properly. Some guides that [I followed really helped](https://blog.billvanleeuwen.ca/creating-a-minimal-linux-system-for-the-beaglebone-black-with-buildroot) but I'm not sure that I actually understand what's going on. I'm not totally confident that I needed to do this in the first place.

Lessons Learned

The most important topics I learned from this project were:

    How to debug BuildRoot! [The BuildRoot manual is](https://buildroot.org/downloads/manual/manual.html) comprehensive if not a bit confusing
    How wpm (Words Per Minute) in Morse Code actually works
    If you want to write a Kernel module, start early and small. It's too much to integrate at the end
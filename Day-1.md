Welcome to Teensy/Marlin Wiki!

The following is an excerpt of a 30 day blog series I created at [nxp.com](https://community.nxp.com/groups/demos/blog/2014/06/23/build-a-3d-printer-in-2-weeks) on building a ARM based 3D printer engine. Special shout out and thanks to all the followers who followed the blog and provided suggestions to help me move past hurdles. 

This idea was to log the investigation and development of a NXP Demo using a 3D printer controller based on current "common" state of the art. Motor interface board: the open source standard "RepRap Arduino Mega Pololu Shield, or RAMPS for short. NXP Microcontroller: the Arduino code compatible PJRC Teensy 3.1. 

-----------------------------------------------------------------------------------------------------------------------


**FIRST STEPS:**

Over the course of the next few weeks, my mission is to provide my thoughts, steps, and trials (and errors probably) I will have take to have a functional 3D printer engine. Due to time restrictions, we are going to buy a pre-assembled 3D printer kit. Once we have the 3D-printer kit, we'll try out our 3D printer engine and make sure it works. Once the brain works, we can try and build our own 3D-printer from scratch.


![Alt Text](teensyPic1.jpg)

# Now, first things first -- figuring out the 3D printer controller:
We decided to go with a board called Teensy 3.1 for a few reasons (it might or might not have to do with the fact that we have our own K20 chip in it.) The Teensy 3.1 is a Arduino compatible and a small USB development board made by PJRC featuring a 32 bit Cortex-M4 processor with 256kb of flash. They are also inexpensive ($19.80) and super easy to program and use. Here's the link: [Teensy 3.1: New Features](https://www.pjrc.com/teensy/teensy31.html)

As far as the firmware goes, luckily there is open source 3D printer firmware available for us to get started with… more on that later.

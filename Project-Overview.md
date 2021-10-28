# Overview

The goal of this project is to control a robot arm to follow simple shapes in a 2D plane it sees using an attached webcam. Possible extensions could include supporting 3D recognition or recognizing more complex shapes. I previously implemented this project using MATLAB and an Arduino slave, so the arm is already fully assembled and connected to a relay panel. The block diagram below shows the hardware architecture of the system; the separate robot controller is needed because the Nano does not have an ADC, which is necessary to get position feedback from the arm.

![](https://github.com/cu-ecen-aeld/final-project-georgehodgkins/blob/master/docs/hw_arch.png)

# Target Build System

I will use Yocto for the build, following these instructions initially and looking for others if necessary:
[https://hub.mender.io/t/nvidia-tegra-jetson-nano/1360](https://hub.mender.io/t/nvidia-tegra-jetson-nano/1360)

# Hardware Platform

Of the components in the above block diagram, I will provide everything except the Nano. The link above indicates that the Nano is supported by recent versions of Yocto.

# Open Source Projects Used

* OpenCV package for Jetson Nano, and any dependencies
* Arduino SDK

# Previously Discussed Content

I don't plan on using any content from previous assignments, other than the Yocto bringup assignment.

# New Content

* Computer vision
* Robot arm control
* SPI command interface

# Shared Material

I'm not aware of any existing coursework that would help with this. I did previously implement the same design using MATLAB, but the architecture of this design is different enough that code is basically irrelevant: there, the Arduino was basically a glorified I/O chip and the host did all the thinking, as opposed to here where the Arduino is given high-level commands and controls the arm based on feedback from the position sensors, which is never sent to the "host" (the Nano).

# Source Code Organization

Both Yocto configuration and application code will be hosted on this repository, if that's allowed. Otherwise, I can source the latter from a separate repo.

# Schedule

[https://github.com/cu-ecen-aeld/final-project-georgehodgkins/wiki/Project-Schedule](https://github.com/cu-ecen-aeld/final-project-georgehodgkins/wiki/Project-Schedule)




# Overview

The goal of this project is to control a robot arm to follow simple shapes in a 2D plane it sees using a webcam and OpenCV. Possible extensions could include supporting 3D recognition or recognizing more complex shapes. I previously implemented this project using MATLAB and an Arduino slave, so the arm is already fully assembled and connected to a relay panel. The block diagram below shows the hardware architecture of the system; the separate robot controller is needed because the Nano does not have an ADC, which is necessary to get position feedback from the arm.

![](https://github.com/cu-ecen-aeld/final-project-georgehodgkins/blob/master/docs/hw_arch.png)

# Target Build System

I will use Yocto for the build, following these instructions initially and looking for others if necessary:
[https://hub.mender.io/t/nvidia-tegra-jetson-nano/1360](https://hub.mender.io/t/nvidia-tegra-jetson-nano/1360)
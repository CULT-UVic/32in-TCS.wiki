##PROJECT DOCUMENTATION

**Overview**

Currently, the CCD camera in the 32" dome uses Princeton Instruments' WinView32 for collection of image data. This software has a number of limitations, and it prevents us from efficiently automate the data collection process, so that, a simple, versatile image collection software is needed. Using the API provided by PI, we are intended to create such program/software. First, this is to be implemented as a command line program, but eventually it is intended to be a full scale image acqusition package with a GUI.

Currently, the efforts are focused on getting the basic, command line, package running first.

**Goal**

To create a a simple Linux image acqusition application for the PI 2048F CCD camera.

**Objectives**

* full frame CCD readout
* capability to save data as .fits image with proper header
* options for setting ADC and exposure parameters (exposure time, binning, gain, readout freq.)
* command line interface

**A note on PVCAM, by PI [1]**

The Software Developer's Kit (SDK) is designed for those who wish to develop their own custom software for all Roper Scientific camera systems. PPK consists of the necessary drivers to enable the software to run on either Windows and LINUX . Also included is a sample program with complete source code, documentation, applications notes, technical support. The heart of the SDK is the PVCAM library; the function calls enable one to access virtually every aspect of the camera operation, as well as acquire images into a buffer. PVCAM provides a virtual interface to all cameras, so that the actual complexities of controlling the camera are masked. Additionally, PVCAM allows the developer to work across multiple platforms with minimal modification to source code.

PPK will be of particular use to software developers who wish to integrate a Roper Scientific cooled CCD camera into a larger system, especially if software has already been written for that system. PPK will also benefit those who wish to control the camera along with several other instruments as part of an experimental setup.

##REFERENCES

**Useful Links**

[1] Platform Independent Programming For PI Cameras, Manual:

[ftp://ftp.piacton.com/public/Manuals/Princeton%20Instruments/PVCAM%202.7%20Software%20User%20Manual.pdf]

PVCAM Dowload (.exe):

http://www.princetoninstruments.com/products/software/

[2] Example C functions:

[ftp://ftp.piacton.com/public/Software/Examples/PVCAM/]
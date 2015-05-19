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

##REFERENCES

**Useful Links**

Platform Independent Programming For PI Cameras, Manual:

[ftp://ftp.piacton.com/public/Manuals/Princeton%20Instruments/PVCAM%202.7%20Software%20User%20Manual.pdf]

Example C functions:

[ftp://ftp.piacton.com/public/Software/Examples/PVCAM/]
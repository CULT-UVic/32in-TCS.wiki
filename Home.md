##PROJECT DOCUMENTATION

**Glossary of Key Terms**

* API - Application Programming Interface
* GUI - Graphical User Interface
* PI  - Princeton Instruments

**Overview**

Currently, the CCD camera in the 32" dome uses PI WinView32 [1] for data acqusition. This software has a number of limitations, and it prevents us from automating the data collection process, therefore, a simple, and versatile image collection software is needed. Using the API provided by PI [2], we are intended to create such program/software.

**Goal**

To create a a simple Linux image acqusition application for the PI 2048F CCD camera.

**Objectives**

* full frame CCD readout
* capability to save data as .fits image with proper header
* options for setting ADC and exposure parameters (exposure time, binning, gain, readout freq.)
* command line interface

**Overveiw of PVCAM**

First source [3]:

The Software Developer's Kit (SDK) is designed for those who wish to develop their own custom software for all Roper Scientific camera systems. PPK consists of the necessary drivers to enable the software to run on either Windows and LINUX . Also included is a sample program with complete source code, documentation, applications notes, technical support. The heart of the SDK is the PVCAM library; the function calls enable one to access virtually every aspect of the camera operation, as well as acquire images into a buffer. PVCAM provides a virtual interface to all cameras, so that the actual complexities of controlling the camera are masked. Additionally, PVCAM allows the developer to work across multiple platforms with minimal modification to source code.

PPK will be of particular use to software developers who wish to integrate a Roper Scientific cooled CCD camera into a larger system, especially if software has already been written for that system. PPK will also benefit those who wish to control the camera along with several other instruments as part of an experimental setup.

Another one [4]:

The exclusive PVCAM application programming interface for high-performance digital cameras is a set of software library routines that implements a camera's operations in a hardware-independent, platform-independent ("virtual") suite of function calls. Once an application has been written to control one PVCAM-enabled camera, every Photometrics PVCAM-enabled camera is then compatible with the application. The transparent PVCAM interface supports a wide variety of popular third-party imaging packages. All Photometrics cameras are PVCAM-enabled.

Interface features include multiple-port access for PVCAM-enabled cameras; circular buffers and event streaming that improve high-frame-rate performance; and a powerful Software Developers' Kit that helps expert users efficiently access and utilize PVCAM's full range of capabilities.

Note: On my 64bit Windows Laptop, the package failed to instrall with the message: "Internal Error 2753. PIGigE.exe". Maybe because it is a 32 bit application? PI seems to have a 64 bit one as welll, PICAM [3], but that fails to install (lack of C++ library) too.

##REFERENCES

**Useful Links**

[1] WinView32

ftp://ftp.princetoninstruments.com/public/Manuals/Princeton%20Instruments/WinView%202.6%20Imaging%20Software%20User%20Manual.pdf

[2] Platform Independent Programming For PI Cameras, Manual:

[ftp://ftp.piacton.com/public/Manuals/Princeton%20Instruments/PVCAM%202.7%20Software%20User%20Manual.pdf]

[3] Princetion Software (Package Downloads):

http://www.princetoninstruments.com/products/software/

[4] Example C functions:

[ftp://ftp.piacton.com/public/Software/Examples/PVCAM/]

[5] PVCAM by Photometrics:

ftp://ftp.princetoninstruments.com/public/Manuals/Princeton%20Instruments/WinView%202.6%20Imaging%20Software%20User%20Manual.pdf

[6] PVCAM by Roper Scientific - says that 64bit app is available, but where?:

http://www.roperscientific.de/pvcam.html

[7] 32 and 64 bit legacy downloader for PVCAM

http://www.qimaging.com/support/downloads/legacy-PVCAM.php

[8] PVCAM release notes for [7]

http://www.qimaging.com/support/softwarereleases/031714-pvcam-installer.php

[9] PVCAM overveiw

http://www.photometrics.com/support/downloads/pvcam.php

[9] PVCAM Lixux drivers?

https://github.com/delmic/pvcam-pilk/tree/master/usb
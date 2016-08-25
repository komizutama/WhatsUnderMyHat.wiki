I was using an and an FTDI basic form spark fun and a pro mini board from ali express, but also had difficulty with one from adafruit.

1. Disable rootless:
  http://osxdaily.com/2015/10/05/disable-rootless-system-integrity-protection-mac-os-x/
2. Restart in recovery mode 
3. Hold down ⌘R
3. Go to Utilities menu at top and select terminal 
	csrutil disable; reboot

5. Install D2XX ftdi divers (http://www.ftdichip.com/Support/Documents/InstallGuides/Mac_OS_X_Installation_Guide.pdf) As per: https://learn.sparkfun.com/tutorials/how-to-install-ftdi-drivers/mac

6. This next series got some intermittent functionality. But not total. If you do this, skip this step, see if it works and let me know.
 
  1. In the IDE go to Tools-> Boards -> Boards Manager
  2. I installed 'Arduino SAM Boards (32-bits ARM Cortex-M3) by Arduino version 1.6.8
  3. Unplugged and replugged the USB cable into my arduino.
  4. In the IDE go to Tools -> Port. The /dev/cu.usbmodem1421 was listed as a port option. Selected that.
  5. Uploaded my sketch.

7. Install CH340G drivers (http://kig.re/downloads/CH34x_Install.zip)
As per http://kig.re/2014/12/31/how-to-use-arduino-nano-mini-pro-with-CH340G-on-mac-osx-yosemite.htm

[Full access working]

8. At this point it should be possible to re-enable rootless.. But I’m not gonna. A developer who I trust implicitly in these things and will remain nameless said they disable it immediately and I should not worry about it. 

I think at least steps 1-5 and 7 were essential, not convinced that 6 helped in this instance since I’m not using a Due, but I thought it was possible it installed some chip dependencies and I’ll leave it here for posterity.. 

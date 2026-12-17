# DDC/CI Tools for OS X

I wrote this in 2009 to control an external monitor from my Mac. Using DDC/CI, you can adjust settings like brightness and contrast from software, just as you would with the buttons on the monitor.

I put the code on GitHub in 2012 and described it as “a very rough initial go”. The original code is here for anyone curious about how it worked.

## Looking to control a monitor on macOS today?

I no longer maintain these tools. If you’re here to adjust your display, I’d start with [MonitorControl](https://github.com/MonitorControl/MonitorControl). It lets you use your Mac’s brightness and volume keys with [supported external displays](https://github.com/MonitorControl/MonitorControl#supported-displays).

If you prefer the command line, take a look at [ddcctl](https://github.com/kfix/ddcctl). Its author [traces the origins of DDC.c](https://github.com/kfix/ddcctl#credits) back to this project and credits the developers who reworked it on the TonyMacx86 forums.

In 2017, [MonitorControl started using ddcctl directly](https://github.com/MonitorControl/MonitorControl/commit/d4efada906958450ec7862da08873a5e42686dc0). I was delighted to find my name and the 2009 date still at the top of [the version of DDC.c that MonitorControl compiled back then](https://github.com/kfix/ddcctl/blob/dda64ce43cdf0c16b2bedcf744033911a2bb88c5/DDC.c#L1-L7).

## Exploring the original code

- [**ddc**](ddc/) — The C library. Start with [ddc_read and ddc_write](ddc/ddc.c) to see how the Mac sends commands over I²C using IOKit.
- [**ddcctrl**](ddcctrl/) — A command-line tool for listing displays and reading or changing monitor settings.
- [**ddcgui**](ddcgui/) — A small example app for adjusting brightness.

[GNU General Public License v3.0](LICENSE.txt)

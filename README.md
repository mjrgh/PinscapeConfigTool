# Pinscape Config Tool

This program lets you set up a KL25Z with the Pinscape Controller firmware and
select configuration options through a Windows GUI.  There are also some bonus
tools for accessing the device through the command line (via a CMD
box or Windows batch file), which can be helpful for setting up scripted actions
involving the Pinscape device.

For more information and binary downloads, visit the
[Pinscape Release Builds](http://mjrnet.org/pinscape/sw_versions.php) site.


## KL25Z Firmware

This repository only contains the configuration programs for Windows.  The
Pinscape Controller KL25Z firmware itself is in a separate repository:
[https://github.com/mjrgh/Pinscape_Controller/](https://github.com/mjrgh/Pinscape_Controller/)


## Linux and MacOS Versions

The version of the Config Tool in this repository runs on Windows.  There's an
independent cross-platform version that runs on Linux, MacOS, and Windows, available
here: [Pinscape KL25Z Config](https://github.com/francisdb/pinscape-kl25z-config).
The cross-platform version has a GUI and command-line UI, and it uses the
same `.psconfig` files, so you can move your settings between the two versions.

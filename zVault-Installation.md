<!--------------------------------------------x- MARKDOWN -x------
: zVault-wiki-install

BY
John Kaul

DESCRIPTION
Brief instructions on how to prepare, download and install zVault
------------------------------------------------------------------>
# Install
Below are brief instructions on how to download and install zVault.

Before installing zVault it is important to follow some initial steps
which are listed in the [Pre-install](#pre-install) section.


## Pre-Install

1. Backup important information.

**Always** backup important files on the device that zVault will be
installed on and any install media, like a USB memory stick. Do not
store backup data on any media used during this process (like the
permanent drive that will contain zVault).

2. Network information.

It is a good idea to know, before installation, a few network details.
* IP address for the default gateway.
* Domain name of the network.
* IP address of any network DNS servers.


## Image Download
Official .ISO can be download from here:
[download link](https://github.com/zvaultio/Community/releases/tag/zVault-13.3-MASTER-202505042329-ca844f8808)


## Install Media Preparation

After downloading the install .ISO image, it needs to be written to a
USB memory stick. This memory stick is typically inserted into the
machine and when the machine is rebooted zVault can then be installed
on the machine's permanent drive.


### using ```dd``` {#dd}

The ```dd``` command line utility is available on Linux, and MacOSX
systems. To burn the zVault image, insert the USB stick and determine
its device name.

On a Mac, in a terminal window:
1. Run ```diskutil``` list to get the current list of devices.

2. Insert your flash media.

3. Run ```diskutil``` list again and determine the device node
assigned to your flash media (e.g. `/dev/disk2`).

4. Burn the image to the USB stick.

```sh
    % sudo dd if=zVault-13.3-MASTER-202505042329-ca844f8808.iso of=/dev/disk2 bs=1M conv=sync
```

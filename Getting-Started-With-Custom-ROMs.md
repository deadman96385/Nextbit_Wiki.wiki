## So you want to know how to install a custom ROM on your Robin? Well you've come to the right place.

## Installing ADB and Fastboot, and the Robin drivers
**Windows**: For Windows I can't recommend 15 seconds ADB installer by Snoop05 over on XDA enough. Just download the tool from [here](http://forum.xda-developers.com/showthread.php?t=2588979) and go through the installation process up saying yes up until it asks if you want to install device drivers, just say no to that. You can get the Robin drivers either from [here](https://drive.google.com/file/d/0B7_Lpp5Iqj6wT2cwRkVBS2pOT1k/view) or by plugging your Robin into your PC and installing it from the phone.

**Mac**:

**Ubuntu**: It's pretty easy and straight-forward to get ADB and fastboot on Ubuntu. You don't even need the device specific drivers! Just issue the following commands into the terminal and you're good to go.

     sudo apt install android-tools-adb android-tools-fastboot

That should be it! You should now have functioning ADB and fastboot on Ubuntu.

## Unlocking the bootloader
**Warning: Unlocking the bootloader will result in all of your data being wiped. Please back everything up before proceeding**.

If you're all ready to go and have everything backed up just simply reboot your phone holding volume down+power and once you're in the bootloader type this into your console/terminal and follow the on screen instructions.

      fastboot oem unlock

## Flashing a custom recovery
**Warning: TWRP hasn't been updated for the new update (00WW_1_290) and it can't decrypt while on it. You will have to wipe all data and unencrypt your device in the following steps, make sure to keep a backup.**

First off we're gonna wanna download TWRP from [here](https://dl.twrp.me/ether/). Make sure to download the newest version. After TWRP is downloaded make sure you're in the bootloader but holding volume down and power while booting up and type this

     fastboot flash recovery twrp-3.0.2-0-ether.img

Now that you have TWRP installed on your Robin use the volume keys to scroll to "Recovery" and hit the power button to select it. Next we need to wipe your data partition so it isn't encrypted anymore. Select "Wipe" then select "Format Data" and type "yes" to confirm. This will unencrypt your device and allow TWRP to continue to function after the 6.0.1 update. Before you boot you're gonna wanna install the correct zip from [here](http://forum.xda-developers.com/nextbit-robin/development/mod-disable-forced-encryption-robin-t3344775) if you're still on the stock ROM. Just so it doesn't force encrypt your device again when you boot it back up. 
## ROM flashing procedure
First off find the ROM you wanna install. If you don't know what ROMs are currently available for the Robin and wanna look through a list of them check out [this page](https://github.com/deadman96385/Nextbit_Wiki/wiki/Custom-ROM-Archive). Next Look for a gapps package you wanna use. I recommend the [Open GApps Project](http://opengapps.org/) and [BaNkS GApps](https://www.androidfilehost.com/?fid=24533100289590503). Make sure they're for ARM64. I'd also recommend grabbing the latest SuperSU. Now that you have all your files downloaded make sure to transfer them to your device and reboot to your recovery. If you're still on the stock ROM you're going to have to go to "Wipe" and "Advanced Wipe" and tick Dalvik/ART Cache, System, Data, and Cache. Do not tick "Internal Storage". Next hit the home button and go to "Install" and find your ROM zip. Select it then select "Add more Zips" and add your GApps and anything else you want to install. Swipe to install and then reboot and you should be running a custom ROM!
## Flashing a custom kernel
Flashing a custom kernel is just as easy as flashing a custom ROM. Simply find a zip or .img for the kernel you want to install and install it in TWRP. If its a .img just simply select "install image" in the install menu of TWRP and make sure to tick that it's a boot image.

# Fedora Linux 45 for the Xiaomi Pad 6 (pipa)

[![](https://img.shields.io/badge/Pipa%20Linux%20Wiki-8A2BE2)](https://rr1111.github.io/pipa-linux-wiki)
[![](https://img.shields.io/badge/Releases-0000FF)](https://github.com/rr1111/pipa-fedora-builder-43/releases)


### This is a fork of [pipa-fedora-builder](https://github.com/timoxa0/pipa-fedora-builder)

### Flavors:
- Minimal KDE Plasma (recommended) or KDE Plasma Mobile Desktops

- Minimal Gnome Desktop

- TTY with essentials
  - No WM or DE preinstalled
  - run ```./niri-install``` to install & set up Niri or Hyprland with DankMaterialShell and get started quickly (Keyboard & Internet connection required) 
	
- Common Packages:
	- ```fish``` for a better command line experience, default for ```user```
	- ```tuned``` & ```tuned-ppd``` for better performance and power profiles in Gnome and KDE
	- ```widevine-installer``` from Asahi Linux

#### [Installation guide](./INSTALL.md)
#### [Image building guide](./BUILD.md)

### Kernel Status:
| Sleep | Speakers | Mic | WLAN | Bluetooth | (Fast) Charging | Battery Status | Hall | Display | Brightness | Touch | GPU | USB (Host/Client) | DP alt mode | UFS | Back Camera | Front Camera | Sensors | Xiaomi Keyboard | Pen | Hall Sensor
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| ✅️ | ✅️ | ✅️ | ✅️ | ✅️ | ✅️ (~10w) | ✅️ | ✅️ | ✅️ | ✅️ | ✅️ | ✅️ | ✅️ | ✅️ | ✅️ | ✅️ (no autofocus) | ✅️ | ✅️ | ✅️ | ✅️ | ✅ |

### User Notes:
- Kernel updates are handled by dnf. The updated boot image will be flashed to the active slot
  
### Default Credentials:

- **Admin (sudo) User**
  - Username: `user`
  - Password: `147147`

- **Root**
  - Username: `root`
  - Password: `fedora`

Change these default credentials after installation.

### Issues (all flavors):
- Back camera has no autofocus (fixed focus)
- Camera images are processed in software (libcamera software ISP), so pictures are grainy in low light
- The front camera can still show flicker bands under room lights at the smaller resolutions (640x480, 1280x720, 1632x1224); the default full-resolution mode is not affected

### Tips and Tricks:
- Run ```widevine-installer``` to install the Widevinde CDM for Firefox and Chromium based browsers, works for system packages only. **(The widevine CDM module is not altered in any way, nor is it preinstalled or distributed by me)**
- Camera flicker avoidance works out of the box for 50 Hz mains (e.g. Europe, India). **Only if** your mains frequency is 60 Hz (e.g. USA), copy ```/usr/share/libcamera/ipa/simple/hi846.yaml``` and ```ov13b10.yaml``` to ```/etc/libcamera/ipa/simple/``` and change ```flickerPeriod: 10000``` to ```flickerPeriod: 8333``` in the copies
- Visit [Pipa Linux Wiki](https://rr1111.github.io/pipa-linux-wiki) for more & general Info
- KDE Flavors: 
	- Apply the screen rotation to plasmalogin in Settings -> Login Screen -> Apply Plasma Settings...
- Gnome Flavor:
	- Configure the preinstalled Gnome Rotation Extension as manual Rotation toggle
	- Install the [GJS OSK extension](https://github.com/Vishram1123/gjs-osk) to make the Gnome OSK usable (if your enter key gets stuck, remove it)
	- Install the [TouchUP extension](https://github.com/mityax/gnome-extension-touchup) to make the Gnome Shell more usable on a Touchscreen

## Related projects:
- [postmarketOS](https://wiki.postmarketos.org/wiki/Xiaomi_Pad_6_(xiaomi-pipa)) - pmOS for pipa
- [void-pipa](https://github.com/pipa-mainline/void-pipa) - Void Linux for pipa (EOL?)
- [void-linux-pipa](https://github.com/userg0d/void-linux-pipa) - Another Void Linux for pipa
- [pipa-alarm](https://t.me/pipa_mainline/32978) - alarm (Arch Linux ARM) for pipa
- [armtix-xiaomi-pipa](https://github.com/Neo10e/armtix-xiaomi-pipa) - ARMtix (Artix Linux ARM) for pipa

## Credits:
- [Pocketblue](https://github.com/pocketblue) for COPR Repos, packages & their awesome work
- [pipa-fedora-builder](https://github.com/timoxa0/pipa-fedora-builder) original scripts this is forked from, by timoxa0 (thanks!!!)
- [nabu-fedora-builder](https://github.com/nik012003/nabu-fedora-builder) original original scripts
- [Kernel port](https://github.com/pipa-mainline/linux) by adomerle, V1p0ll, Lukapanio, domin746826 and others
- [Void templates](https://github.com/pipa-mainline/void-pipa) by adomerle
- [maakiopus](https://github.com/maakiopus/PKGBUILDs-pipa) for the sensor auto-rotate and suspend/resume fixes
- [Fedora Linux](https://www.fedoraproject.org)

This project is not associated with Fedora Linux or RedHat!

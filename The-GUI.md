## Introduction

This wiki page will give you an introduction to using `xstamina`, the STAMINA GUI. The STAMINA GUI is compatible with both STAMINA/STORM and STAMINA/PRISM, although both must be installed. The name `xstamina` comes from the fact that on most *nix systems, the dominant windowing system is Xorg. Please note that XStamina runs on any windowing system as it uses Qt/PyQt5, whether that windowing system be Xorg, Wayland, etc. It has not been tested on Windows.

### Quick Tip

Even if you have already compiled STAMINA (both STAMINA/STORM and STAMINA/PRISM), you may have to add them to your `PATH` variable in order to use XStamina. 

## Pre-requisites

You will need `python3` and `PyQt5`. `PyQt5` is best installed via `pip` using `python3 -m pip pyqt5`. If you would like `xstamina` to be installed, please run the following commands to move XStamina to your local `bin` folder:

```bash
sudo cp xstamina.py /usr/local/bin/xstamina
sudo cp MoreOptions.py /usr/local/bin
```

This can be uninstalled using:

```bash
sudo rm /usr/local/bin/xstamina
sudo rm /usr/local/bin/MoreOptions.py
```


## Usage

![image](https://user-images.githubusercontent.com/57412412/170100881-0d308196-e5eb-45c4-8c84-684b3ec76df2.png)
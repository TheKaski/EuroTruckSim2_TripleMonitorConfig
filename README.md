# EuroTruckSim2_TripleMonitorConfig
This repository contains my multimon_config.sii file for configuring Euro Truck Simulator 2 to work with a mixed monitor setup.
The config supports 2K main monitor in the middle, combined with two 1080p monitors on both sides rotated vertically.

## Setup
To use this config you need to find your "Euro Truck Simulator 2" folder. The default directory on Linux is ~/.local/share/'Euro Truck Simulator 2'. In this directory you will find gamerelated files. You can read more about configuring Eurotruck Simulator from: https://eurotrucksimulator2.com/input_config.php

To use this config propperly you will need to alter the following config files: 
1. multimon_config.sii
2. config.cfg

### multimon_config.sii
While located in your 'Euro Truck Simulator 2' directory backup your old multimon_config.sii by renaming it with the following command:
```
mv multimon_config.sii backup_multimon_config.sii
```
Clone thiis repository and copy the file multimon_config.sii to your 'Euro Truck Simulator 2' directory (Note you might need to change the path according to your filepath):
```
git clone https://github.com/TheKaski/EuroTruckSim2_TripleMonitorConfig.git
cp EuroTruckSim2_TripleMonitorConfig/multimon_config.sii ~/.local/share/'Euro Truck Simulator 2/multimon_config.sii'
```
### config.cfg
To properly use the new config you will need to change some settings in the config.sii file
1. Make sure r_multimon_mode is set to "4"
2. Make sure r_mode_height is set to "1920"
3. Make sure r_mode_width is set to "4720"
4. Make sure r_fullscreen is set to "0"

When launching the game you will need to manually set the game windows to span accross your monitors. In AwesomeWM this can be done by moving the window to your main monitor (super+o) and maximizing it (super + m) to set the game and in full screen (super+f).
The Menus won't span accross the whole three monitors but when entering driving mode the game should render on all three monitors. Remember to match your monitors height with for example nvidia-settings.


## Some tweaking tips
To further tweak your experience you can use the following settings in multimon_config.sii to improve your experience.

1. To change the camera angle you can change heading_offset values. To look more to the right increase the positive value and to look more to the left decrease the negative value.
2. To increase or decrease your FOV you can adjust the horizontal_fov_override settings.
3. To chnage the position and size of the UI elements such as map and artificial mirrors you can tweak with the normalized_ui settings
   

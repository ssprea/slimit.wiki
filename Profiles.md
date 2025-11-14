This tool supports profiles to save your settings and makes switching between them a very simple task.

# Creating and managing profiles

## Creating
To create a profile, enter your desired settings in the Tuner section and optionally a fan curve profile, then simply enter the desired profile name in the textbox in the Profiles section and press save. 

<img width="349" height="257" alt="Schermata_20251114_145456" src="https://github.com/user-attachments/assets/16b0f6d7-c480-42bd-932b-15bb800fd104" />

If you don't want a fan curve in your profile, simply uncheck the "Enable" checkbox under the fan curve graph.

## Loading and deleting
 You can then find all your profiles in the dropdown above, to load one just press the "Load to tuner" button and the settings will be loaded to the tuner automatically. If you wish to delete a profile just use the "Delete profile" button.

## Editing profiles
To edit a profile, load it to the tuner to make your modifications and then just save it with the same name to overwrite the old one.

## Backup and sharing

Profiles are saved in `~/.snvctl-gui/profiles.json` so if you wish to save or backup your profiles this file is all you need.
If your profiles include fan curves and you wish to backup those as well, they are saved in `~/.snvctl-gui/fan_curves.json`

# Startup and Default profiles

In the profiles section you can see a "Startup" and a "Default" profile. These are two options to apply profiles automatically:

## Startup profile

The startup profile will be applied at every boot using a systemd service. This is very useful and is the recommended way to apply profiles automatically since you don't even need to open the tool for it to work.

To enable it, select your profile in the dropdown, check the checkbox next to "Startup" and press the save button. To check that everything is working correctly you can run `systemctl status snvctl`, normally it should apply the settings and quit but if you included a fan curve this service will remain running until you shut your PC down.

# Default profile

This is the old way to apply profiles automatically and kinda works like Afterburner on windows. The selected Default profile will be applied when the tool is opened, if you set the tool to open at boot then your profile will be applied automatically. This option could be useful if you don't have systemd. Note that this option will still ask you the sudo password unlike the startup profile
# Customization

In ssprea nVidia control you can completely change the main window's appearance by writing your own AXAML file that will be loaded as the main window's main grid. You can add multiple GUIs and you can select them through the app's settings.

## Getting started

Custom GUIs are loaded from `~/.snvctl-gui/Guis` , every subfolder here is treated as a custom GUI with the folder name used as the GUI name.

Every custom GUI must include at least a `MainWindowMainGrid.axaml` file which contains the main window's main grid that will be loaded. 
To specify a custom resolution you can add a `MainWindowResolution.txt`, otherwise the default will be used.

The program also loads custom GUIs from embedded assets, an example is the 'Classic' GUI (the one used in v1.0.4 and earlier)

The currently selected custom GUI can be chosen from the file `~/.snvctl-gui/SelectedGui.txt`, if 'Default' is selected the program will skip loading anything and it will use the default GUI written in `MainWindow.axaml`.

An example custom GUI's file structure should look like this:

```
Guis/
├─ Example/
│  ├─ MainWindowMainGrid.axaml
│  ├─ MainWindowResolution.txt
```
## Writing the AXAML file

The MainWindowMainGrid file is written in AXAML (Avalonia XAML), which is the format used by Avalonia UI, the UI framework used by this tool.

To get started you can copy this example, which is the default main grid taken out from the `MainWindow.axaml` file:  [MainWindowMainGrid example](https://gist.github.com/ssprea/5f2c4d87aeef700b441f7809e29eabc5)

You can edit this file however you like, as long as the only element is the MainGrid.

You can find AXAML documentation here: [Avalonia Docs](https://docs.avaloniaui.net/docs/basics/user-interface/introduction-to-xaml)

NOTE: If the AXAML is invalid, the program will crash when trying to load it. If you get in a crash loop you can simply change the selected gui in the file `~/.snvctl-gui/SelectedGui.txt`.


## Resolution

To set the resolution for a specific GUI you can add a `MainWindowResolution.txt` file to the custom GUI folder. 
This file has the following format: `width*height`


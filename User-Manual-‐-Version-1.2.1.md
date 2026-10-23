# APPLICATION INSTALLATION

Floppy Image Mounter is a stand alone application that does not require installation. However, it is dependent on ImDisk Toolkit installed and is not bundled in this project.

The system and software requirements are:
- Windows 10/11, 64-bit
- [ImDisk Toolkit](https://sourceforge.net/projects/imdisk-toolkit/) installed. It is a separate project and is **not bundled**. Windows cannot attach raw floppy images natively (`Mount-DiskImage` only handles ISO/VHD/VHDX), so this app drives `imdisk.exe`.
- Administrator rights. The packaged exe requests them at every launch via its manifest. When run from source, the app relaunches itself through UAC.

Download the [latest version here](https://github.com/richardgarland000-hash/VirtualFloppyManager/releases/tag/v1.2.0) and put it in a directory you can access easily, such as your Documents folder or create a folder used for portable applications. Check the README.md file for more information.

# USING FLOPPY IMAGE MOUNTER

**NOTE:** The application is defaulted to require administrator privileges needed for proper operation of the application. There is an option in settings to remove prompting for administrator approval when an operation is denied, but issues may arise if unmarked.

## Disk Image section
You have 3 options for selecting a disk image.
1) Click the Browse button to locate an image file
2) Click the down arrow in the dropdown box to select from the last 10 images mounted
3) Drag an image file from File Explorer onto the dropdown box or the image information box below it

Once an image has been selected, detailed information about the image file will appear in the image information box. This includes any warnings and errors related to the image file you have selected. In some cases where there are issues with mounting the image, you do have the option to proceed with opening an image file but unintended consequences may result. We are not responsible for damage to image files resulting from misuse of this application.

## Mount section
When you have the image you want selected, select the drive letter you want to assign to the image, mark the "Mount at startup" if you desire the image to be automatically mounted when the application is started, and click the Mount button. ImDisk will be initiated and a successful mounting will appear in the Mounted Images in the lower section of the application. 

Any drive letters not available will not be visible in the drive letter dropdown, including those current mounted by this application. You can mount as many images as you have drive letters available for use. Historically, floppy drives used drive letters A and B so, depending on your purpose of using this program, you may need to stick with drive letters A and B.

There is also an option to select a different image file and replace one of the currently mounted images with another image. You can do this by selecting another image file as described in Disk Image section, selecting the drive letter and image in the Mounted Images section and then clicking the "Replace Selected mounted image with this one" button. The currently mounted image will be unmounted and the selected disk image will be mounted as the same drive letter.

## Mounted Images section
This is a list of currently mounted images from this application. Other applications may have mounted images outside of Floppy Image Mounted and are not tracked in this application. It shows drive letters assigned, the path and file name of the image in use, format information and if the flag is set to mount the image at startup.

There are right-click options available in this list to 
1) unmount the image
2) replace the image with the image selected at the top if it is not the same image
3) toggle the mount at startup flag
There is also a button to unmount the image selected in the list.

## Event messages and action buttons
The lower left displays actions performed by the application and errors that may occur with operations.

The Settings button opens the settings dialog to configure this application, as explained in the Settings part of this document.

The Hide button hides the application window, while the system tray program continues to run.

The Quit button will exit the application. **NOTE:** If there are any images currently mounted, you are prompted to either unmount all and exit; unmount images not flagged at startup and exit; exit immediately leaving images mounted; or cancel exiting the application.

## Settings
- **ImDisk executable:** Floppy Image Mounter detects ImDisk when installed in the standard location, or you can specify the location of the executable manually.
- **Allowed Extensions:** A space-separated list of valid file extensions, which limits file types that appear in the browse.
- **Refresh interval (s):** Controls refresh frequency in seconds of system events that the application monitors.
- **Log level:** The level of detail that is logged in the log file, options are DEBUG, INFO, WARNING and ERROR. If you are having issues with the application you can change the level of log detail to help troubleshoot the issue.
- **Prompt for administrator approval when an operation is denied:** An administrator approval is required if the application cannot accomplish an operation at the current permission level. If not prompted the operation will fail. Enabling option is recommended.
- **Mount read-only:** Mark this to open image file with no write permissions to avoid altering image files.
- **Present as removable media:** Mark to mount images as "hot swap" floppy drives. Enabling option is recommended.
- **Open the drive in Explorer after mounting:** When mounting is completed, a File Explorer window will open automatically when this is enabled.
- **Start hidden in the system tray:** Main application window is hidden when application starts and can be shown when the system tray icon is clicked.
- **Close button hides the window instead of quitting:** Toggle this off or on depending on what the red X in the top right corner of the application is clicked.
- **Mounted at startup:** A list of images that are flagged to be mounted when the application starts. Images can only be removed in settings.
- **Clear image history:** Removes the last 10 images stored in history.
- **Restart as administrator:** Close the application and reopen with administrator privileges.
- **Save:** Save the current settings.
- **Cancel:** Cancel any changes made in the settings.

## System Tray Options
Hovering over the Floppy Image Mounter icon displays the currently mounted drives. You can click the icon to open the main window.

Right-click the icon provides the following options:
- **Open Window:** Opens the main window 
- **Settings:** Opens the settings window
- **Unmount image:** Shows the currently mounted images and clicking one unmounts the image
- **Restart as administrator:** If the application is not currently running as administrator, click to restart with administrator privileges
- **Quit:** Exit the application. **NOTE:** If there are any images currently mounted, you are prompted to either unmount all and exit; unmount images not flagged at startup and exit; exit immediately leaving images mounted; or cancel exiting the application.

# ADDITIONAL INFORMATION
When Floppy Image Mounter is started for the first time, there are 2 files created (floppy_mounter.ico and floppy_mounter.log) used by the program. A 3rd file is created when the application stores settings (floppy_mounter.json). Keep these file in place to retain information for future application use.

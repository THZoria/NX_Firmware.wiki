# Information about the firmware 12.1.0

The Switch 12.1.0 system update was released on July 6, 2021 
- Added the following system functionality:
- If there is not enough space remaining on the system memory (internal storage) or microSD card when downloading game software update data, you can now delete old data for that software, enabling you to download the new data.
- When deleting the old data, you won't be able to play the game until the new data has finished downloading.
- General system stability improvements have been made to enhance the user's experience.

# System Titles

- Every sysmodule (besides stubs) were updated.
- All SystemData was updated, except for the Dictionary titles, AvatarImage, Eula, ControllerIcon, ApplicationBlackList, FunctionBlackList.
- All applets were updated, except for LibraryAppletCabinet, LibraryAppletSwkbd, LibraryAppletMiiEdit.
- The only NPDM changes besides the usual version-bump was adding csrng service access to the web-applets: LibAppletWeb, LibAppletShop, LibAppletOff, LibAppletLns, LibAppletAuth.
- There were no sysmodule IPC changes.
__Atmosphere is not working at the moment, it will need an update__

# Bluetooth

- The func for DisableBluetooth was updated. Two funcs which handle FatalReason no longer clear a global state field.
- The remaining changes fixed IPC cmd vulns.

This page will be updated as new information becomes available
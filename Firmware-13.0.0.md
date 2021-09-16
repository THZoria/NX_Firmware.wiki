# Information about the firmware 13.0.0

The Switch 13.0.0 system update was released on September 15, 2021
The main additions are: 
- The addition of Bluetooth Audio
- The addition of new options for the dock, update the dock version ethernet.
- The addition of activation of wifi in old mode, display of 2.4Ghz and 5Ghz
- Update of the calibration of the controllers
- Update of the controllers

# System Titles

- All sysmodules were updated, excluding stubs.
- All SystemData were updated, except for: BrowserDll, both Dictionary SystemData, AvatarImage, Eula, UrlBlackList, ControllerIcon, ApplicationBlackList, FunctionBlackList.
- All applets were updated, except for: miiEdit and all web-applets.
- SystemData PlatformConfigAula and the SystemData for the Aula dock firmware were added.
- The following sysmodules had IPC changes: usb, settings, bluetooth, bcat, hid, audio, wlan, pcv, account, ns, am, nim, btm, erpt, vi, npns, es, fs, ncm.

__NPDM changes (see Services_API for the hosted service changes) :__

- bcat: Access to acc:u1 was replaced with acc:e:u2.
- friends, nim, pctl, eclct, sdb, olsc: Access to acc:u1 was replaced with acc:e:u1.
- ptm, bsdsocket, hid, audio, wlan, nvservices, pcv, pcie, psc, safemode: Access to svcMapDeviceAddressSpace was removed.
- hid: Access to rgltr was added.
- audio: Access to btdrv and btm were added.
- ns: Access to acc:e, ndrm:la, and ndrm:lu were added.
- am: Access to mnpp:sys was added.
- btm: Access to ovln:snd was added.
- jit: Access to svcSynchronizePreemptionState was added.
- olsc: Access to sprof:bg and sprof:sp were added.
- playerSelect: Access to bcat:s was added.
- photoViewer: Access to hwopus was removed.

__RomFs changes :__

- ErrorMessage was updated.
- Help was updated: "/legallines.htdocs/index.html" and the localization html under "/safe.htdocs/html/" was updated.
- NgWord/NgWord2/NgWordT was updated.
- LocalNews: message data was updated, and the following directories were added under "/image": "LnMinIntro_Aula", "LnSdAdvice_Aula", "LnSdIntro_Aula".
- TimeZoneBinary: timezone data was updated. "/zoneinfo/posixrules" was removed.
- FontKorean: the font was updated.
- FirmwareDebugSettings, PlatformConfigIcosa, PlatformConfigHoag, PlatformConfigIcosaMariko: updated.
- ControllerFirmware: updated "FirmwareInfo.csv", "TouchScreenFirmwareInfo.csv", "ukyosakyo_ep2_ota.bin". Added "FTS_33000510.fts256" and "FTS_98000004.ftb".
- Various applet UI/gfx data was updated.
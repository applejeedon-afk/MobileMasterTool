# Mobile Master Tool — Android starter project

This is a real Android Studio starter project for USB host detection and basic device information.

## Included
- Android USB Host device enumeration (OTG)
- Host phone model / Android version display
- FRP and Google Account official recovery guidance screen
- Dark servicing-tool style interface

## Build
1. Install Android Studio on Windows 11.
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the `MobileMasterTool` folder.
4. Allow Gradle sync to finish.
5. Connect your Infinix Note 40 to the PC and enable USB debugging only if you need developer testing.
6. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
7. Android Studio will show the generated APK location.

## USB OTG testing
- Confirm OTG is enabled/supported on the host phone.
- Use a data-capable OTG adapter and USB cable.
- Connect the second phone, then tap **SCAN USB DEVICES**.
- Some phones do not expose manufacturer/model names over USB; VID/PID may be all that is available.
- USB detection is not the same as ADB access. ADB requires the connected phone to support and authorize USB debugging.

## Important limitations
- This is a starter build, not a complete commercial servicing suite.
- It does not perform FRP bypass, exploit-based unlocking, or unauthorized account removal.
- Firmware flashing and model-specific repair operations are not implemented.
- Device compatibility depends on Android version, USB role, cable, drivers, OEM restrictions, and authorization.

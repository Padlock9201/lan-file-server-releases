# LAN File Server — Downloads

Share files and folders between your PC and phone on the same Wi-Fi, from a PC app or an Android app.
No cloud, no account, no cable: open a link (or scan a QR code) on the phone and
upload or download from the browser. PC-to-PC sending works like LocalSend.

## ⬇️ Download
Go to **[Releases](../../releases/latest)** and download:
- **Windows:** `LAN_File_Server_<version>.exe`
- **Android 8 or newer:** `LAN_File_Server_<version>.apk`

## Get started (Windows)
1. Double-click the EXE. Nothing to install.
2. First start: Windows Firewall asks for access. Allow **Private networks**.
3. If SmartScreen warns ("Windows protected your PC"), choose **More info → Run anyway**
   (the EXE isn't code-signed).
4. On your phone: in the app press **Receive → Receive via link**, scan the QR code,
   and enter the PIN.

The browser warns about the certificate the first time, because the app makes its own
for HTTPS: choose **Advanced → Continue**.

## Get started (Android)
The phone runs the server; other devices on the same Wi-Fi use a browser.
1. On the phone, open **[Releases](../../releases/latest)** and tap the `.apk` file to download it.
2. Open it from the download notification (or the Files app → Downloads).
3. If Android asks, allow **Install unknown apps** for your browser or Files app, then go back
   and tap **Install**. If Play Protect says it doesn't recognise the app, tap
   **More details → Install anyway**.
4. Open **LAN File Server** and tap **Start sharing**. Allow **access to all files**
   (so it can share the folder) and **notifications** (so it keeps running with the screen off).
5. On the other device, type the address shown (for example `https://192.168.1.23:8000`)
   or scan the QR code, then enter the PIN.

The shared folder is `Internal storage/Documents/LAN File Server` unless you pick another one.
To update, install the new APK over the old one; settings are kept.

## Features
- Browse, upload and download from any phone or PC browser
- Download whole folders or several files as one .zip
- PC-to-PC sending with automatic discovery (or "Add by IP")
- HTTPS by default, PIN sign-in, sessions that expire
- Runs in the system tray (Windows) or as a notification with the screen off (Android)
- Android: QR code and PIN on the phone screen, choose any folder to share

## Check your download (optional)
Each release has `SHA256SUMS.txt`. In PowerShell:
```
Get-FileHash .\LAN_File_Server_2.3.0.exe
```
The hash should match the one in the file.

## Problems or ideas?
Open an [issue](../../issues).

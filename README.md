# LAN File Server — Downloads

Share files and folders between your PC and phone on the same Wi-Fi.
No cloud, no account, no cable: open a link (or scan a QR code) on the phone and
upload or download from the browser. PC-to-PC sending works like LocalSend.

## ⬇️ Download
Go to **[Releases](../../releases/latest)** and download `LAN_File_Server_<version>.exe`.

## Get started (Windows)
1. Double-click the EXE. Nothing to install.
2. First start: Windows Firewall asks for access. Allow **Private networks**.
3. If SmartScreen warns ("Windows protected your PC"), choose **More info → Run anyway**
   (the EXE isn't code-signed).
4. On your phone: in the app press **Receive → Receive via link**, scan the QR code,
   and enter the PIN.

The browser warns about the certificate the first time, because the app makes its own
for HTTPS: choose **Advanced → Continue**.

## Features
- Browse, upload and download from any phone or PC browser
- Download whole folders or several files as one .zip
- PC-to-PC sending with automatic discovery (or "Add by IP")
- HTTPS by default, PIN sign-in, sessions that expire
- Runs in the system tray

## Check your download (optional)
Each release has `SHA256SUMS.txt`. In PowerShell:
```
Get-FileHash .\LAN_File_Server_2.3.0.exe
```
The hash should match the one in the file.

## Coming later
An Android app that shares a phone folder to other devices over Wi-Fi.

## Problems or ideas?
Open an [issue](../../issues).

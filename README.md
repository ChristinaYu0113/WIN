version https://git-lfs.github.com/spec/v1
oid sha256:b69b858cef88984c63dd15dde8f1869f4cd07633a80af2ce3a6f90a66474a086
size 39
VR User Manual
How to Use the Downloaded VR Application with Your Headset
(Unity-based Experience)
1. Introduction
Thank you for downloading our VR experience. This application was built using Unity and is designed for immersive viewing of spatial environments such as architecture, heritage sites, or urban simulations. This guide will help you set up and run the VR experience on your own device.
2. System Requirements
Minimum Hardware (for PC VR):
- CPU: Intel i5 or equivalent
- RAM: 8GB or more
- GPU: NVIDIA GTX 1060 / AMD RX 580 or better
- Operating System: Windows 10 or later
Software Requirements:
- Unity runtime (included in build)
- SteamVR or Oculus software
- (For standalone devices) ADB tools or SideQuest
Supported VR Devices:
- Meta Quest 2 / 3
- Oculus Rift / Rift S
- HTC Vive / Vive Pro
- Valve Index
- Pico 4 (APK version)
3. File Structure Overview
Your downloaded folder contains the following:
/VR_Experience
├── PC_Build/
│   ├── VRLauncher.exe
│   ├── VR_Data/ (Unity data files)
├── Android_Build/
│   ├── VRApp.apk
├── Readme.pdf
Use the appropriate folder depending on your device type.
4. Setup Instructions
A. For Standalone Headsets (Meta Quest, Pico, etc.)
1. Enable Developer Mode on your headset
2. Connect the headset to your PC via USB-C
3. Allow file access and enable USB debugging when prompted
4. Open SideQuest or use ADB to install the APK:
adb install path_to/VRApp.apk
5. In the headset, locate and launch the app from "Unknown Sources"
B. For PC VR Headsets (HTC Vive, Valve Index, Oculus Rift)
1. Ensure your VR runtime (SteamVR or Oculus) is running
2. Navigate to the PC_Build/ folder
3. Double-click VRLauncher.exe
4. The VR headset will automatically display the environment
5. Use your controllers to explore the scene
C. Quest Install APK
1. Enable Developer Mode
In the Oculus mobile app, go to your device settings and turn on “Developer Mode”.
Connect to the Same Wi-Fi Network
Make sure both your Quest headset and your computer are connected to the same Wi-Fi network.
Use SideQuest to Install the App (Optional)
Open the SideQuest platform on your PC, upload or select your app’s APK file, then click “Install on Headset”.
Install via ADB Command (Advanced)
On your computer, open a terminal or command prompt and run the following command to install the APK:
adb install -r your_app.apk
Run the App on Quest
After installation, find the app in “Unknown Sources” or your library on the Quest and launch it.
5. Controls and Interaction

Action
Control
Look around
Move your head
Move / Navigate
Use joystick or touchpad (if supported)
Interact / Select
Use trigger button
Open menu / exit
Use menu or system button (if available)
Switch to the next Resource
Use the "x" key
Switch to the previous Resource
Use the "y" key



*Note: Controls may vary depending on your headset and Unity input settings.*
Troubleshooting
Issue
Solution
Headset not detected
Restart SteamVR / Oculus software and reconnect
APK won’t install | Ensure USB debugging is enabled and headset is in developer mode
Black screen or crash
Update your GPU drivers and Windows OS
No interaction detected
Check that the correct input mappings are active in Unity settings

7. Contact and Support
For help or feedback, please contact us at:
christinayu@tudelft.nl

We welcome your suggestions for future updates and improvements.

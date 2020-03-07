1. Set up a mobile hotspot on the android device that this program will run on:
Android Phone->Connections->Mobile Hotspot and Tethering
^Turn the Mobile Hotspot toggle on. Then tap "Mobile Hotspot" to select a name and password.
2. Connect the raspberry pi to the mobile hotspot (same process as connecting to WiFi) using the name and password from the previous step.
3. Get the IP address of the raspberry pi using the README instructions from the phone-controller-server project.
4. Set the IP address in the file "RCClient.java" of this repo.
5. Plug android phone into the Windows computer that this repo's code is on. 
6. Ensure the android phone is in "Developer Mode".
7. Press play in the Android Studio IDE. It may take a minute or two to build, but the application should launch on the android device when the build is complete.
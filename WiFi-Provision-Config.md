WiFi Provisioning is done using Espressif Mobile App 

Download and Install the mobile App from the links below   
- [Android Play Store link](https://play.google.com/store/apps/details?id=com.espressif.provsoftap) 
- [iPhone App Store link](https://apps.apple.com/in/app/esp-softap-provisioning/id1474040630)

![image](https://user-images.githubusercontent.com/53081362/211139616-8d2f4ff5-b7e5-4123-918d-fc5d78683b92.png)
![image](https://user-images.githubusercontent.com/53081362/211139621-c7606470-5cd1-4bc6-bd04-0461bf63f478.png)


1. Open the App and when you click `Provision Device`, the App will ask you to scan QR Code.  
2. On your ESP32-TUX device, switch to `Settings` page (3rd icon at the bottom) and Scan that QR code shown.  
3. Then your mobile App will walk you through Wi-Fi configuration, showing list of Access Points and to enter your credentials. Then the device will be connected to the selected Access Point.
4. Once Provisioning is done, device will be restarted, and you should see Wi-Fi icon at the top right in `Blue` color an indication that your ESP32-TUX device is connected to Wi-Fi now 🎉

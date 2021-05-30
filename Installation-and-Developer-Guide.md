Welcome to the Smart Pet Buddy Guide. Here you will find all information on how to install and develop the application.

***

## Technical Information
*  Smart Pet Buddy is a mobile application developed using Flutter. 
*  Information is stored in Google Firebase.
*  The communication between the car and the app is handled through MQTT. 
*  The emulator the car is running on is the SMCE. 
*  Wiredash is used to collect feedback from the user.

***

## Pre-Installation

Before you get started, consider having the following installed on your computer can make the setup process smoother

* Mac:
[Homebrew](https://brew.sh/) 


***

## Installation

To get started, please make sure you have the following software installed on your computer:

- Install the [MQTT broker](https://www.emqx.io/downloads#broker) on your development machine. For more information please visit https://mqtt.org

- Download and install the [Arduino IDE](https://www.arduino.cc/en/Guide)

- Download and install [SMCE](https://github.com/ItJustWorksTM/smce-gd/wiki)

### Installing Flutter
Flutter is currently supported by Windows, macOS, and Linux. Visit the links below to get a full in-depth guide to installing [Flutter](https://flutter.dev/docs/get-started/install) for your operating system.
*  [Windows](https://flutter.dev/docs/get-started/install/windows)
*  [macOS](https://flutter.dev/docs/get-started/install/macos)
*  [Linux](https://flutter.dev/docs/get-started/install/linux)

As of the last commit made to this project, there are no known bugs, however if the user has trouble getting Flutter to run, debugging tools such as Flutter Inspector may help resolve the issue.

* [How to Use Flutter Inspector ](https://flutter.dev/docs/development/tools/devtools/inspector)

### Installing the IDE

Download and install the IDE you prefer:

- [Android Studio](https://developer.android.com/studio) 

-  [VSC](https://code.visualstudio.com/)
***

## Getting started
* Clone our [repository](https://github.com/DIT112-V21/group-03)
* In Android Studio, open the project by selecting [FILE], then [Open..]
* Find the cloned repository folder in your computer, double click and make sure to select “smart_pet_buddy” folder (this way Android Studio will recognize that it’s a flutter project)
* Go to the “pubspec.yaml” file in the side menu or see if the “flutter pub get” command appears somewhere. Make sure to click it and let it run and make sure all dependencies are set up correctly.
* Make sure you have your Mqtt broker running before you run our application or the arduino sketch.
* Open Android Studio simulator and run the application
* After you sign up/log in with your own account, you will be able to enter your own MQTT broker's address. After connecting our smart pet buddy application to the broker, you can controller the smart car in SMCE emulator either with manual mode, race mode and pre-defined moving pattern.
* Open SMCE emulator and click on [+] to select our smartcar.ino sketch and click [COMPILE].
* When you start the sketch, you should be able to steer the car using the controls in the “smart_pet_buddy”. If you’re using race mode, the car will respond to the movements  you make by tilting your mobile device.
***


### Emulators

Apps made using Flutter work on both iOS and Android devices. In order to see the app in realtime, an emulator must be installed.
#### Android (Windows, macOS, Linux)
Android Studio is a good editor for running Flutter and comes with its own virtual devices for emulation.
Link to YouTube video detailing how to run Android Studio with Flutter
#### iOS (macOS)
In order to run Flutter apps on iOS devices, you must use a macOS computer that has Xcode installed.
##### Installing [Xcode](https://www.youtube.com/watch?v=g-Lsk7ypjDI) 
After installing Xcode, open the iOS emulator either by typing "Simulator" in Spotlight Search or by typing the line `open -a Simulator` in the terminal.

### Collecting feedback

We used Wiredash.io  to collect bug reports, feature wishes and make it easy for your users to get in touch with us. To join the application storage request an access by following the [Wiredash link](https://console.wiredash.io/invite/s3t9jhlvlzy02ukibg29tfs51clhpb1oom8qnie2rbob0m3yxmz1y2g268pe5aj0sw6xlpr0uatenyeca94n5e8pzppv75xjqygzmyl2dr3ceji2hybtyba5txl9hzz1)

### Google integration
[Firestore & Firebase](https://firebase.google.com)

First, we create a database for particle integration. In this project, we use a firebase database because of its features.
* Go to https://console.firebase.google.com/
* Sign in with your google account
* Click "Create Project" 
* Fill required information
* Next, we create a collection in the Firestore  database.
* Press "START COLLECTION" and give it the name you want and press "SAVE"

## Resources

### SmartCar Platform
* Getting started with the [SmartCar Platform](https://www.hackster.io/platisd/getting-started-with-the-smartcar-platform-1648ad)
* Getting started with [Arduino CLI](https://arduino.github.io/arduino-cli/latest/getting-started/)
* [SmartCar Shield Library](https://www.arduinolibraries.info/libraries/smartcar-shield)
* How to use the [SmartCar Library](https://platisd.github.io/smartcar_shield/)

### Flutter

https://dart.dev/
https://flutter.dev/docs 

### C++
https://www.geeksforgeeks.org/c-plus-plus/  
https://www.cplusplus.com/ 


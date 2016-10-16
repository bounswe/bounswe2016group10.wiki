# Development Environment Settings
Installation of Android Studio, Installation of Java Environment, Integrating Git to Android Studio, Pulling/Pushing to Git Repository using Android Studio

* Android Studio IDE as Android Application Development Environment
    * Download Android Studio (Version 2.2.1.0 anounced as most stable version)
        * Download and install [Android Studio](https://developer.android.com/studio/index.html)
    * After installed Android Studio launch SDK Manager 
    * ![Launch SDK Manager](http://i.hizliresim.com/znoqzO.png)
    * Click Launch Standalone SDK Manager for ease of use
    * Followings are what you have to install as Folder/Component. Do not hesitate if versions donot match, they will appear after installation.
        * Tools: Android SDK Tools(25.2.2), Android SDK Build Tools(24.0.3)
        * Tools(Preview Channel): Android SDK Platform Tools(24.0.4)
        * Android 7.0(API 24): SDK Platform, ARM or Intel System Images depending on your processor, leave Google APIs for now
        * Not sure whether necessary or not but install all SDK Platforms and System Images until Android 5.0.1 (API 21)
        * Now jump to the end for Extras folder
            * Install Android Support Repository(or Update). We will be using version 38 for now
            * If you have an Intel Processor, install Intel x86 Emulator Accelerator(HAXM installer) otherwise leave it, just useless. This was for a very fast android emulator however it needs some furhet configurations, contact me for further help of using this amazing emulator technology.
            * That's all now you can launch your Android Studio.
* Java needed to develop android applications
    * Download and install Java SE Development Kit if missing [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) ![JDK 8u102](http://i.hizliresim.com/5Y6zzz.png)
    * Download and install Java SE Runtime Environment if missing [JRE 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) ![JRE 8u102](http://i.hizliresim.com/oE4l5X.png)

For those who donot have an Intel processor, like me, you can use Geny Motion for emulating android studio projects. After signing up and in you can download Geny Motion emulator from [here](https://www.genymotion.com/)

* Integrarting GitHub into Android Studio
    * Before all you should have been installed Git on your machine
    * Launch Android Studio
    * File/Settings/Version Control/GitHub 
    * ![GitHub Integration](http://i.hizliresim.com/7A3pnY.png)
    * Then click VCS/Eneable Version Control Integration in Android Studio main menu and select Git
    * ![Enable VCS](http://i.hizliresim.com/rEzaG3.png)
    * Then click OK, your Android Studio interface should be changed like following
    * ![New Git Features on Interface](http://i.hizliresim.com/mEAaBZ.png)
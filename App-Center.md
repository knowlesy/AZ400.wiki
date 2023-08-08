Visual Studio App Center is a collection of several common mobile development and cloud integration services, such as continuous integration, continuous delivery, and automated UI testing. These App Center services can run against iOS, Android, Universal Windows Platform (UWP), and tvOS apps. These apps can be built using several different native and web-based frameworks.


You can connect App Center Build services to your iOS, Android, UWP, and tvOS apps. Those apps could have been built with any number of frameworks or languages, including Swift, Kotlin, Xamarin, Java, Unity, or React Native. 

When App Center builds your app, it is built using a clean environment every time. Your app's build gets a clean virtual machine (VM) that is used to build the source code into a release. After the app is built and the release is saved, the VM used to build your app is discarded.

Once your app is built, you can also test that it launches on real devices. In the build configuration, 

Device tier is a measure of device popularity, which is sometimes adjusted by the age of a device. Device configurations are grouped into tiers. The most popular devices are tier 1, such as flagship phones from major manufacturers. App Center maintains more and more of these tier 1 devices, meaning shorter wait times when running tests. Tier 1 devices will eventually become tier 2 devices as they age. Lastly, tier 3 devices are edge devices that are not common or popular in the market. Tier 3 devices are available in smaller volumes and may have longer wait times.

Your test runs execute on actual devices in a Microsoft data center in a hosted situation. 


If you have pre-release testers, you can distribute the latest alpha or beta release to them in order to gather their feedback.

You might have a distribution group for several types of users or stages of development:

A private group of internal alpha and beta testers
A private group of internal QA users
A private group of external beta testers
A public group of external prerelease users

App Center can manage the device provisioning that is required for iOS development installs. 

The new releases you upload can also be distributed to app stores or company distribution portals. For iOS and Android apps, you can distribute your app to the Apple App Store, the Google Play Store, and via company distribution through Microsoft Intune.

App Center Diagnostics software developer kit (SDK) allows you to collect diagnostic information that is needed to find the source of app issues.


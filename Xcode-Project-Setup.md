###iOS 10###
Please see [below](Xcode-Project-Setup#configuring-privacy-controls) for iOS-10-related changes to our integration instructions.

###Instructions###
Integrating the AdColony SDK into your Xcode project requires a few tasks be completed:  

1. Add the framework to your Xcode project.
2. Link the required dependencies.
3. Add the necessary linker flags.
4. Configure supported orientations.
5. Configure App Transport Security (ATS) settings.
6. Configure the URL schemes the AdColony SDK uses.
7. Configure privacy controls.

===
###Adding the Framework to Your Xcode Project###
Copy `AdColony.framework` into your Xcode project and add it to all targets that will link AdColony.  

Open **Target > Build Settings > Architectures** and confirm that your Xcode project uses Base SDK version 9.0 or greater and that it does not use the `armv6` architecture. 

[[assets/architectures.png]] 

===
###Linking the required dependencies###
Add the following libraries and frameworks to **Target > Build Phases > Link Binary With Libraries**:
* `libz.1.2.5.tbd`
* `AdColony.framework`
* `AdSupport.framework`
* `AudioToolbox.framework`
* `AVFoundation.framework`
* `CoreTelephony.framework`
* `EventKit.framework`
* `JavaScriptCore.framework` (Set to Optional)
* `MessageUI.framework`
* `Social.framework`
* `StoreKit.framework`
* `SystemConfiguration.framework`
* `WebKit.framework` (Set to Optional)


[[assets/frameworks.png]]

===
###Adding the Necessary Linker Flags###
The AdColony SDK uses class loading, so you'll need to add the following linker flag to **Target > Build Settings > Linking > Other Linker Flags**:
* `-ObjC`
* `-fobjc-arc`

[[assets/linker-flags.png]]

===
###Configuring Supported Orientations###
The AdColony SDK requires your app support all orientations globally. This requirement is in place because AdColony ads may be shown in any orientation, and our view controller needs your app to support that behavior. Please note that this requirement does not dictate that your app's interface support all orientations; you just have to override the global settings in your view controllers' `supportedInterfaceOrientations` method.

The easiest way to satisfy this requirement is by selecting all possible orientations under the **General** tab of your Xcode target:

[[assets/supported-orientations-plist.png|alt=Select orientations in plist]]

Note you can also override the `application:supportedInterfaceOrientationsForWindow:` method of your **AppDelegate** class:

```objc
#import <AdColony/AdColony.h>

@implementation AppDelegate
/* Class body ... */

-(UIInterfaceOrientationMask)application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
    return UIInterfaceOrientationMaskAll;
}
```

===
###Configuring App Transport Security (ATS) Settings###
With the release of iOS 9 Apple introduced ATS, which requires apps to make secure network connections via SSL and enforces HTTPS connections through its requirements on the SSL version, encryption cipher, and key length. We are currently working with all of our partners in an effort to become ATS-compatible. At this time, however, we require that publishers disable ATS for AdColony. Please note that failure to follow our instructions for disabling App Transport Security (ATS) will result in ad-serving being disabled for your application.

**Option 1**  
The easiest way to turn off ATS for AdColony is to disable it for the entire application by adding the following entry to the app's plist:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

**Option 2**  
Disabling ATS for AdColony does not require that it be turned off for the entire application, however. In an effort to be aligned with Apple's recommendations around ATS, publishers may want to ensure their apps are as ATS-compliant as they can be. If you are one of those publishers, then Option 2 is what you want. To disable ATS for AdColony but keep it enabled for other domains, simply add the XML from Option 1 to your app's plist (which disables ATS for the entire application), and then add an exception for each domain known to be ATS-compliant. Please refer to the example below.

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
    <key>NSExceptionDomains</key>
    <dict>
        <key>example.com</key>
        <dict>
            <key>NSIncludesSubdomains</key>
            <true/>
        </dict>
    </dict>
</dict>
```

===
###Configuring URL Schemes###
With the release of iOS 9, Apple also restricted usage of the `canOpenURL:` API, which AdColony uses to make decisions about whether or not we can land users in certain apps from our Dynamic End Cards (DECs). For example, one of our ad units could be for a new movie, and the associated DEC may present functionality to the user that allows them to send a tweet about it using the Twitter app. This kind of functionality is still possible in iOS 9, but publishers must enable it for the applications AdColony links to by authorizing each app’s URL scheme in their plist. Note that if the schemes are not added, users will be taken to the app’s website instead, which may result in an undesirable user experience - having to login to the site, for example. In order to enable deep-linking for the apps the AdColony SDK uses, please add the following entry to your app's plist:

```xml
<key>LSApplicationQueriesSchemes</key>
    <array>
        <string>fb</string>
        <string>instagram</string>
        <string>tumblr</string>
        <string>twitter</string>
    </array>
</key>
```

===
###Configuring Privacy Controls###
In iOS 10, Apple has extended the scope of its privacy controls by restricting access to features like the camera, photo library, etc. In order to prevent your app from crashing when the AdColony SDK uses these services, you will need to add the following entry to your apps plist:

```xml
<key>NSCalendarsUsageDescription</key>
<string>Adding events</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Taking selfies</string>
<key>NSCameraUsageDescription</key>
<string>Taking selfies</string>
<key>NSMotionUsageDescription </key>
<string>Interactive ad controls</string>
```

Please note that adding these keys is not necessary if your app is compiled with Xcode 7 (iOS 9 SDK).
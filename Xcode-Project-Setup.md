###Instructions###
Integrating the AdColony SDK into your Xcode project requires a few tasks be completed:  

1. Add the framework to your Xcode project.
2. Link the required dependencies.
3. Add the necessary linker flags.
4. Configure supported orientations.
5. Configure App Transport Security (ATS) settings.
6. Configure the URL schemes the AdColony SDK uses.

===
###Adding the framework to your Xcode project###
Copy `AdColony.framework` into your Xcode project and add it to all targets that will link AdColony.  

Open **Target > Build Settings > Architectures** and confirm that your Xcode project uses Base SDK version 9.0 or greater and that it does not use the `armv6` architecture.  

===
###Linking the required dependencies###
Add the following libraries and frameworks to **Target > Build Phases > Link Binary With Libraries**:
* `libz.1.2.5.tbd`
* `AdColony.framework`
* `AdSupport.framework`  (Set to Optional)
* `AudioToolbox.framework`
* `AVFoundation.framework`
* `CoreTelephony.framework`
* `EventKit.framework` (Set to Optional)
* `JavaScriptCore.framework`
* `MessageUI.framework`
* `Social.framework`  (Set to Optional)
* `StoreKit.framework`  (Set to Optional)
* `SystemConfiguration.framework`
* `WebKit.framework` (Set to Optional)

===
###Adding the necessary linker flags###
The AdColony SDK uses class loading, so you'll need to add the following linker flag to **Target > Build Settings > Linking > Other Linker Flags**:
* `-ObjC`

===
###Configuring Supported Orientations###
The AdColony SDK requires your app support all orientations globally. This requirement is in place because AdColony ads may be shown in any orientation, and our view controller needs your app to support that behavior. Please note that this requirement does not dictate that your app's interface support all orientations; you just have to override the global settings in your view controllers' `supportedInterfaceOrientations` method.

The easiest way to satisfy this requirement is by selecting all possible orientations under the **General** tab of your Xcode target:

[[assets/supported-orientations-plist.png|alt=Select orientations in plist]]

Note that you can also override the `application:supportedInterfaceOrientationsForWindow:` method in your AppDelegate class:

```objc
#import <AdColony/AdColony.h>

@implementation AppDelegate
/* Class body ... */

-(UIInterfaceOrientationMask)application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
    return UIInterfaceOrientationMaskAll;
}
```
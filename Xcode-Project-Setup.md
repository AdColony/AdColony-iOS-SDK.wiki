##Installation##
Copy `AdColony.framework` into your Xcode project and add it to all targets that will link AdColony.

Open **Target > Build Settings > Architectures** and confirm that your Xcode project uses Base SDK version 9.0 or greater and that it does not use the `armv6` architecture.

Add the following libraries and frameworks to **Target > Build Phases > Link Binary With Libraries**:
* `libz.1.2.5.tbd`
* `AdColony.framework`
* `AdSupport.framework`  (Set to Optional)
* `AudioToolbox.framework`
* `AVFoundation.framework`
* `CoreGraphics.framework`
* `CoreMedia.framework`
* `CoreTelephony.framework`
* `EventKit.framework`
* `EventKitUI.framework`
* `MediaPlayer.framework`
* `MessageUI.framework`
* `QuartzCore.framework`
* `Social.framework`  (Set to Optional)
* `StoreKit.framework`  (Set to Optional)
* `SystemConfiguration.framework`
* `WebKit.framework` (Set to Optional)
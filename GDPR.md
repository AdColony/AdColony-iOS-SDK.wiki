## Contents ##
* [API Details](https://adcolony-www-common.s3.amazonaws.com/Appledoc/3.3.4/index.html)
* [[Xcode Project Setup]]
* [[Interstitial Ads Quick Start Guide]]
* [[Rewarded Interstitial Ads Quick Start Guide]]
* [[GDPR]]

## Overview ##
This documentation is provided for compliance with the European Union's General Data Protection Regulation (GDPR). If you are collecting consent from your users, you can make use of APIs discussed below to inform AdColony and all downstream consumers of this information. Please see our [GDPR FAQ](https://www.adcolony.com/gdpr/) for more information.

---

### Passing Consent via AdColonyAppOptions ###

In the iOS SDK v3.3.4, we have added explicit methods to our AdColonyAppOptions API for GDPR compliance. We require the GDPR consent string to have a value of "1" or "0". A value of "1" implies the user has given consent to store and process personal information and a value of "0" means the user has declined consent.


##### Example Code ####
```objc
AdColonyAppOptions *options = [AdColonyAppOptions new];
options.gdprRequired = TRUE; // Indicates the GDPR requirement of the user. If it's true, the user's subject to the GDPR laws.
options.gdprConsentString = @"1"; // Your user's consent string. In this case, the user has given consent to store and process personal information.

// Pass options object to AdColony in configure call
[AdColony configureWithAppID:...
                     zoneIDs:@[...] 
                     options:options
                  completion:^(NSArray<AdColonyZone *> *zones) {}];
```

_**NOTE:**_ Originally this method was designed to follow the guidelines provided by the [Interactive Advertisement Bureau](https://iabtechlab.com/standards/gdpr-transparency-and-consent-framework/). At the time of our GDPR compliant 3.3.4 release, these guidelines have not been finalized. A separate announcement will be made in the future when this changes.
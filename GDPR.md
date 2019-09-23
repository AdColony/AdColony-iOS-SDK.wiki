* [[Project Setup]]
* [[Showing Interstitial Ads]]
* [[Showing Banner Ads]]
* [[Showing Rewarded Interstitial Ads]]
* GDPR
* [[SDK API Reference Guide]]
* [[Outdated APIs]]

---

This documentation is provided for compliance with the European Union's General Data Protection Regulation (GDPR). If you are collecting consent from your users, you can make use of APIs discussed below to inform AdColony and all downstream consumers of this information. Please see our [GDPR FAQ](https://www.adcolony.com/gdpr/) for more information.

## Passing Consent via AdColonyAppOptions ##

In the iOS SDK v3.3.4, we added explicit methods to our AdColonyAppOptions API for GDPR compliance. We require the GDPR consent string to have one of the following:

### The IAB Consent String ### 
For optimal fill rate we highly recommend using the IAB consent string to pass consent. More information on the IAB consent string can be found [here](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/blob/master/Consent%20string%20and%20vendor%20list%20formats%20v1.1%20Final.md#Consent-string-and-vendor-list-format).


### A value of "1" or "0" ###

A value of "1" implies the user has given consent to store and process personal information and a value of "0" means the user has declined consent. Please note that this is not compliant with IAB standards and may reduce your ad fill rate.

#### Code Example ####
```objc
/* Objective-C */

AdColonyAppOptions *options = [AdColonyAppOptions new];

// Indicates the GDPR requirement of the user. If it's true, the user's subject to the GDPR laws.
options.gdprRequired = YES;

// Your user's consent string. In this case, the user has given consent to store and process personal information.
options.gdprConsentString = @"1"; 

// Pass options object to AdColony in configure call
[AdColony configureWithAppID:/* App ID */ 
                     zoneIDs:@[/* Zone IDs */] 
                     options:options
                  completion:^(NSArray<AdColonyZone *> *zones) {}
];
```

```swift
/* Swift */

let options = AdColonyAppOptions()

// Indicates the GDPR requirement of the user. If it's true, the user's subject to the GDPR laws.
options.gdprRequired = true;

// Your user's consent string. In this case, the user has given consent to store and process personal information.
options.gdprConsentString = "1"; 

// Pass options object to AdColony in configure call
AdColony.configure(withAppID: /* App ID */, zoneIDs: /* Zone IDs */, options: options) { [weak self] (zones) in
   // ...
}
```

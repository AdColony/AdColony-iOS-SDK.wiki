### Overview ###
This documentation is provided for compliance with the European Union's General Data Protection Regulation (GDPR). If you are collecting consent from your users, you can make use of APIs discussed below to inform AdColony and all downstream consumers of this information. Please see our [GDPR FAQ](https://www.adcolony.com/gdpr/) for more information.

---

### Passing Consent via AdColonyAppOptions ###
In the iOS SDK v3.3.4, we have added explicit methods to our AdColonyAppOptions API for GDPR compliance.

This method follows the guidelines provided by the [Interactive Advertisement Bureau](https://iabtechlab.com/standards/gdpr-transparency-and-consent-framework/). More information on what the consent string should contain and how to build it can be found [here](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/blob/master/Consent%20string%20and%20vendor%20list%20formats%20v1.1%20Final.md#consent-string-and-vendor-list-format-v11-), and the official helper SDKs can be found [here](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/tree/master/Consent%20String%20SDK).

##### Example Code ####
```objc
AdColonyAppOptions *options = [AdColonyAppOptions new];
options.gdprConsentString = @"...";
options.gdprRequired = TRUE;

// Pass options object to AdColony in configure call
[AdColony configureWithAppID:...
                     zoneIDs:@[...] 
                     options:options
                  completion:^(NSArray<AdColonyZone *> *zones) {}];
```
### Overview ###
This documentation is provided for compliance with the European Union's General Data Protection Regulation (GDPR). If you are collecting consent from your users, you can make use of APIs discussed below to inform AdColony and all downstream consumers of this information. Please see our [GDPR FAQ](https://www.adcolony.com/gdpr/) for more information.

*NOTE: We are currently accessing the finalized documentation (posted 25 April 2018) on the IAB Transparency and Consent Standard for further SDK updates that may be necessary.*

---

### Passing Consent via AdColonyAppOptions ###
In the iOS SDK v3.3.4, we have added explicit methods to our AdColonyAppOptions API for GDPR compliance. You may use any combinations of these options.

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
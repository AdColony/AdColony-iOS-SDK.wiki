### Overview ###
This documentation is provided for compliance with the European Union's General Data Protection Regulation (GDPR). If you are collecting consent from your users, you can make use of APIs discussed below to inform AdColony and all downstream consumers of this information. Please see our [GDPR FAQ](https://www.adcolony.com/gdpr/) for more information.

*NOTE: We are currently accessing the finalized documentation (posted 25 April 2018) on the IAB Transparency and Consent Standard for further SDK updates that may be necessary.*

---

### Passing Consent via AdColonyAppOptions ###
#### Versions 3.3.3 and Above ####
In the iOS SDK v3.3.3, we have added explicit methods to our AdColonyAppOptions API for GDPR compliance. You may use any combinations of these options.

##### Example Code ####
```objc
AdColonyAppOptions *options = [AdColonyAppOptions new];
options.forgetDevice = TRUE;
options.disableProcessingPersonalInformation = TRUE;
options.disableStoringPersonalInformation = TRUE;

// Pass options object to AdColony in configure call
[AdColony configureWithAppID:/* App ID */ 
                     zoneIDs:@[/* Zone IDs */] 
                     options:options
                  completion:^(NSArray<AdColonyZone *> *zones) {}];
```

---

#### Versions 3.3.2 and Below ####
If you are using the iOS SDK v3.3.2 or lower, you must use our `[AdColonyAppOptions:setOption:withNumericValue:]` method to pass this information with specific keys:<br>
* `forget_device` : boolean - Setting to inform AdColony and all downstream consumers to remove all sensitive personal data for this device.
* `disable_processing` : boolean - Setting to disable processing of sensitive personal data within AdColony and all downstream consumers of that data.
* `disable_storage` : boolean - Setting to disable storage of sensitive personal data within AdColony and all downstream consumers of that data.

You may use any combinations of these options.

##### Example Code #####
```objc
AdColonyAppOptions *options = [AdColonyAppOptions new];
[options setOption:@"forget_device" withNumericValue:@(TRUE)];
[options setOption:@"disable_processing" withNumericValue:@(TRUE)];
[options setOption:@"disable_storage" withNumericValue:@(TRUE)];

// Pass options object to AdColony in configure call
[AdColony configureWithAppID:/* App ID */ 
                     zoneIDs:@[/* Zone IDs */] 
                     options:options
                  completion:^(NSArray<AdColonyZone *> *zones) {}];
```
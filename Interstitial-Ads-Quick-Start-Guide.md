### Contents ###
* [API Details](https://adcolony-www-common.s3.amazonaws.com/Appledoc/3.3.4/index.html)
* [[Xcode Project Setup]]
* [[Interstitial Ads Quick Start Guide]]
* [[Rewarded Interstitial Ads Quick Start Guide]]
* [[GDPR]]

---

AdColony interstitial ads are a video ad immediately followed by an endcard.

### Instructions ###
Once you've performed the required [[Xcode Project Setup]], you can display an AdColony interstitial ad in your app in four easy steps:

1. Create or sign into your [AdColony account](http://clients.adcolony.com) and retrieve the AdColony app ID and AdColony zone ID for your app. For help, see [Setting Up Apps And Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones).
2. Configure AdColony with your app and zone IDs.
3. Request an interstitial from AdColony.
4. Show the ad.

---
### Code Example - Configuring AdColony ###
Configure the AdColony SDK using the app and zone IDs you created in the [control panel](http://clients.adcolony.com).
```objc
#import <AdColony/AdColony.h>

@implementation AppDelegate

/* Class body ... */

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    /* Method body ... */

    [AdColony configureWithAppID:/* App ID */ 
                         zoneIDs:@[/* Zone IDs */] 
                         options:nil
                      completion:^(NSArray<AdColonyZone*>* zones) {}
    ];

    return YES;
}
```

---
### Code Example - Requesting an Interstitial ###
```objc
#import <AdColony/AdColony.h>

@implementation ViewController

/* Class body ... */

-(void)requestInterstitial {
    [AdColony requestInterstitialInZone:/* Zone ID */ options:nil
        success:^(AdColonyInterstitial* ad) {
            ad.open = ^{
                NSLog(@"Ad opened");
            };
            ad.close = ^{
                NSLog(@"Ad closed");
            };

            _ad = ad;
        }
        failure:^(AdColonyAdRequestError* error) {
            NSLog(@"Interstitial request failed with error: %@", [error localizedDescription]);
        }
     ];
}
```

---
### Code Example - Showing the Interstitial ###
Using the AdColonyInterstitial object passed back via the success handler, trigger a fullscreen ad experience when appropriate.
```objc
#import <AdColony/AdColony.h>

@implementation ViewController

/* Class body ... */

-(void)showInterstitial {
    [_ad showWithPresentingViewController:self];
}
```
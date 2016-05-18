Rewarded AdColony interstitial ads differ from regular interstitials in that they have virtual currency attached to them. When the user watches a rewarded ad, then SDK will grant the user virtual currency.

###Instructions###
Once you've performed the required [[Xcode Project Setup]], you can display a rewarded AdColony interstitial ad and reward the user in six easy steps:

1. Create or sign into your [AdColony account](http://clients.adcolony.com) and retrieve the AdColony app ID and AdColony zone ID for your app. For help, see [Setting Up Apps And Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones).
2. Configure your zone for rewards.
3. Configure AdColony with your app ID and zone ID.
4. Request a rewarded interstitial from AdColony.
5. Show the ad.
6. Reward the user using your zone's reward handler.

===
###Example - Configuring your zone for rewards###
Set Zone Type to be Value Exchange/V4VC  

[[assets/v4vc_zone_config.png|alt=AdColony V4VC Zone Config]]  
===
###Code Example - Configuring the SDK with a Rewarded Zone###
Configure the AdColony SDK using the app and zone ID you created in the [control panel](http://clients.adcolony.com).
```objc
#import <AdColony/AdColony.h>

@implementation AppDelegate
/* Class body ... */

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    /* Method body ... */

    [AdColony configureWithAppID:/* App ID */ zoneIDs:@[/* Zone ID */] options:options completion:^(NSArray<AdColonyZone*>* zones) {
        AdColonyZone* zone = [zones firstObject];

        /* Set the zone's reward handler block */
        zone.reward = ^(BOOL success, NSString* name, int amount) {
            NSLog(@"Reward with success: %@ name: %@ and amount: %d", success ? @"YES" : @"NO", name, amount);
            [self rewardUser];
        };
    }];

    return YES;
}
```

===
###Code Example - Requesting an interstitial###
```objc
#import <AdColony/AdColony.h>

@implementation ViewController

/* Class body ... */
-(void)requestInterstitial {
    [AdColony requestInterstitialInZone:/* Zone ID */ options:nil
        success:^(AdColonyInterstitial* ad) {
            ad.open = ^{
                NSLog(@"SDKTESTAPP: Ad opened");
            };
            ad.close = ^{
                NSLog(@"SDKTESTAPP: Ad closed");
            };

            _ad = ad;
        }
        failure:^(AdColonyAdRequestError* error) {
            NSLog(@"Interstitial request failed with error: %@", [error localizedDescription]);
        }
     ];
}
```

===
###Code Example - Showing the Rewarded Interstitial###
Using the AdColonyInterstitial object passed back via the success handler, trigger a fullscreen ad experience when appropriate.
```objc
#import <AdColony/AdColony.h>

@implementation ViewController

/* Class body ... */
-(void)showInterstitial {
    [_ad showWithPresentingViewController:self];
}
```

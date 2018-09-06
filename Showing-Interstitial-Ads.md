* [[Project Setup]]
* Showing Interstitial Ads
* [[Showing Rewarded Interstitial Ads]]
* [[GDPR]]
* [[API Reference Guide]]

---

Once you've performed the required project setup, you can display an AdColony interstitial ad in your app in a few easy steps:

## Step 1: Configure AdColony ##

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

## Step 2: Request an Interstitial Ad ##
Next, request an ad for a zone and setup the open/close callbacks if necessary. It's a good idea to store the ad object returned in the success handler for showing the ad later.

```objc
#import <AdColony/AdColony.h>

@implementation ViewController

/* Class body ... */

- (void)requestInterstitial {
    [AdColony requestInterstitialInZone:/* Zone ID */ options:nil
        success:^(AdColonyInterstitial* ad) {
            ad.open = ^{
            };
            ad.close = ^{
            };

            self.ad = ad;
        }
        failure:^(AdColonyAdRequestError* error) {
            NSLog(@"Interstitial request failed with error: %@", [error localizedDescription]);
        }
     ];
}
```

## Step 3: Show the Interstitial Ad ##

Using the AdColonyInterstitial object passed back via the success handler, show your ad object when appropriate.

```objc
#import <AdColony/AdColony.h>

@implementation ViewController

/* Class body ... */

-(void)showInterstitial {
    [self.ad showWithPresentingViewController:self];
}
```
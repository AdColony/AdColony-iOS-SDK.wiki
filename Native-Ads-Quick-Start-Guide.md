**If you are interested in integrating Instant-Feed ads into your app, please contact us at support@adcolony.com. Due to the complex nature of its usage, Instant-Feed is currently only available to approved publishers.**

[[assets/instant-feed-example.png|alt=Instant-Feed Integration Example]]

AdColony Instant-Feed is a native ad unit (requires iOS 7.0 and above) that allows you to blend AdColony ads directly into your app’s content, closely matching the form and function of your existing user experience. Prior to Instant-Feed, all AdColony ads were displayed as full-screen interstitials. 

Instant-Feed ads consist of two experiences: the first is the native experience where the AdColony SDK provides text, images, and a native video and engagement container that you use to construct your customized native ad experience. The second user experience is triggered if a user taps on the video container, at which point the AdColony SDK will display a full-screen interstitial ad automatically.

---
### Instructions ###
Once you've performed the required [[Xcode Project Setup]], you can display an AdColony Instant-Feed ads in your app by the following steps:

1. Create or sign into your [AdColony account](http://clients.adcolony.com) and retrieve the AdColony app ID and AdColony zone IDs for your app. For help, see [Setting Up Apps And Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones).
2. Don't forget to contact our support team at support@adcolony.com in order to get approval to use Instant-Feed and so that we can enable Instant-Feed in your zones.
3. Add code that runs on app launch to configure AdColony with your app ID and zone ID.
4. Add code to request an `AdColonyNativeAdView` object.
5. Use the `AdColonyNativeAdView` object's API to retrieve the ad-specific information required to flesh out your placement.
6. Insert a sponsored content indicator into your placement.
7. Insert the ad into your native user interface placement.

---
### Code Example - Configuration ###
The sample app in our SDK package named AdColonyBasic demonstrates the configuration process, which works identically for Instant-Feed ads. 

**AppDelegate.m**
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
For most apps, the `application:didFinishLaunchingWithOptions:` method is the entry-point from `main`. This is where you'll configure AdColony using `configureWithAppID:zoneIDs:options:completion:` so that AdColony can start getting ads ready for display as soon as your app launches. It's important that you use *your* app's AdColony app ID and zone IDs, not the ones used by the sample apps. Don't forget to import the AdColony header!

---
### Code Example - Obtaining an AdColonyNativeAdView ###
**ViewController.m**
```objc
#import <AdColony/AdColony.h>

@implementation ViewController
/* Class body ... */

- (void)requestNativeAd {
    [AdColony requestNativeAdViewInZone:/* Zone ID */ size:CGSizeMake(300, 169) options:nil viewController:self
        success:^(AdColonyNativeAdView* _Nonnull ad) {
            NSLog(@"AdColony returned a valid native ad view for zone: %@", ad.zoneID);
            
            //Referencing the ad object from within one of its block-based handlers will cause a retain cycle
            __weak AdColonyNativeAdView* weakAd = ad;
            
            //Native video start handler
            ad.start = ^{
                NSLog(@"AdColonyNativeAdView: %@ has started", weakAd);
            };
            
            //Native video finish handler
            ad.finish = ^{
                NSLog(@"AdColonyNativeAdView: %@ has finished", weakAd);
            };
            
            //Native video open handler
            ad.open = ^{
                NSLog(@"AdColonyNativeAdView: %@ has opened", weakAd);
            };
            
            //Native ad close handler
            ad.close = ^{
                NSLog(@"AdColonyNativeAdView: %@ has closed", weakAd);
            };

            //Add the new ad to a set of ready ads
            [_adQueue addObject:ad];
        }
        failure:^(AdColonyAdRequestError* _Nonnull error) {
            NSLog(@"AdColony returned an error: %@ with suggestion: %@", [error localizedDescription], [error localizedRecoverySuggestion]);
            [self requestAd];
        }
     ];
}
```
This code example illustrates how to obtain an `AdColonyNativeAdView` object using `[AdColony requestNativeAdViewInZone:size:options:viewController:success:failure:]`. You must pass a pointer to your UIViewController in which you will display the ad; in this example, that's `self`. It's important to note that not all ad requests succeed. In the case that the ad request is successful, the success block will be invoked. If the request fails, the failure block will be called. We recommend handling this situation by laying out your user interface as if there was no intention to display an ad. Do not leave a blank space in your user interface where the ad would have been displayed.

---
### Code Example - Configuring UI Components ###
**ViewController.m**
```objc
#import <AdColony/AdColony.h>

@implementation ViewController
/* Class body ... */

- (FeedCellAd *)createCellWithAdView:(AdColonyNativeAdView *)adView indexPath:(NSIndexPath *)indexPath {
    FeedCellAd *adCell = [_tableView dequeueReusableCellWithIdentifier:kFeedCellAd forIndexPath:indexPath];
    
    //Configure the cell's view elements using the properties of the AdColonyNativeAdView
    adCell.advertiserLabel.text = adView.advertiserName;
    adCell.iconView.image  = adView.advertiserIcon;
    adCell.titleLabel.text = adView.adTitle;
    
    //Size the native ad view appropriately
    CGFloat videoWidth  = adCell.adContainer.frame.size.width;
    CGFloat videoHeight = adCell.adContainer.frame.size.height;
    [adView setFrame:CGRectMake(0, 0, videoWidth, videoHeight)];

    /* Style the ad's (optional) engagement button to match the app */
    if (adView.engagementButton) {
        /* Adjust button background image, font color, etc. ... */

        adCell.engagementButton = adView.engagementButton;
    }
    
    //Add the video view to the cell
    adCell.adView = adView;
    
    return adCell;
}
```

This example illustrates how to configure the ad-specific information required to flesh out the user interface placement. This includes the advertiser's name and icon as well as the ad's title. The code also chooses a string to use to indicate to the user that the placement is an advertisement. It is recommended that all of these pieces of information are displayed in your placement, but we only require you to display the advertiser's name and the sponsored content indicator. These strings and images will be inserted into `UILabel`s and `UIImageView`s within the placement. The example then checks to see if the ad contains an engagement button and adjusts the engagement button's appearance to match the app. You must not change the text displayed by the engagement button. 

---
### Pausing and Resuming ###
In previous versions of the iOS SDK, it was required that developers programmatically pause and resume their  AdColonyNativeAdViews when appropriate. This requirement has been removed in the 3.1 SDK. As of 3.1, AdColonyNativeAdViews will automatically pause when less than 50% of its pixels are visible and, in turn, enter playback when 50% (or more) pixels are visible.

---
### Notes ###
The is a minimal example, please make note of the detailed comments in the `AdColonyNativeAdView.h` header file.
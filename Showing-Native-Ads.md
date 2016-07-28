**If you are interested in integrating Instant-Feed ads into your app, please contact us at support@adcolony.com. Due to the complex nature of its usage, Instant-Feed is currently only available to approved publishers.**

AdColony Instant-Feed is a native ad unit (requires iOS 7.0 and above) that allows you to blend AdColony ads directly into your app’s content, closely matching the form and function of your existing user experience. Prior to Instant-Feed, all AdColony ads were displayed as full-screen interstitials. 

Instant-Feed ads consist of two experiences: the first is the native experience where the AdColony SDK provides text, images, and a native video and engagement container that you use to construct your customized native ad experience. The second user experience is triggered if a user taps on the video container, at which point the AdColony SDK will display a full-screen interstitial ad automatically.

[[assets/instant-feed-example.png|alt=Instant-Feed Integration Example]]

###Instructions###
Once you've performed the required [[Project Setup]], you can display an AdColony Instant-Feed ads in your app by the following steps:

1. Create or sign into your [AdColony account](http://clients.adcolony.com) and retrieve the AdColony app ID and AdColony zone IDs for your app. For help, see [Setting Up Apps And Zones](http://support.adcolony.com/customer/portal/articles/761987-setting-up-apps-zones).
2. Don't forget to contact our support team at support@adcolony.com in order to get approval to use Instant-Feed and so that we can enable Instant-Feed in your zones.
3. Add code that runs on app launch to configure AdColony with your app ID and zone ID.
4. Add code to request an `AdColonyNativeAdView` object.
5. Use the `AdColonyNativeAdView` object's API to retrieve the ad-specific information required to flesh out your placement.
6. Insert a sponsored content indicator into your placement.
7. Insert the ad into your native user interface placement.
8. Ensure that the native ad will pause and resume properly.

###Code Example - Configuration###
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

###Code Example - Obtaining an AdColonyNativeAdView###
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

###Code Example - Configuring the UI components of an AdColonyNativeAdView###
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

This example illustrates how to configure the ad-specific information required to flesh out the user interface placement. This includes the advertiser's name and icon as well as the ad's title and description. The code also chooses a string to use to indicate to the user that the placement is an advertisement. It is recommended that all of these pieces of information are displayed in your placement, but we only require you to display the advertiser's name and the sponsored content indicator. These strings and images will be inserted into `UILabel`s and `UIImageView`s within the placement. The example then checks to see if the ad contains an engagement button and adjusts the engagement button's appearance to match the app. You must not change the text displayed by the engagement button.

Lastly, the example sets a frame size for the native ad in preparation to insert it into the user interface. The `AdColonyNativeAdView` is a subclass of `UIView` that includes all the necessary machinery to display the video component of the advertisement and the engagement button, so it's important that it is sized well. To help with this, the `AdColonyNativeAdView` class exposes a method to compute a recommended height that you should use to ensure that there is no unnecessary wasted space within the ad placement. Once this is done, your simply insert the `AdColonyNativeAdView` into the user interface alongside any other required `UILabel`s or `UIImageView`s that you need to display the rest of the ad content.

###Pausing and Resuming###
Instant-Feed is designed for use within scrolling content on iOS. The intended user-experience is that the video will begin playing when first displayed, will pause when scrolled off screen, and will resume playing when scrolled back on screen. The `AdColonyNativeAdView` is able to determine when it first becomes visible to the user, so it will start playing automatically. Unfortunately, because of limitations with the APIs of `UITableView`s and `UIScrollView`s, _your_ code *must* handle cases where the `AdColonyNativeAdView` moves off screen and back on again. You also need to handle the case where your view controller containing `AdColonyNativeAdView`s disappears and reappears. Finally, you must take care when using re-usable `UITableViewCell`s.

**Requirements**  
In order to comply with contractual requirements regarding implementation and valid impressions, we require the following from Publishers:   

1. The video player must be in a viewable area and nothing should be covering it.  
2. The video should start/resume playing when 50% of the pixels are within the viewable area.  
3. The video should pause as soon as > 50% of the pixels go out of the viewable area, in any direction.  

**Note:** For those also developing for Android, the Android SDK automatically manages start/resume and pause behavior on that platform.   

**Scrolling Ads On-Screen and Off-Screen**  
Whenever a cell or a view containing an `AdColonyNativeAdView` is scrolled off screen, you must call the `pause` method on the corresponding ad view. Likewise, whenever it is scrolled back on screen, you must call the `resume` method. When using a `UITableViewController`, this is as simple as implementing the delegate methods in the following example.

```objc
#import <AdColony/AdColony.h>
#import <AdColony/AdColonyNativeAdView.h>

@implementation ViewController
/* Class body ... */

- (void)tableView:(UITableView *)tableView willDisplayCell:(UITableViewCell *)cell forRowAtIndexPath:(NSIndexPath *)indexPath {
    AdColonyNativeAdView* adView = nil; /* TODO: App specific code to get the ad view for the cell ... */
    [adView resume];
}

- (void)tableView:(UITableView *)tableView didEndDisplayingCell:(UITableViewCell *)cell forRowAtIndexPath:(NSIndexPath *)indexPath {
    AdColonyNativeAdView* adView = nil; /* TODO: App specific code to get the ad view for the cell ... */
    [adView pause];	
}
```

--

**View Controller Visibility**  
We recommend that you store pointers to any `AdColonyNativeAdView`s you create in an array in your view controller. Then just iterate over them when you need to pause the ads. When you need to resume ads, you should only resume ones that are currently visible on screen, as shown in the following example, which assumes usage of a `UITableViewController`.

```objc
#import <AdColony/AdColony.h>
#import <AdColony/AdColonyNativeAdView.h>

@implementation ViewController
/* Class body ... */

- (void)viewWillAppear:(BOOL)animated {
    for(UITableViewCell* cell in [self.tableView visibleCells]) {
    	AdColonyNativeAdView* adView = nil; /* TODO: App specific code to get the ad view for the cell ... */
        [adView resume];
    }
}

- (void)viewWillDisappear:(BOOL)animated {
    for(AdColonyNativeAdView* adView in adViews) {
        [adView pause];
    }
}
```

--

**Cell Re-use**  
When a user is scrolling through a feed of content, that content is generally expected not to change unless a "refresh" action occurs. We believe this also applies to ads. Because the AdColony SDK might provide a new ad upon each request for an `AdColonyNativeAdView`, you should store the Instant-Feed ads you request outside of your `UITableViewCell`s so that you can maintain consistency across cell reuse. You should associate each `AdColonyNativeAdView` with the `NSIndexPath` where it first appeared in your table view, so that you can reuse the ad view in the same place if that row happens to come back on screen. Since you typically add the `AdColonyNativeAdView` as a subview of a cell, you will want to remove it from the cell's subviews when that cell is being reused.

###Notes###
The is a minimal example, please make note of the detailed comments in the `AdColonyNativeAdView.h` header file. A sample app demonstrating the full functionality will be available shortly.
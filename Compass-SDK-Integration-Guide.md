This SDK integration guide covers all supported platforms. When necessary, there may be platform-specific sections.

###Major Features
* [Installation and Initialization](#installation-and-initialization) - Initializing and configuring the AdColony SDK
* [Stats](#stats) - Instrument application for desired stats (used for both segmentation and automation)
* [Messaging](#messaging) - Native push notifications & custom in-app messaging (banners & modals)
  * [Push Notifications](#push-notifications)
  * [In-App Messages](#in-app-messages)
* [Deep Links](#deep-links) - Launch your application from other applications/ads and receive custom payloads
* [VIP Ranks](#vip-ranks) - Retrieve VIP rank data about a user to customize their experience
* [Rewards](#rewards) - Grant digital rewards to users
* [In-App Purchases](#in-app-purchases) - Notify service of In-App purchases (used to incentivize spend & monetization)
* [User Interface](#user-interface) - Provide access to Overlay from your application
* [Usage Scenarios](#usage-scenarios) - Typical integration scenarios

##Installation and Initialization
####Installation
1. Follow the same instructions for AdColony.
2. If using the Push Messaging Service, add the following line to the dependencies block in the app module's build.gradle file:

    ```compile 'com.google.android.gms:play-services-gcm:9.0.0'```

####Initialization
All notifications and callbacks are handled from the single AdColonyPubServicesCallbacks class. We also recommend that there is a single implemented AdColonyPubServicesCallbacks class that receives all the notifications from the SDK. For example, the AdColonyPubServicesCallbacks class could be created in the project’s application ```onCreate()``` method, to make sure there is a single instance.

In order to ensure that you receive all callbacks, the following code should be called before configure.
    ```AdColonyPubServices.addListener(callbacks);```

The SDK requires an Activity reference, so we recommend that the SDK configuration occurs in the ```onCreate()``` method in your Main Launcher Activity. Also, ```AdColony.configure()``` must be called before ```AdColonyPubServices.configure()```. See the example in an activity below:
   ```java
   public class MyActivity extends Activity{
      private static final String APP_ID = "app-id-from-AdColony-dev-portal";
      @Override
      protected void onCreate(Bundle savedInstanceState) {
         super.onCreate(savedInstanceState);
         // Configure AdColony for Ads (must be first)
         AdColony.configure(this, null, APP_ID, null);

         // Configure AdColony for Publisher Services
         AdColonyPubServices.configure(this, null);
      }
   }
```
In the example above, the second parameter in ```AdColonyPubServices.configure()``` is a map of initialization parameters. For most situations, an app just needs to pass null as this parameter, as it is handled internally during the configuration process. This parameter is only used in special situations. Also, in this example, the value of ```APP_ID``` can be obtained from the AdColony developer console.

## Stats

Compass Stats can track any in-app activity and form the basic building blocks of Compass’ programs.

The Compass Stats system powers the Compass Segmentation tool, which allows Messages, Achievements, and VIP Ranks to be targeted to specific user groups. By instrumenting stats within an app, Compass contains the data necessary to automatically trigger Achievements, Message notifications and other features as user action (or inaction) meets criteria set by the developer.

Compass supports special suffixes for Stats to affect how the data will be treated. For example, to track the meters_traveled within a single round, instead of creating a special, “per round” stat, Compass will automatically create one based on the core developer-created stat.

Compass will automatically create new Stats with the following suffixes for each developer-created stat:
* `_per_round` - accumulates the value of the stat within a single round
* `_days` - total days that this stat had been modified
* `_day_streak` - total sequential days that this stats has been modified 

Then, a developer would just adjust the meters_traveled stats from the Compass SDK and meters_traveled_per_round will automatically be adjusted based on the round state.

Stats are locally cached and periodically sent to the server to conserve network bandwidth and power consumption. To further optimize, unless you’d like to receive an achievement notification during gameplay, we recommend updating stats at the end of a round when possible.

To see a list of valid statistics or create custom statistics, please visit the Developer Portal.

#### Incrementing/Decrementing Stats

To encourage completing rounds in your game, you might have an achievement for firing a weapon 100 times within the month. You could track that by creating a weapon_fires stat incrementing it from the application. Incrementing is the most common approach to using stats within the service.

#### Set Stats

You can also set a stat directly. However, if a user is logged into the service with two separate devices, the first call will be overwritten by the second. For that reason, it’s recommended to increment if possible as they will interleave with operations from other devices.

#### Round Start & Round End

These methods mark the start and end of a round so that _per_round stats be be calculated properly.

#### Details
#####Methods
* `incrementStat`: Increments a stat by a specified value, the value can be positive or negative.
* `setStat` : Sets a stat’s value. This can be used to reset a stat’s value to zero.
* `markStartRound` : Marks the start of a round for stat aggregation.
* `markEndRound` : Marks the end of a round for stat aggregation.
* `getStatValue` : Retrieves a single stat by name
* `getStats` : Retrieves all the stats.
* `refreshStats`: Refreshes the local stat cache from the server.

#####Callbacks
* `onStatsRefreshed` : This notification is fired after the stats have been retrieved from the server. This can happen at various times and it’s up to the client how to propagate the message to its own user interface if appropriate. It’s possible that no changes in the stats have occurred between each callback.

####Code Example
```java
AdColonyPubServices.incrementStat("berries", 1);

void startRound() {
   AdColonyPubServices.markStartRound();
}

void fireWeapon() {
   AdColonyPubServices.incrementStat("weapon_fires", 1);
}

void spendCoins(int value) {
   AdColonyPubServices.incrementStat("coins", -value);
}

void levelUp() {
   level++;
   AdColonyPubServices.setStat("level", level);
}

void endRound() {
   AdColonyPubServices.markEndRound();
}
```

## Messaging

Compass Messaging provides a combination of Push Notifications and In-App Messaging, all of which can be customized, segmented, scheduled and triggered.

Push Notifications utilize the built-in notification systems for devices to alert users of a Message even if they’re not currently using the app or device itself.

In-App Banner Messages slide down from the top of the screen for a few seconds to notify users of an important information such as earning a Reward or increasing VIP Rank.

In-App Modal Messages are larger displays that can vary in size, from a small box to a full screen message. Modal Messages can be utilized to announce major updates or a limited-time Event.

All Compass Messages allow users to tap and be directly taken to a corresponding page within the Compass Overlay or deep linked to a specific location within the app.

### Push Notifications

Push messages are useful in keeping your users informed with timely and relevant content, even if your app is running in the background or inactive.

#### Push Notifications Details

Push Messages are useful in keeping your users informed with timely and relevant content, even if your app is running in the background or inactive.

##### Push Setup Instructions:

###### 1. Setup Push From Google:

1. Create a Google Cloud Application via the [Google Services Wizard](https://developers.google.com/mobile/add?platform=android&cntapi=gcm&cnturl=https:%2F%2Fdevelopers.google.com%2Fcloud-messaging%2Fandroid%2Fclient&cntlbl=Continue%20Adding%20GCM%20Support&%3Fconfigured%3Dtrue)
2. Enable _Google Cloud Messaging(GCM)_ on the Choose and Configure Services screen of the Google Services Wizard
3. Generate and download the _google-services.json_ configuration file.

###### 2. Setup Push on AdColony Compass Portal

1. Go to the [Google Cloud Console API Manager](https://console.cloud.google.com/) and click Credentials.
2. Copy the value of your Server key that was generated for your Google Cloud Messaging app.
3. In the AdColony Compass developer console go to _Settings > Message Settings_.
4. Enter the key from step 2 into the Production Key field and click _Save Production Key_.

###### 3. Enable Google Services in App:

1. Put the google-servies.json file that was generated for your GCM app, and place it in your /app folder in your project directory (or the module where your application’s source code resides).
2. Add the following code to buildscript.dependencies in your top-level build.gradle file:
  `classpath 'com.google.gms:google-services:3.0.0'`
3. In your app build.gradle file place the follow code at the root:
`apply plugin: 'com.google.gms.google-services'`
4. Add the following required dependencies to your app’s build.gradle file:
```java 
compile 'com.google.android.gms:play-services-ads:9.0.0'
compile 'com.google.android.gms:play-services-gcm:9.0.0'
```
###### 4. Configure AndroidManifest.xml
Add the following permissions:
```java
<permission android:name="your-package-name.permission.C2D_MESSAGE"
            android:protectionLevel="signature"/>
<uses-permission android:name="your-package-name.c2dm.permission.C2D_MESSAGE"/>
```
Include the following under the application element. Note: "your-package-name" is the name of your application package:
```java
<meta-data android:name="com.google.android.gms.version"
           android:value="@integer/google_play_services_version"/>

<receiver android:name="com.google.android.gms.gcm.GcmReceiver"
          android:exported="true"
          android:permission="com.google.android.c2dm.permission.SEND" >
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
        <category android:name="your-package-name" />
    </intent-filter>
</receiver>
<service
    android:name="com.adcolony.sdk.AdColonyPubServicesPushGcmListenerService"
    android:exported="false" >
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
    </intent-filter>
</service>
<service
    android:name="com.adcolony.sdk.AdColonyPubServicesPushRegIdListenerService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.android.gms.iid.InstanceID" />
    </intent-filter>
</service>
<service
    android:name="com.adcolony.sdk.AdColonyPubServicesPushRegIdIntentService"
    android:exported="false">
</service>
<activity android:name="com.adcolony.sdk.MessagingLaunchActivity">
    <intent-filter>
        <action android:name="com.adcolony.sdk.MessagingLaunchActivity.PUSH_ACTION" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```

#### Methods
* `registerForPushNotifications`
Enables the application for push notifications. This starts the process of retrieving a registration token with the GCM push service in order to start receiving push notifications on this device. This must be called by the developer to start receiving AdColony Compass push notifications. The callback onPushRegistrationSuccess or onPushRegistrationFailure will be called to indicate the state of registering for the AdColony Push Notification Service.
* `unregisterForPushNotifications`
This disables the application from receiving AdColony push notifications.

#### Callbacks
* `onPushNotificationReceived`
AdColonyPubServicesCallbacks.onPushNotificationReceived is called when the SDK receives a push notification. The parameter pushNotification is an object that contains all the data for the received push notification.
* `onPushRegistrationSuccess`
This method is called when the SDK successfully registers the app with the GCM Service and obtains a push token. The push token is passed as the parameter to this callback.

* `onPushRegistrationFailure`
This method is called when the SDK fails to register the app with the GCM service. The parameter, exception, is the exception that causes the push registration to fail.

#### Example
```java
public class MainActivity extends Activity {
   @Override
   protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      // any other necessary setup in onCreate of the Activity
      // callbacks example:
      AdColonyPubServicesCallbacks listener = new AdColonyPubServicesCallbacks() {
         @Override
         public void onPushRegistrationSuccess(String pushToken) {
            Log.d("MainActivity", "Push Registration Successful. Token="+pushToken);
         }

         @Override
         public void onPushRegistrationFailure(Exception exception) {
            Log.e("MainActivity", "Error during push registration: "+exception);
         }

         @Override
         public void onPushNotificationReceived(
                                 AdColonyPubServicesPushNotification pushNotification) {
            Log.d("MainActivity", "Push notification: "+pushNotification.toString());
         }
      };
      AdColonyPubServices.addListener(listener);
      // register for Push Notifications
      // The first parameter = null will use R.string.gcm_defaultSenderId value generated
      // from the google-services.json file to register for Push Notifications
      AdColonyPubServices.registerForPushNotifications(null);
   }
}
```

### In-App Messages

In-app messages display on the screen for a few seconds to notify the user of an important update, tip or reward through:
* **Banner** - A banner size notification that displays in apps
![in-app banner message](https://pubservices.adcolony.com/assets/docs/ui_notification_toast.png)
* **Modal** - A large overlay that displays in apps. This displays in the screen's center and is larger than the banner size.
![in-app modal](https://pubservices.adcolony.com/assets/docs/ui_notification_modal.png)

The client can optionally defer when messages appear by turning off the display of notifications. This would be useful if you would like to prohibit notifications during gameplay. It is then the developer’s responsibility to re-enable when ready. Any outstanding notifications will be shown at that time. **The default behavior of the service is to display all queued notifications immediately.**

#### Methods
* `setNotificationsAllowed`
Sets which notifications are allowed from the service. This only applies to in-app messages, not push messages.

#### Example
```java
private void updateNotificationsAllowed() {
  EnumSet<AdColonyPubServices.NotificationType> mask = EnumSet.noneOf(AdColonyPubServices.NotificationType.class);
  if (allowToasts) {
     mask.add(AdColonyPubServices.NotificationType.TOAST);
  }
  if (allowModals) {
     mask.add(AdColonyPubServices.NotificationType.MODAL);
  }
  AdColonyPubServices.setNotificationsAllowed(mask);
}
```

## Deep Links
Deep Links allow an app or specific content within an app to load when users interact with a Compass Message.

The Compass section of the AdColony Dashboard generates a custom scheme that developers register as a supported scheme within an app.

Compass supports several built-in functions that will be executed by apps, such as opening an external URL or opening a specific Achievement page within the Compass Overlay. Developers may also use Deep Links to pass custom app commands, either within Messages or outside of the app. The SDK parses the URI and informs the app of a Deep Link with the query string parsed into a key-value map.

What the application does with the deeplink is completely up to the developer. The Compass service facilitates a mechanism to pass these commands via push or in-app messaging.

### Setup
Retrieve the Deep Link scheme for your app from the AdColony Developer Portal under Settings > Message Settings > Deep Link Scheme (excluding "://"). This will be “your-scheme” in the code snippet blow.

If you haven’t added the MessagingLaunchActivity yet, add the following activity to your AndroidManifest.xml:
```java
<activity android:name="com.adcolony.sdk.MessagingLaunchActivity">
    <intent-filter>
        <data android:scheme="your-scheme" />
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
    </intent-filter>
</activity>
```
If you have already added the MessagingLaunchActivity to your AndroidManifest.xml, simply add the intent filter under that activity in order to handle deep links.

### Callbacks
* `onOpenUrl`
This callback method is called when the SDK receives a deep link. The first parameter is the URI that was used to open the application, the second parameters is a map of the query parameters passed in the deep-link, and the third parameter is a boolean that indicates whether or not the URI was from AdColony.

### Example
```java
public class MainActivity extends Activity {
   @Override
   protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      AdColonyPubServicesCallbacks listener = new AdColonyPubServicesCallbacks() {
         // implement any other methods that you require the callbacks for
         @Override
         public void onOpenUrl(Uri uri, Map<String, String> queryParams, boolean isAdColonyUri) {
             // TODO: handle the uri in your app
         }
      };
      AdColonyPubServices.addListener(listener);
      // configure AdColony and setup the rest of the activity.
   }
}
```

## VIP Ranks
Developers can segment, target and reward users based on loyalty status called VIP Rank. Users earn VIP Rank based on developer-defined criteria, such as completing Achievements, making In-App Purchases, launching the app for consecutive days, or other custom stats within the app. VIP Rank can grant users with exclusive app content, such as Achievements and Rewards, along with bonus in-app currency granted alongside each purchase.

VIP Ranks exist as part of a broader VIP System that both keeps users engaged and categorizes their level of engagement. Generally speaking, the higher a user’s rank, the more frequently and intensely they utilize the app and the more they spend.

Developers are able to set currency bonuses for users within each VIP Rank. For example, Compass can be configured to reward users with high VIP Ranks to receive a 100% currency bonus for every In-App Purchase (IAP). In this example, for every $1 a user spends on IAP, Compass grants an additional in-app currency bonus also worth $1.

Developers can also provide Rewards for users that attain new VIP Ranks. These Rewards can be any item configured in the Compass section of the AdColony Dashboard, such as in-app consumable or non-consumable items and in-app currency. These incentives encourage players to strive toward the next VIP Rank via spend or app usage.

VIP Ranks are best classified based on user activity and spend. Because IAP conversion is traditionally limited to a small percentage of users, it is best to require IAP as the criteria for the highest VIP Ranks, which should also offer the best Rewards and Purchase Bonuses.

### User VIP Information
A developer can retrieve information about a user for customizing their experience and determine how to market certain features. This data is based on a user’s spend and activity levels.

For example, developers can display a user’s VIP rank progress and bonus information before a purchase to incentivize IAP.

This is the current information exposed within the PubServices `VIPInformation` data structure:
* `RankName`: VIP rank name
* `NextRankName`: Next VIP rank name
* `RankLevel`: VIP rank level
* `NextRankLevel`:Next VIP rank level
* `BonusPerCurrencyLocaleUnit`: Total amount of in-game currency to grant per currency locale unit. This value should only be used for non-in-game currency IAP items, i.e. non-consumables or consumable objects. The mapping of in-game currency to currency unit is set from the AdColony Developer Portal.
  * For example, if an IAP item is described 
    * Price: $0.99 USD
    * bonusPerCurrencyLocaleUnit: 0.15
    * The developer sets a ratio of 1000 coins per USD, when a user purchases this product, they would receive a currency bonus of: `1000 * 0.99USD * 0.15 = 149 (148.5 rounded up)`
  * Bonus percentages may vary for each VIP rank. This is how the inGameCurrencyBonus is calculated for the OnInAppPurchaseReward event.

* `NextBonusPerCurrencyLocaleUnit`: Next VIP rank BonusPerCurrencyLocaleUnit
* `BonusPerProductUnit`: This is how the inGameCurrencyBonus is calculated for the OnInAppPurchaseReward event.
* `NextBonusPerProductUnit`: Next VIP rank BonusPerProductUnit
* `RankPercentProgress`: Percent progress to next rank. Max rank, 1.0.
* `TotalAchievementCount`: Number of achievements visible within the overlay, completed and uncompleted.
* `PendingAchievementRedemptionCount`: Raw data exposed for developer use for fields not yet strongly typed.

#### Methods
* `getVipInformation`: Returns the latest AdColonyPubServicesVIPInformation data. This data might change after significant events such as IAP purchases or achievement/event completions. It is best to query for the latest data before presenting it to the user. This is a synchronous call to retrieve cached information from the service.

#### Callbacks
* `onVIPInformationChanged`: This delegate method is called after the user’s VIP information has been changed. This can happen at any time and it’s up to the client how to propagate the message to its own user interface if appropriate.

#### Example
```java
AdColonyPubServicesVIPInformation vipInfo = AdColonyPubServices.getVIPInformation();
float rankProgress = vipInfo.rankProgress;
```

## Rewards
Compass allows developers to leverage existing in-app economies and items to provide highly desirable Rewards, such as in-app currency and items, to users of all levels.

After setting up digital currency and items within the Compass Rewards section of the AdColony Dashboard, developers can then assign any of these Rewards to an Achievement or VIP Rank.

Rewards are granted in two fundamental ways, activity and spend. This section deals with activity-based rewards, for spend-based rewards see the [In-App Purchases](#in-app-purchases) page.

**Digital items** are products available for redemption through the service and redeemed much like IAP items within an application. The service handles the redemption state so the developer doesn’t have to track that.

Digital redemption should be treated like a standard in-app purchases. When an item is redeemed, typically from the Overlay, `onGrantDigitalProductItem` will be called. The digital item should be granted to the user. The Overlay will show a redemption message to the user after granting a digital item. If the developer wants to close the Overlay to present a custom message to the user, call `loseOverlay` before the `onGrantDigitalProductItem` delegate completes.

It’s up to the developer to ensure the application supports the same digital items as what has been setup on the Developer Portal.

### Callbacks
* `onGrantDigitalProductItem`: This notification will be fired to inform the client that it can now grant the digital item to the user. The parameter, digitalItem, is the `AdColonyPubServicesDigitalItem` to be granted.

### Example
```java
@Override
public void onGrantDigitalProductItem(AdColonyPubServicesDigitalItem digitalItem) {
    // Grant the item, make sure to pay attention to the quantity
}
```

## In App Purchases
To increase monetization from your application’s IAP products, the service will give credit to the user based on their IAP purchases. This credit will be applied to the user in multiple forms, but it is important that each IAP purchase is sent to the service for proper accounting. The service will use secure backend server-to-server calls for all platforms to ensure the user cannot spoof IAP and gain credit.

### Granting In-App Purchase Rewards
Users get a percentage of in-game currency back for each of their purchases. There are two ways an award could be handled:
1. A percentage based on the price of the purchase
2. A percentage of the in-game currency of the purchase

If the IAP product is not an in-game currency pack, the user will receive an award based on the price of the purchase. Send 0 for `inGameCurrencyQuantityForProduct` in the following method.

If the IAP product is an in-game currency pack, the user will receive an award as a percentage of the currency pack quantity. This allows the user to receive a commensurate amount back even when developers offer currency packs at a non-linear scale. Send the amount of in-game currency within the product for `inGameCurrencyQuantityForProduct`.

#### Methods
* `grantRewardFromInAppPurchaseUse`: This method is used to grant a reward from the given IAP receipt. This receipt will be validated from a server. If the receipt has already been used or is invalid, no reward will be given. See `onInAppPurchaseRewardSuccess`.
* _receipt_ - is the JSON receipt returned from the Google Play purchase object
* _signature_ - is the signature from the Google Play purchase
* _locale_ - result within getSkuDetails() for purchase
* _priceMicro_ - result within getSkuDetails() for purchase
* _inGameCurrencyQuantityForProduct_ - is an integer value representing the in-game value of the product. If the product is in-game currency, pass in the amount of currency granted. This will be used to give the users a percentage of this currency back as a bonus based on their VIP status. Passing 0 will cause any in-game currency reward to be based on the price of the item.

#### Examples
_Receipt_ and _receiptSignature_ are those sent down from Google Play during the transaction. The parameter _secretKey_ can be found on the AdColony Compass Dashboard. _Locale_ and _priceMicro_ are values obtained from the `getSkuDetails()` method in the query inventory callback.

##### IAB-Helper Example
If the app utilizes Google’s IabHelper classes, these values will need to be manually pulled from the JSON string acquired by calling toString() on the getSkuDetails() method.
```java
Map<String, String> detailsMap = new HashMap<String, String>();

IabHelper.QueryInventoryFinishedListener mQueryFinishedListener = new IabHelper.QueryInventoryFinishedListener() {
  public void onQueryInventoryFinished(IabResult result, Inventory inv) {
    String skuDetailsString = inv.getSkuDetails(sku).toString();
    skuDetailsString = skuDetailsString.replace("SkuDetails:", "");
    detailsMap.put(sku, skuDetailsString);
  }
}

IabHelper.OnIabPurchaseFinishedListener mPurchaseFinishedListener = new IabHelper.OnIabPurchaseFinishedListener() {
  public void onIabPurchaseFinished(IabResult result, Purchase purchase) {

    // fetch the previously stored details.
    String details = detailsMap.get(purchase.getSku());
    JSONObject detailsJson = new JSONObject(details);;
    String locale = detailsJson.optString("price_currency_code");
    long priceMicro = detailsJson.optLong("price_amount_micros");
    String receipt = purchase.getOriginalJson();
    String receiptSignature = purchase.getSignature();

    // If the IAP product is in-game currency, this should be the amount of currency
    // granted by the purchase
    int inGameCurrentQuantityForProduct = 0;

    AdColonyPubServices.grantRewardFromInAppPurchaseGoogle(
      receipt,
      receiptSignature,
      secretKey,
      locale,
      priceMicro,
      inGameCurrentQuantityForProduct);
  }
}
```

##### Non IAB-Helper Implementation
If the application is not using the IabHelper implementation provided by Google, the app will need to retrieve these values from the Bundle returned by Google Play for getSkuDetails().
```java
Map<String, Object> skuInfoMap = new Map<String, Object>();
const int IN_APP_BILLING_VERSION = 3;

// NOTE: This should only run on a background thread
void retrieveProducts() {
  // Your IAP product ids
  ArrayList<String> skuList = new ArrayList<String>();

  // Your secret key generated by the AdColony Compass Dashboard
  String secretKey = ...;

  Bundle querySkus = new Bundle();
  querySkus.putStringArrayList(“ITEM_ID_LIST”, skuList);

  Bundle skuDetails = mService.getSkuDetails(IN_APP_BILLING_VERSION, getPackageName(),
                                             "inapp", querySkus);

  int response = skuDetails.getInt("RESPONSE_CODE");
  if (response == 0) {
    ArrayList<String> responseList = skuDetails.getStringArrayList("DETAILS_LIST");

    for (String thisResponse : responseList) {
      Map<String, Object> skuMap = new HashMap<String, Object>();

      JSONObject object = new JSONObject(thisResponse);
      String locale = object.getString("price_currency_code");
      long priceMicro = object.getLong("price_amount_micros");

      skuMap.put("locale", locale);
      skuMap.put("priceMicro", priceMicro);
      skuInfoMap.put(sku, skuMap);
    }
  }
}

// Override the method in an Activity
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
  super.onActivityResult(requestCode, resultCode, data);

  if (requestCode == 1001) {
    new Thread(new Runnable() {
      public void run() {
        handleIAPResponse(resultCode, data);
      }
    };
  }
}

// NOTE: This should only run on a background thread
void handleIAPResponse(resultCode, data) {
  int responseCode = data.getIntExtra("RESPONSE_CODE", 0);
  String purchaseData = data.getStringExtra("INAPP_PURCHASE_DATA");
  String dataSignature = data.getStringExtra("INAPP_DATA_SIGNATURE");

  if (resultCode == RESULT_OK) {
    JSONObject jObject = new JSONObject(purchaseData);
    String sku = jObject.getString("productId");

    Map<String, Object> skuDetails = (Map<String, Object>) skuInfoMap.get(sku);
    String locale = (String) skuDetails.get("locale");
    long priceMicro = (Long) skuDetails.get("priceMicro");

    // If the IAP product is in-game currency, this should be the amount of currency
    // granted by the purchase, otherwise zero
    int inGameCurrentQuantityForProduct = 0;

    if (consumables.contains(sku)) {
      // if the item is a consumable, it should be consumed before sending the grant
      // reward request to service
      int response = mService.consumePurchase(IN_APP_BILLING_VERSION, getPackageName(), token);
      if (response == 0) {
        AdColonyPubServices.grantRewardFromInAppPurchaseGoogle(purchaseData, dataSignature, secretKey, locale, priceMicro, inGameCurrentQuantityForProduct);
      }
    } else {
      AdColonyPubServices.grantRewardFromInAppPurchaseGoogle(purchaseData, dataSignature, secretKey, locale, priceMicro, inGameCurrentQuantityForProduct);
    }
  }
}
```

#### Handling the IAP Response
The developer will receive callbacks about IAP purchases, it is important to handle the success callback to grant an additional inGameCurrencyBonus to the user based on the amount of the purchase and their VIP rank.

##### Callbacks
* `onInAppPurchaseRewardSuccess`: This notification is fired after an in-app purchase is made and a reward has been granted. An internal toast message will have been queued. It is recommended that toasts are enabled via setNotificationsAllowed() when allowing users to make purchases. The first parameter, productId, is the product ID for the purchase reward requested. The second parameter, inGameCurrencyBonus, is the additional quantity of in-game currency the user will expect based on their VIP rank.
* `onInAppPurchaseRewardDidFail' :This notification is fired after an in-app purchase is made, AdColonyPubServices tried to grant a reward, but failed. The first parameter, productId, is the product ID for the purchase reward requested. The second parameter, error, provides details to the error occurred when trying to grant a reward.

##### IAP Response Example
```java
@Override
public void onInAppPurchaseRewardSuccess(String productId, int inGameCurrencyBonus) {
    // Give bonus reward
}

@Override
public void onInAppPurchaseRewardDidFail(String productId, String error) {
    // Reward not given

    // Can't complete the transaction, typically this is due to one of the following:
    // Network failure, client or server down
    // server cannot connect to Google Play
    // new client receipt the server doesn't recognize
    // invalid receipt sent
    // duplicate reeipt sent
    // Inspect the error for more details
}
```

## User Interface

### Methods
* `showOverlay`: This will only show the overlay if the service is in the correct application state for displaying a overlay to the user. The call will be ignored in all other cases. Developers should listen to the onServiceAvailabilityChanged delegate callback and check isServiceAvailable to determine when to show a button for the overlay.
* `isServiceAvailable`: Returns whether or not the Compass service is currently available.

### Callbacks
* `onAvailabilityChanged` : This notification is fired when the service availability has changed either due to an initialization, network condition, or server status. This callback should be used to determine the AdColonyPubServices overlay button visibility.
* `onOverlayVisibilityChanged`: This notification is fired when the overlay either appears or disappears. The developer could use this to determine when to pause the app if necessary when the overlay is opened or resume when the overlay is closed.

### Example
```java
public void PressOverlayButton() {
    if (AdColonyPubServices.isServiceAvailable()) {
        AdColonyPubServices.showOverlay();
    }
}

public class MyAdColonyPubServicesCallbacks implements AdColonyPubServicesCallbacks {

    // Sample callback implementation

    @Override
    public void onAvailabilityChanged(AdColonyPubServices.ServiceAvailability connectionStatus) {
        // Show or hide buttons, Overlay, etc.
        // This method will return an enum value for the connection status
        // See the JavaDocs for more information.
    }
}
```

## Usage Scenarios

### Achievements
Achievements allow developers to incentivize users to perform specific in-app actions, such as opening the app a consecutive number of days or completing a game level. Compass goes beyond standard achievement notifications to provide in-app rewards to users that complete them.

Achievements and coordinated messages may be utilized with segment-based targeting to create ongoing releases of new app content for all categories of users.

To use achievements:
* From the developer portal:
  * Setup a **Reward** (Settings > Rewards)
  * Add a **Stat** (Settings > Stats)
  * Create an **Achievement Set**
  * From the **Achievement Set**, create a new **Achievement** referencing the **Stat** and **Reward**. This can be setup per VIP Rank.
* From the application using the SDK:
  * Initialize the AdColony with PubServices SDK.
    * See Initialization section for details.
  * Instrument the application for your stat, via `IncrementStat` or `SetStat`.
    * See [Stats section](#stats) for details.
  * Handle granting the reward, via `OnGrantDigitalProductItem`.
    * See [Reward Section](#rewards) for details.
  * The application should have a button for the user to access the overlay and see available achievements and redeem rewards. This button should respond to service availability messages sent from the SDK.
    * See [UI section](#user-interface) for details.

### Implementing a Badge Counter for Outstanding Redemptions Available
Compass also provides a method to retrieve and display a badge count within the app to denote Achievements completed and rewards available for users to claim.
* Register for the OnVIPInformationChanged event
  * See [VIP Ranks](#vip-ranks) for details
* Get the current user’s VIP information, via GetVIPInformation
* Use the PendingAchievementRedemptionCount field to represent rewards available for redemption from achievements.

### Showing the Overlay
The Overlay is the main interface of the user’s VIP achievements and rewards for the application.

![overlay](https://pubservices.adcolony.com/assets/docs/ui_overlay2.png)

The user should be able to access the Overlay from within your game. Our recommendation is to include a button somewhere within your existing storefront mentioning ‘VIP’ or ‘Rewards’.

Please note the button must adhere to appropriate service availability events. In this way, the server can control visibility/access within the app.

See [UI section](#user-interface) for details.

### Giving Feedback to Users After Digital Redemption
When redeeming a digital item from the Overlay. An internal message will be presented to the user. If the developer wants to close the Overlay to present a custom message to the user, call `closeOverlay` during the `onGrantDigitalProductItem` callback.

After receiving some in-app notifications, digital rewards may also be granted to the user. In these cases, the Compass SDK will show the item redeemed, but showing an in-game message to match your UX may also be appropriate.

See [Rewards section](#rewards) for details.

### Freeing up Resources while in the Overlay
The app will be sent events when the Overlay is opened or closed. These events should be used to pause or resume any resource-intensive background activity (or duck any ongoing audio), as the Overlay will occupy the majority of the screen real estate when open.
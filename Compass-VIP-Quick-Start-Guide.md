This quick-start guide covers the high-level steps to begin utilizing the Compass Achievements and VIP System.

###Step 1: Integrate the SDK within your application

For complete details on installation or integration, please see the SDK Integration Guide.

###Step 2: Create an app

Apps define all feature settings including those for monetization, messaging, achievements, events, VIP programs, segmentation and more. Create apps in the AdColony Dashboard at: https://clients.adcolony.com/

###Step 3: Request Compass access

Once an app has been created, please e-mail the AdColony App ID to support@adcolony.com to enable Compass features for that app. Once enabled, the “Compass” button will appear on the app’s Monetization page in the AdColony Dashboard, which grants access to the rest of the Compass settings.

###Step 4: Create a Reward

Rewards are in-app digital items or currency offered to users in exchange for completing Achievements, completing Events, making In-App Purchases and more. For example, “Gold Coins” might be a Reward.
* Open the “Rewards” tab
* Click “New” to create a new Reward

Learn more about **Rewards** in the [[Compass SDK Integration Guide]]

###Step 5: Configure VIP Ranks

VIP Ranks are defined to allow users to level-up as they progress through the app experience. Each VIP Rank offers additional Achievements, Events, Rewards and more incentives.

* Select the “VIP” tab
* Configure VIP Rank Criteria and Details

Learn more about **VIP Ranks** in the [[Compass SDK Integration Guide]]

###Step 6: Create an Achievement Set

An Achievement Set is a container of Achievements. Achievement Sets can be highly customized, such as scheduled in advance or targeted to specific segments. For now, create a basic Achievement Set.

* Open the “Achievements” tab
* Click “New Achievement Set” and create your new Achievement Set
* Activate your Achievement Set

###Step 7: Create an Achievement

Achievements define in-app criteria users must meet to earn rewards. Unique Achievement rewards should be specified for each VIP Rank.

* Click “Create Achievement” and enter your Achievement Title and Description
* Setup your Achievement Condition; in this quick-start example, please use: app_session >= 1
(Note: The app_session stat increments whenever users launches your app. This means the achievement will be completed when a user launches the app a single time.)
* Add at least one Reward for each of the VIP Ranks
(Note: Bonuses offered at lower ranks are inherited by the higher ranks when the higher ranks don’t specify a different bonus.)

###Step 8: Test the Achievement

* Launch the app
* Look for the banner notification indicating the completion of your Achievement
* Tap the banner notification to bring up the VIP Overlay, which should indicate a single completed Achievement
* Tap on “Claim Reward” to redeem the Reward
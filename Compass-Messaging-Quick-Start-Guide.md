This quick-start guide covers the high-level steps to begin utilizing both Push Notifications and In-App Messaging.

### Step 1: Integrate the AdColony SDK within your app

For complete details on installation or integration, please see the SDK Integration Guide.

### Step 2: Set up an app within the AdColony Dashboard

Apps define all feature settings including those for monetization, messaging, achievements, events, VIP programs, segmentation and more. Create apps in the AdColony Dashboard at: https://clients.adcolony.com/

### Step 3: Request Compass access

Once an app has been created, please e-mail the AdColony App ID to support@adcolony.com to enable Compass features for that app. Once enabled, the “Compass” button will appear on the app’s Monetization page in the AdColony Dashboard, which grants access to the rest of the Compass settings.

### Step 4: Create a message

- Open the Messaging tab
- Click “Setup New Message”
- Enter your Message Title in place of the text “Untitled Message”
- Select Banner Message on the right
- Create and Customize Your Message
- Select “One-Time” for the type of delivery
- Select “Activate”

Learn more about Messages in the [[Compass SDK Integration Guide]]

### Step 5: Test the message

- Check the device’s notification center to view push notifications
- Launch the app to view in-app messages

**NOTE:** In-app messages will only be shown after some communication with our server after the message is sent. For instance, updating a stat, reinitializing, or sending some event data. To conserve battery usage with the SDK, a persistent connection to our server is not maintained. In-app messages are not pushed to clients immediately like normal push notifications.

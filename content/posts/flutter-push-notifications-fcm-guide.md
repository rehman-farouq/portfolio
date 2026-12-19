---
title: "Flutter Push Notifications FCM: Practical Setup Guide"
description: "Learn how to implement Flutter push notifications FCM across Android and iOS with reliable token management, foreground handling, and background messages."
category: "Tutorial"
publishedAt: "2026-12-19T10:29:56.091Z"
updatedAt: "2026-12-19T10:29:56.091Z"
keywords: ["Flutter push notifications FCM","firebase cloud messaging flutter","flutter fcm setup","flutter background notifications","flutter push notification handling","fcm token management flutter"]
tags: ["Flutter","Firebase","FCM","Mobile Development"]
faqs: [{"q":"Why are notifications not showing when my Flutter app is in the foreground?","a":"By default, FCM suppresses system banners when an app is in the foreground. You must listen to the FirebaseMessaging.onMessage stream and manually trigger an in-app banner or use a local notification plugin to display an alert."},{"q":"How do I handle push notifications when the Flutter app is terminated?","a":"Register a top-level background handler using FirebaseMessaging.onBackgroundMessage annotated with @pragma('vm:entry-point'). Additionally, call FirebaseMessaging.instance.getInitialMessage() during app launch to process notifications that cold-started the app."},{"q":"Do Flutter push notifications via FCM work without an Apple Developer account?","a":"No, an active Apple Developer account is mandatory for iOS push notifications. FCM routes iOS notifications through Apple Push Notification service (APNs), which requires an APNs Auth Key linked to your Apple developer team."},{"q":"Why do FCM device registration tokens change?","a":"FCM tokens refresh when the application is reinstalled, app data is cleared, or when Firebase rotates keys for security reasons. Implement the onTokenRefresh listener to update your backend database whenever a token changes."}]
lane: "evergreen"
---

Delivering timely alerts to mobile users requires a dependable messaging bridge between your backend infrastructure and client devices. Implementing Flutter push notifications FCM (Firebase Cloud Messaging) allows you to target Android, iOS, and web platforms using a unified API. This guide walks through configuring native platform requirements, managing registration tokens, and handling messages across every application lifecycle state.

## Architecture of Firebase Cloud Messaging in Flutter

FCM acts as an intermediary routing service between your application servers and end-user devices. When your server needs to trigger an alert, it transmits a message payload to Google's FCM backend using HTTP v1 APIs. FCM then determines the target device, coordinates with platform-specific push services, and delivers the message.

On Android, FCM communicates directly with Google Play Services installed on the device via a persistent system-level socket connection. This connection wakes the operating system when a message arrives and routes it to the specific package identifier.

On iOS, FCM does not communicate directly with the active device while the app is in the background. Instead, FCM acts as a client to the Apple Push Notification service (APNs). Google forwards your payload to Apple's APNs servers, which subsequently push the data to the target iOS device. Because of this dual-layer pipeline, iOS setup requires additional cryptographic credentials (an APNs authentication key or certificate) uploaded to your Firebase Console so that Firebase can act on your behalf.

Understanding this distinction is critical for debugging delivery failures. If an Android device receives messages but an iOS device does not, the problem almost always resides in the APNs credentials or provisioning profiles rather than the Flutter code itself.

## Configuring Android and iOS for FCM

Before writing Dart code, both mobile operating systems require native configuration to accept and display push payloads.

For Android, register your app within the Firebase console and download the `google-services.json` file into the `android/app/` directory. Ensure the Google Services Gradle plugin is declared in your project's build files. Starting with Android 8.0 (API level 26), all notifications must belong to a predefined Notification Channel; without a channel, notifications sent to backgrounded apps on modern Android versions will fail to display visually. Furthermore, Android 13 (API level 33) introduced the runtime permission `POST_NOTIFICATIONS`, meaning the operating system requires explicit user authorization before showing system tray banners.

For iOS, register your bundle identifier in the Apple Developer Portal and enable the Push Notifications capability. Next, generate an APNs Auth Key (`.p8` file) in your Apple Developer account and upload it to the Project Settings under the Cloud Messaging tab in the Firebase Console. Open the iOS project in Xcode, navigate to the target settings under "Signing & Capabilities", and add the following two capabilities:

1. Push Notifications
2. Background Modes (check "Remote notifications" and "Background fetch")

Failing to enable the "Remote notifications" background mode prevents the app from receiving data-only payloads when the application is suspended.

## Initializing and Managing Flutter Push Notifications FCM

Once the native environments are configured, add `firebase_core` and `firebase_messaging` to your project dependencies. To explore related foundational libraries, review our list of [25 Essential Flutter Packages](/blog/best-flutter-packages).

Push notification initialization should occur early in the app lifecycle, typically inside `main()` or in a high-level service class after `WidgetsFlutterBinding.ensureInitialized()`.

First, request user authorization. While Android permissions prior to API 33 are granted at installation, iOS and newer Android versions require explicit prompt dialogues:

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_messaging/firebase_messaging.dart';

Future<void> setupPushNotifications() async {
  await Firebase.initializeApp();
  FirebaseMessaging messaging = FirebaseMessaging.instance;

  NotificationSettings settings = await messaging.requestPermission(
    alert: true,
    announcement: false,
    badge: true,
    carPlay: false,
    criticalAlert: false,
    provisional: false,
    sound: true,
  );

  if (settings.authorizationStatus == AuthorizationStatus.authorized) {
    String? token = await messaging.getToken();
    if (token != null) {
      await saveTokenToDatabase(token);
    }
  }

  messaging.onTokenRefresh.listen((String newToken) {
    saveTokenToDatabase(newToken);
  });
}

Future<void> saveTokenToDatabase(String token) async {
  // Persist the registration token to your backend service
}
```

Registration tokens are dynamic. They can change when an app is restored on a new device, uninstalled and reinstalled, or when the user clears application data. Listening to `messaging.onTokenRefresh` ensures your backend always retains a valid endpoint for targeting the user. If your app includes user accounts, link the device token with the user profile as discussed in our [Flutter Firebase Authentication guide](/blog/flutter-firebase-authentication-guide).

## Handling Foreground, Background, and Terminated States

A mobile application exists in one of three states, and each state handles incoming FCM payloads differently:

1. Foreground: The application is open and actively rendered on screen.
2. Background: The application is minimized or the device is locked, but the process still resides in device memory.
3. Terminated: The operating system has killed the process, or the user manually swiped the app away.

By default, on both iOS and Android, receiving an FCM notification while the application is in the foreground does not produce a system tray notification banner. You must listen to the `FirebaseMessaging.onMessage` stream and decide whether to show an in-app banner or trigger a local alert via a local notifications package.

For background and terminated states, Firebase requires a standalone, top-level background handler decorated with `@pragma('vm:entry-point')`. This annotation informs the Dart compiler not to strip this function during tree-shaking, as it is invoked in an isolated background thread directly from native code.

```dart
@pragma('vm:entry-point')
Future<void> firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  await Firebase.initializeApp();
  // Execute lightweight tasks, such as caching data locally
}

void configureMessageHandlers() {
  // Background message execution
  FirebaseMessaging.onBackgroundMessage(firebaseMessagingBackgroundHandler);

  // Foreground message listener
  FirebaseMessaging.onMessage.listen((RemoteMessage message) {
    if (message.notification != null) {
      // Process alert or present custom notification UI
    }
  });

  // App opened from background state via notification click
  FirebaseMessaging.onMessageOpenedApp.listen((RemoteMessage message) {
    navigateToTargetScreen(message.data);
  });
}
```

To handle instances where the app was completely terminated and launched directly by a user tapping the notification, call `FirebaseMessaging.instance.getInitialMessage()`. This returns a `RemoteMessage` if a notification caused the launch, or `null` if the app was opened normally.

## Structuring Payloads and Routing User Navigation

FCM supports two payload types: notification messages and data messages.

Notification messages include predefined keys such as `title`, `body`, and `imageUrl`. The operating system handles display automatically when the app is in the background. Data messages contain custom key-value pairs inside a `data` map, giving your Flutter code full control over parsing and execution.

In production systems, combine both into a unified payload:

```json
{
  "message": {
    "token": "DEVICE_REGISTRATION_TOKEN",
    "notification": {
      "title": "New Order Received",
      "body": "Order #4829 has been processed."
    },
    "data": {
      "click_action": "FLUTTER_NOTIFICATION_CLICK",
      "route": "/orders",
      "order_id": "4829"
    }
  }
}
```

When handling navigation from a push notification, extract routing parameters from `message.data` and navigate predictably:

```dart
void navigateToTargetScreen(Map<String, dynamic> data) {
  final String? route = data['route'];
  final String? orderId = data['order_id'];

  if (route == '/orders' && orderId != null) {
    // Direct the app router or Navigator to the designated route
  }
}
```

Always validate that the payload contains required parameters before navigating, and verify whether the user is already authenticated before displaying sensitive screens.

## Key takeaways

- Implementing Flutter push notifications FCM requires dedicated native configuration, including Apple APNs keys for iOS and notification channels for Android.
- Always listen to `FirebaseMessaging.instance.onTokenRefresh` and store the token on your backend alongside user session data to maintain reliable targeting.
- Annotate background handlers with `@pragma('vm:entry-point')` so the Dart runtime preserves the isolate entry point when native systems wake the app.
- Inspect `getInitialMessage()` on app launch alongside `onMessageOpenedApp` to ensure push notifications correctly route users from both background and terminated states.

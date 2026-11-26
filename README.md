# Enliq Notifica for Android

Push notifications, an inbox and notification channels for Android apps, by Enliq. Works with Firebase Cloud Messaging and Huawei Push Kit.

The latest version is **3.4.2**. It needs Android 7.0 (API 24) or newer.

## Install

The SDK is served from this repository's Maven repository, with no token. Add it next to your other repositories:

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        exclusiveContent {
            forRepository { maven("https://loodos.github.io/enliq-notifica-android-sdk") }
            filter {
                includeModule("com.enliq", "notifica")
                includeModule("com.enliq", "core")
                includeModule("com.enliq", "analytics")
            }
        }
    }
}
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.enliq:notifica:3.4.2")
}
```

## Set up

Initialize the SDK in your `Application`:

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        NotificaSDK.initialize(
            NotificaConfig(
                application = this,
                apiKey = "YOUR_API_KEY",
                apiBaseUrl = "YOUR_API_BASE_URL",
                notificationSmallIcon = R.drawable.ic_notification,
                loggingEnabled = BuildConfig.DEBUG,
            )
        )
    }
}
```

Forward Notifica pushes and token changes from your messaging service:

```kotlin
class MyMessagingService : FirebaseMessagingService() {
    override fun onMessageReceived(message: RemoteMessage) {
        if (NotificaSDK.isNotificaPush(message)) {
            NotificaSDK.onPushMessageReceived(message)
        }
    }

    override fun onNewToken(token: String) {
        NotificaSDK.onNewToken(token)
    }
}
```

Your Enliq contact provides the API key and base URL.

## Moving from GitHub Packages

Replace the GitHub Packages repository and its `gpr.user` and `gpr.key` credentials with the `exclusiveContent` block above. The coordinates are the same.

## Upgrading to 3.4

- Inbox messages are identified by `InboxMessage.deliveryId`. `notificationKey` can be null now; use `deliveryId` wherever you read, mark or delete a message.
- `UserProfile.externalId` is a non-null `String`.

## Releases

Every version is listed under [Releases](https://github.com/loodos/enliq-notifica-android-sdk/releases).

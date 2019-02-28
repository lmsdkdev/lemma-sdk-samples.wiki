This document guides you to show video ads using Lemma video Ads SDK. Integrating the Lemma video Ads SDK into an app is the first step toward displaying video ads and earning revenue. Once you've integrated the SDK, you can proceed to code level integration.

## Prerequisites

* Use Android Studio version 3.2.0 or higher.
* Target Android API level 19 or higher
* Lemma ad unit URL (Contact lemma support team to get this)

## Integrating SDK

### Add permissions in your apps `AndroidManifest.xml` file.
```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

### Get SDK
Download SDK archive from [LINK](https://github.com/lmsdkdev/lemma-sdk-samples/raw/master/sampleapp/lemmavideosdk/lemmavideosdk.aar) & integrate this in your Android project.

### [Proceed to Ad integration](./Integrating-video-ad)
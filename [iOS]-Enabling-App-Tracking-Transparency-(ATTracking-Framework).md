With iOS 14.5, Apple introduced a new framework called App Tracking Transparency (ATT). This new framework replaces the previous LAT mechanism (Limit Ad Tracking), which allowed users to limit their unique identifier to be passed along for ad tracking. While the LAT was set globally in settings, the ATT is applied to every app and device. It works similarly to asking the user for the location or push notification permission.

More info on
- https://swiftsenpai.com/development/get-ready-apptrackingtransparency/
- https://medium.nextlevelswift.com/app-tracking-transparency-framework-in-swift-and-ios-14-5-45f73697174a


## Enable Tracking in settings.plist

Set `tracking_enabled` to true (1) in _settings.plist_ 

![imagen](https://user-images.githubusercontent.com/292738/122502276-531ed000-cfc4-11eb-93ee-3142282d6992.png)

This will show the ATTracking alert on App Start.

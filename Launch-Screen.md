In many apps there is an image that shows before everything else.
You can easily configure it in _Jasonette_.

## iOS

Look for the file `LaunchScreen.storyboard` inside your _Xcode_ project.

## Android

Look for the file `res/drawable/launch.xml` inside the _Android_ project.

If you want to disable this launch change 

`android:theme="@style/SplashTheme"` to `android:theme="@style/AppTheme"` inside `manifests/AndroidManifest.xml` (and debug manifest too).

- Default Content:

```xml
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android"
    android:opacity="opaque">
    <item android:drawable="@color/colorLaunchScreen"/>
    <item>
        <bitmap
            android:gravity="center"
            android:src="@mipmap/ic_launcher"/>
    </item>
</layer-list>
```

See `res/values/colors.xml` too for changing the background color.

```xml
    <color name="colorLaunchScreen">#FFFFFF</color>
```

- Reference: https://medium.com/android-news/launch-screen-in-android-the-right-way-aca7e8c31f52

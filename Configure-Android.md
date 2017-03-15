### AIR descriptor file

#### extensions
If you are targeting Android, add the two following extensions to the ANE descriptor as well and copy the files into your project's extensions folder (unless you know these libraries are included by some other extension):

```xml
<extensions>
    <extensionID>com.marpies.ane.googleplayservices.ads</extensionID>
    <extensionID>com.marpies.ane.googleplayservices.basement</extensionID>
</extensions>
```

You can also check [this repository](https://github.com/marpies/android-dependency-anes) for the latest version if we haven't the files ourselves yet.

#### manifestAdditions
Modify the `manifestAdditions` so that it contains the following permissions and meta data:

```xml
<android>
    <manifestAdditions>
        <![CDATA[
        <manifest android:installLocation="auto">
            <uses-permission android:name="android.permission.INTERNET" />
            <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

            <uses-sdk android:targetSdkVersion="23" />

            <application>

                <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />

            </application>

        </manifest>
        ]]>
    </manifestAdditions>
</android>
```

The Google Play Services ANEs are only necessary during packaging.

### Note

Including this and other extensions in your app increases the number of method references that must be stored in Android dex file. AIR currently supports a single dex file and since the number of such references is limited to a little over 65k, it is possible to exceed the limit by including several native extensions. This will prohibit you from building your app for Android, unless you reduce the number of features the app provides. Please, leave a vote in the report below to help adding multidex support to AIR SDK:

- [Bug 4190396 - Multidex support for Adobe AIR](https://bugbase.adobe.com/index.cfm?event=bug&id=4190396)

&nbsp;

[**NEXT &nbsp;→**](Configure-iOS)
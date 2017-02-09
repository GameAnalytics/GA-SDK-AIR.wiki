###AIR descriptor file

####extensions
If you are targeting Android, add the two following extensions to the ANE descriptor as well and copy the files into your project's extensions folder (unless you know these libraries are included by some other extension):

```xml
<extensions>
    <extensionID>com.marpies.ane.googleplayservices.ads</extensionID>
    <extensionID>com.marpies.ane.googleplayservices.basement</extensionID>
</extensions>
```

You can also check [this repository](https://github.com/marpies/android-dependency-anes) for the latest version if we haven't the files ourselves yet.

####manifestAdditions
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

<br><br>
[**NEXT &nbsp;→**](Configure iOS)
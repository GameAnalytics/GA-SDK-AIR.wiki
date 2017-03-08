To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-AIR/archive/master.zip)

Unzip the downloaded .zip and place the **.ane** file inside your project's extensions folder.

###Additions to AIR descriptor

Add the extension's ID to the `extensions` element.

```xml
<extensions>
    <extensionID>com.gameanalytics.sdk</extensionID>
</extensions>
```

> ℹ️ <br>
> Please note that the size of the .ane file is 40MB but that is because it includes architectures for both Android, iOS, Windows and Mac and the actual size of your app will increase by 40MB as it only takes the necessary architecture for the target platform you are building for. For example a simple Hello World iOS app is 7.4MB built with AIR SDK when it doesn't include the GameAnalytics SDK and the size is 7.6MB when built with GameAnalytics SDK, the same counts for the other platforms.

<br><br>
[**NEXT &nbsp;→**](Configure Android)
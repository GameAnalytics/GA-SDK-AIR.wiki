To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-AIR/archive/master.zip)

Unzip the downloaded .zip and place the **.ane** file inside your project's extensions folder.

### Additions to AIR descriptor

Add the extension's ID to the `extensions` element.

```xml
<extensions>
    <extensionID>com.gameanalytics.sdk</extensionID>
</extensions>
```

### Size considerations

The size of the .ane file is around 40MB and includes architectures for many platforms (Android, iOS, Windows and Mac).  

The size of your app **will *not* increase by 40MB**, as compiling  will use only the necessary architecture for the target platform you are building for.

#### Example
A simple Hello World iOS app is **7.40MB** built with the AIR SDK (without GameAnalytics).  
When adding GameAnalytics the size is **7.57MB**.

The addition is **157KB** and the same behaviour is relevant on other platforms supported.

 &nbsp;

[**NEXT &nbsp;→**](Configure-Android)
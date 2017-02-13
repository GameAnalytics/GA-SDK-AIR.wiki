Call this method to initialize using the **game key** and **secret key** for your game. 

``` actionscript
GameAnalytics.config
    .setGameKeyAndroid("[android_game_key]")
    .setGameSecretAndroid("[android_secret_key]")
    .setGameKeyiOS("[ios_game_key]")
    .setGameSecretiOS("[ios_secret_key]")
    .setGameKeyMac("[mac_game_key]")
    .setGameSecretMac("[mac_secret_key]")
    .setGameKeyWindows("[windows_game_key]")
    .setGameSecretWindows("[windows_secret_key]");

// Initialize
if(GameAnalytics.init())
{
    // SDK has been initialized correctly now
}
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
Below is a common example of the code placed in the **GameInit** method.

``` actionscript  
import com.gameanalytics.sdk.ane.*;

package my.package
{
    public class MyClass
    {
        public function MyClass()
        {
            // ... other code from your project ...

            GameAnalytics.setEnabledInfoLog(true);
            GameAnalytics.setEnabledVerboseLog(true);
    
            GameAnalytics.config
                .setBuildAndroid("0.1.0")
                .setBuildiOS("0.1.0")
                .setBuildMac("0.1.0")
                .setBuildWindows("0.1.0")
                .setResourceCurrencies(new <String>["gems", "coins"])
                .setResourceItemTypes(new <String>["boost", "lives"])
                .setCustomDimensions01(new <String>["ninja", "samurai"])
                .setCustomDimensions02(new <String>["whale", "dolphin"])
                .setCustomDimensions03(new <String>["horde", "alliance"])
                .setGameKeyAndroid("[android_game_key]")
                .setGameSecretAndroid("[android_secret_key]")
                .setGameKeyiOS("[ios_game_key]")
                .setGameSecretiOS("[ios_secret_key]")
                .setGameKeyMac("[mac_game_key]")
                .setGameSecretMac("[mac_secret_key]")
                .setGameKeyWindows("[windows_game_key]")
                .setGameSecretWindows("[windows_secret_key]");
    
            if(GameAnalytics.init())
            {
                // SDK has been initialized now and you can send events now
            }
    }
}
```

<br><br>
[**NEXT &nbsp;→**](About Events)
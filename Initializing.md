Call this method to initialize using the **game key** and **secret key** for your game. 

``` actionscript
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
                .setResourceCurrencies(new <String>["gems", "coins"])
                .setResourceItemTypes(new <String>["boost", "lives"])
                .setCustomDimensions01(new <String>["ninja", "samurai"])
                .setCustomDimensions02(new <String>["whale", "dolphin"])
                .setCustomDimensions03(new <String>["horde", "alliance"])
    
            if(GameAnalytics.init())
            {
                // SDK has been initialized now and you can send events now
            }
    }
}
```

<br><br>
[**NEXT &nbsp;→**](About Events)
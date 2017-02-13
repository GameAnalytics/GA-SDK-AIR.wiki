Almost every piece of this code is run using a dedicated low-priority serial thread queue to avoid UI lag or sudden performance spikes.

The queue will execute each task sequentially. If the SDK add several tasks to the queue then each will be executed in turn. A task could be adding an event or submitting all queued events.

Consider this example with 3 calls.

``` actionscript
// Configure build version
GameAnalytics.config
    .setBuildAndroid("0.1.0")
    .setBuildiOS("0.1.0")
    .setBuildMac("0.1.0")
    .setBuildWindows("0.1.0")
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
    // Add Design event
    GameAnalytics.addDesignEvent("Some:Event");
}
``` 

The configureBuild is required to be called **before initialize** is completely finished. The design event call is required **after initialize** is finished. The queuing will make sure that each task is completely finished before proceeding to the next one.


<br><br>
[**NEXT &nbsp;→**](There is more!)

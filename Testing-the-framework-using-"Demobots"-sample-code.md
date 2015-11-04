[DemoBots](https://developer.apple.com/library/prerelease/ios/samplecode/DemoBots/Introduction/Intro.html) is an Apple sample code project that includes a GCController-based implementation of support for hardware controllers, including the Apple TV remote.  

Modifying DemoBots to use the VirtualGameController framework involves a small number of easy and straightforward steps, and will give you a sense of how easy it is to use with an existing game, as well as how easy it can be to revert to GCController.

The steps are as follows:

* Perform a global search and replace in the DemoBots project, replacing "GCC" with "VgcC", which functions to update all GCController class references to the VirtualGameController VgcController class. Important note, however: Do not update the type references for handlers because VirtualGameController uses the GCController version of those.  Specifically, "GCControllerButtonValueChangedHandler" and "GCControllerDirectionPadValueChangedHandler" should NOT be modified.

* It is recommended that you utilize the VirtualGameController frameworks rather than using source code.  
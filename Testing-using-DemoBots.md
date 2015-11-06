Here are the steps for getting VirtualGameController up and running in DemoBots.

1. Download DemoBots: https://developer.apple.com/library/prerelease/ios/samplecode/DemoBots/Introduction/Intro.html

1. Perform a case-sensitive global search/replace from "GCController" to "VGCController", with these two exceptions:
`GCControllerDirectionPadValueChangedHandler`
`GCControllerButtonValueChangedHandler`

1. Add the following import statement each place where "import GameController" appears:

    ````swift 
    import GameController
    ````
    becomes
    ````swift
    import GameController
    import VirtualGameController
    ````

1. For each platform you wish to try using DemoBots on (iOS, OS X, tvOS), add the _platform-specific_ VirtualGameController framework file from the VirtualGameController framework projects to the DemoBots project, being careful when you add them to select the correct target (iOS, OS X or tvOS). You'll find the framework files within each Framework Project under Products - use "Show in Finder" to get to the file you need to add to DemoBots.  

    Make sure to add the framework to the Embedded Binaries section on the General tab for each target.

1. Add a framework import statement to GameViewController.swift for each platform:
    ````swift
    import VirtualGameController
    ````

1. Add the following line to the viewDidLoad method of GameViewController.swift for each platform:
    ````swift
    VgcManager.startAs(.Central, appIdentifier: "")
    ````

1. Use one of the "Peripheral" sample projects as your game controller!

    Note one limitation is that when using the Apple TV version, you must use the Remote to start the game because of issues related to how *DemoBots* implements [this functionality](https://developer.apple.com/library/prerelease/ios/documentation/ServicesDiscovery/Conceptual/GameControllerPG/ControllingInputontvOS/ControllingInputontvOS.html#//apple_ref/doc/uid/TP40013276-CH7-DontLinkElementID_13) (see the last paragraph on that page).
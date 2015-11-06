Here are the steps for getting VirtualGameController up and running in DemoBots.

1. Download DemoBots: https://developer.apple.com/library/prerelease/ios/samplecode/DemoBots/Introduction/Intro.html
2. Perform a case-sensitive global search/replace from "GCController" to "VGCController", with these two exceptions:
* GCControllerDirectionPadValueChangedHandler
* GCControllerButtonValueChangedHandler
3. Do another global search/replace changing "import GameController" to "import VirtualGameController"
4. For each platform you wish to try using DemoBots on (iOS, OS X, tvOS), add the platform-specific VirtualGameController framework file from the VirtualGameController framework projects to the DemoBots project, being careful when you add them to select the correct target (iOS, OS X or tvOS). You'll find the framework files within each Framework Project under Products - use "Show in Finder" to get to the file you need to add to DemoBots.  
5. Add copies of these two files to all three targets:
VgcCustomElements.swift
VgcCustomMappings.swift
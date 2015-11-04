The VirtualGameController framework is fundamentally a wrapper around GCController, allowing it to be integrated easily into existing games and providing the ability to easily revert to GCController, as long as no extended functionality is used.  

* Easy to implement in existing games that use GCController
* Support for all platforms, including iOS, OS X, tvOS, and watchOS
* Easy-to-create software-based controllers that utilize the GCController (MFi) profiles
* Easy-to-implement 3d-touch capability on software-based controllers
* Controller forwarding, enabling hardware controller activity to pass through an iOS device (a "Bridge").  This supports a number of use-cases, including enhancing hardware controllers with accelerometer-based functionality, support for watchOS (paired iPhone is in the Bridge role), support for iCade controller use with Apple TV
* Support for iCade controllers (activity on the controller is mapped through the GCController interface)
* Exceed the Apple-set limits on the number of controllers supported by Apple TV (no limit)
* Element mapping is supported for both hardware and software controllers
* Support for the creation of custom elements
* Add significant value to inexpensive form-fitting controllers (like the Logitech Powershell) through controller forwarding
* Wifi-based communication with fall-back to Bluetooth
* Support for snapshots with all implements using the Apple-defined archive structure
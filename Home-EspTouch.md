When using techniques like espTouch / smartconfig to send wifi credentials to our listening end device, we will end up in using one of the Espressiv libs out there. Since I recently stumbled across issues when trying to find a decent solution with this, I forked the most stable repo I could find by that time and decided to modify it with the help of @engrin. It's still in development, but serves additional functionalities already, especially when using it with ionic projects (tested with vue).

In case you are developing for iOS you have to check your entitlements, to have:

`<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.developer.networking.networkextension</key>
	<array/>
	<key>com.apple.developer.networking.wifi-info</key>
	<true/>
	<key>com.apple.external-accessory.wireless-configuration</key>
	<true/>
</dict>
</plist>`

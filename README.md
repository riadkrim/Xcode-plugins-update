# Xcode-plugins-update
Shell script that adds the current Xcode UUID to plugins


Every new release of Xcode is tagged with a new DVTPlugInCompatibilityUUID.
And every Xcode plugin has its DVTPlugInCompatibilityUUIDs table, indicating that the plugin is only available with Xcode version that matches UUIDs of the table.

So every time Apple releases a new version of Xcode, plugins are disabled because they do not match, and we need to wait for plugin authors to make sure its compatible and update their plugin Compatibility table.

If you want to make them work again without waiting for the author to update, give this script a try.

**Note:** Xcode 8 introduced [Source Editor Extensions](https://developer.apple.com/library/archive/releasenotes/DeveloperTools/RN-Xcode/Chapters/Introduction.html#//apple_ref/doc/uid/TP40001051-CH1-SW142), the official way to add editor commands.  
Newer versions may refuse to load a plugin even when its UUID is listed.


## Requirements

The script needs a copy of Xcode installed from the Mac App Store.


## Usage

Make sure the script is executable. If not you can run the following command to make it executable (you need to be in the same folder).
``` bash
chmod +x xcode_plugins_update.sh
```

Then just run the script
``` bash
./xcode_plugins_update.sh
```

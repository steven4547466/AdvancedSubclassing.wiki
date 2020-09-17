If you used this plugin before Pre017 and want to update past it, you should realize that the config went under heavy changes. In Pre016 and below, all classes were configured in the same config file for the server. Now in Pre017+, all classes have their own file in a folder specific to the server or globally. Because I realize the pain it'd be to migrate classes, I made a tool do do it for you. 

First, **BACK UP YOUR CONFIG FILE!!!! Pre017 will remove all classes from your config file and they are unrecoverable.** And you need a backup anyways to convert.

After you have a backup, run Pre017 on the server at least once. In your `EXILED/Configs` folder you'll see a new folder called `Subclasses` and within it 2 more folders. One called `global` and the other is the port of the server you ran the plugin on.

After you do this, go to http://subclassporting.glitch.me/ (it may take a while to load because of how glitch works) and upload your config file, all you really need to upload is the `Subclasses:` part, but the whole thing works too. And it will give you a `.zip` file of all your classes converted to the new format.

Extract the classes into the folder of your choice, global classes are shared across all servers, the port folder is specific to servers on that port. Make sure it's not in a folder itself, all the items should be in `global` or `port number` folders, not in a subdirectory.

Because of this new system, you can reload classes on the fly without any server restarts. Just type in your RA console `rsc` and your classes will be reloaded for next time someone gets a class.
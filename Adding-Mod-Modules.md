**As of version 1.2, custom modules can be added while in game using CBG's settings GUI.**

ClampsBeGone allows players to add modules for other mods to its checklist, so that any clamp that has a custom LaunchClamp module can also be removed upon launching your vessel.

You will need to have launched the game at least once since installing ClampsBeGone (1.1 or later) in order for the config file to be present.

The config file can be found within the mod's install directory, `GameData/iPeer/ClampsBeGone/ClampsBeGone.cfg`. Open this file with your favourite flavour of text editor. You will notice that this file has a line that begins with `ModModuleNames`, this is where you can add custom modules. By default, this line will be `ModModuleNames = iPeerNonStockLaunchClampTester,ExtendingLaunchClamp`. Each module should be separated by a comma (,). For example, if a mod adds a module that is called `SuperAwesomeLaunchClampModule`, this line would become `ModModuleNames = iPeerNonStockLaunchClampTester,ExtendingLaunchClamp,SuperAwesomeLaunchClampModule`. After you make your changes, save the file and restart the game if it's running.

Finding which module a part uses requires digging through said part's .cfg file or by digging through Module Manager patches, it can be quite tedious, but worth it in the long run. If you find any other launch clamp modules out there that aren't stock, let me know so I can add them to ClampsBeGone's default module list!

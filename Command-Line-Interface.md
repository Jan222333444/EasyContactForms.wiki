Since [version 1.1.0-gamma](https://github.com/Jan222333444/EasyContactForms/releases/tag/v1.1.0-gamma) there is a command line interface.
It supports basic commands like reloading the application context of the server and to reload all plugins. It also supports, that plugins can define its own commands.

## Supported commands
|command|supported since|      description        |
|-------|---------------|-------------------------|
| stop  | v1.1.0-gamma  | stops server immediately|
|reloadplugins| v1.1.0-gamma | loads all plugins from directory |
|reloadspring| v1.1.0-gamma | restart spring application |
|reloads| v1.1.0-gamma | executes reloadplugins and reloadspring |
|shutdown| v1.1.0-gamma | executes stop after 10 seconds |
|shutdown now | v1.1.0-gamma | alias for stop |
|shutdown \<seconds\> | v1.1.0-gamma | shutdown after x seconds |

## Add a command via plugin
To add a command implement the `onCommand` method of the plugin interface.
Return `true` if the plugin could process the command (no matter if everything went ok or not) otherwise return `false`.
To control when the `onCommand` is executed change the priority of the plugin in the interface between `PluginPriority.LOWEST` and `PluginPriority.HIGHEST`.

|Priorities|
|----------|
|`PluginPriority.LOWEST`|
|`PluginPriority.LOW`|
|`PluginPriority.MIDDLE`|
|`PluginPriority.HIGH`|
|`PluginPriority.HIGHEST`|
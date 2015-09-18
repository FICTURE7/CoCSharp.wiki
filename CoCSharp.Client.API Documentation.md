# Introduction
We are trying to make the plugin API intuitive and easy to use. Help to improve it by giving feedbacks,
it can't really do much at the moment. :]

The base class is the [Plugin](https://github.com/FICTURE7/CoCSharp/wiki/CoCSharp.Client.API-Documentation#plugin) class.

## Plugin
### Description
The base class that every plugin should inherit from.

### Properties
| Name        | Type       | Description                         |
|:------------|:-----------|:------------------------------------|
| Client      | ICoCClient | Gets the main client class.         |
| Name        | string     | Gets the name of the plugin.        |
| Description | string     | Gets the description of the plugin. |
| Author      | string     | Gets the author(s) of the plugin.   |

### Methods
| Modifier | Name      | Description                         |
|:---------|:----------|:------------------------------------|
| abstract | OnUpdate  | Called every 100ms.                 |
| abstract | OnEnable  | Called when the plugin is enabled.  |
| abstract | OnDisable | Called when the plugin is disabled. |
| abstract | OnLoad    | Called when the plugin is loaded.   |
| abstract | OnUnload  | Called when the plugin is unloaded. |

### Note
A `PluginException` will be raised if you access the `Client` property beofore `OnLoad` method was called.
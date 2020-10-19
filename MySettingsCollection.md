```cs
namespace Oiski.SQL.DatabaseTool
```
```cs
public sealed class MySettingsCollection
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | string | Name | The name of the setting. This is used as the file name when saving the state of the [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) as well as when loading a previous state from file.
public | List<[MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting)> | Settings | The collection of [MySettings](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting)

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | bool | AddSetting(string, string) | This will initialize and store a new instance of the [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) type in the collection. The first parsed `string` is a **unique** identifier for the setting. (_The `value` my not be used by another setting wihtin this collection_). The second parsed `string` is the actual `value` of the setting. Will return `false` if the value of **unique** identifier was found as the identifier for another  [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) in the collection.
public | bool | AddSetting([MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting)) | Returns `false` if the `value` of parsed [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) already exists in the collection.
public | bool | RemoveSetting(string) | This will locate and remove the [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) `object` from this collection where the identifier matches the `value` of parsed `string` `value`. Returns `false` if the collection holds no instance that matches the specified `value` of parsed `string`
public | bool | RemoveSetting([MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting)) | Returns `false` if the collection holds no instance that matches the specified parsed `string`
public | void | Save(string) | Saves the current state of the [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) into a file (.xml) at the specified path target location. The full path where the [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) should save its state. (_This must be passed without the file name and extenstion_)
public | bool | Load(string) | Loads a former state of a [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) from a file (.xml) at the specified path target location and overrides this collection. The full path where the [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) should load the state. (_This must be passed without the file name and extension_). Returns `true` if the state of the [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) could be read from the file (.xml) at the specified path target location
public | [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) | MySettingsCollection() | Initializes a new instance of type [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) with its `defaul` `values`
public | [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) | MySettingsCollection(string) | This will initialize a new [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection) where the name of the collection is set

### Code Example
Coming Soon...
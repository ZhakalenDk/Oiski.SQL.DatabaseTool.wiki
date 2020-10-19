```cs
namespace Oiski.SQL.DatabaseTool
```
```cs
public class MySetting
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | string | Name | This is treated as a **unique** key by the [MySettingsCollection](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySettingsCollection)
public | string | Value | This is the actual setting

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | bool | IsEmpty() | This will check the `Name` for a `null` or empty value. **Do not use this to check for `null` on an [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) instance**. Will return `true` if the `Name` was `null` or `empty`
public | [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) | MySetting() | Initialize a new instance of type [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) with its `default` `values`. **Note:** A [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) with `default` `value` is consideret `empty`
public | [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) | MySetting(string, string) | This will initialize a new instance of the [MySetting](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/MySetting) type where the `Name` and the `Value` of the setting is set

### Code Example
Coming Soon...
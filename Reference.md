# JsonFile static class
## Methods
- void [Save](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonFile.cs#L10)<T>
 (string fileName, T object, [ Action<JsonSerializerSettings> updateSettings ])
- Task [SaveAsync](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonFile.cs#L30)<T>
 (string fileName, T object, [ Action<JsonSerializerSettings> updateSettings ])
- T [LoadOrCreate](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonFile.cs#L50)
 (string fileName)
- T [Load](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonFile.cs#L57)
 (string fileName, [ Func<T> ifNotExists ])
- Task<T> [LoadOrCreateAsync](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonFile.cs#L77)
 (string fileName)
- Task<T> [LoadAsync](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonFile.cs#L84)
 (string fileName, [ Func<T> ifNotExists ])

# SettingsBase
# Properties
- String [Filename](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/SettingsBase.cs#L12)
# Methods
- T [Load](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/SettingsBase.cs#L24)
 ()
- void [Save](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/SettingsBase.cs#L38)
 ([ Action<JsonSerializerSettings> updateSettings ])

# JsonSettingsBase
This is kind of deprecated. Use `SettingsBase` instead.
## Properties
- [Scope](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L8) [Scope](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L20)
- String [CompanyName](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L25)
- String [ProductName](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L30)
- String [Filename](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L35)
## Methods
- T [Load](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L37)
 ()
- string [GetFullPath](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L50)
 ()
- void [Save](https://github.com/adamosoftware/JsonSettings/blob/master/JsonSettings.Library/JsonSettingsBase.cs#L66)
 ([ Action<JsonSerializerSettings> updateSettings ])

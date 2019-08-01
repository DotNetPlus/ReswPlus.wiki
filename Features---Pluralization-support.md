ReswPlus can generate methods to easily access your pluralized strings. Simply right-click on your resw file, select `ReswPlus` > `Generate strongly typed class with pluralization`, the nuget package `ReswPlusLib` will be automatically added to your project and generate all the functions necessary to manage your localization.

**Example:**

The resources:

| Key               | Value            | Comment           |
|-------------------|------------------|-------------------|
| MinutesLeft_One   | {0} minute left  | #Format[Q] |
| MinutesLeft_Other | {0} minutes left |                   |

Will automatically generate the following code:

```csharp
#region MinutesLeft
/// <summary>
///   Get the pluralized version of the string similar to: {0} minute left
/// </summary>
public static string MinutesLeft(double number)
{
	return ReswPlusLib.ResourceLoaderExtension.GetPlural(_resourceLoader, "MinutesLeft", number);
}
/// <summary>
///   Format the string similar to: {0} minute left
/// </summary>
public static string MinutesLeft_Format(double pluralCount)
{
	return string.Format(MinutesLeft(pluralCount), pluralCount);
}
#endregion
```

ReswPlus will then automatically select one of the string based on the number passed as a parameter. While English has only 2 plural forms, some languages have up to 5 different forms, 196 different languages are supported by this library.

When used with string formatting (like the previous example), you can specify the parameter you want ReswPlus to use to select the correct plural form. Use the type `Q`/`Qd` if you want to pass a double, `Qi` if you want to use an integer, etc... 

Pluralization can be used in combination with string formatting.

**Example:**

| Key              | Value                          | Comment                                 |
|------------------|--------------------------------|-----------------------------------------|
| FileShared_One   | {0} shared {1} photo from {2}  | #Format[s(username), Q, s(city)] |
| FileShared_Other | {0} shared {1} photos from {2} |                                         |

Will generate:

```csharp
#region FileShared
/// <summary>
///   Get the pluralized version of the string similar to: {0} shared {1} photos from {2}
/// </summary>
public static string FileShared(double number)
{
	return ReswPlusLib.ResourceLoaderExtension.GetPlural(_resourceLoader, "FileShared", number);
}
/// <summary>
///   Format the string similar to: {0} shared {1} photos from {2}
/// </summary>
public static string FileShared_Format(string username, double paramDouble2, string city)
{
	return string.Format(FileShared(paramDouble2), username, paramDouble2, city);
}
#endregion
```
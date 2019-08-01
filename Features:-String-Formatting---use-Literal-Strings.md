When using String Formatting, you can replace one or many parameters by one a literal string. ReswPlus will automatically insert it in your template string.

| Key                   | Value               | Comment                |
|-----------------------|---------------------|----------------------|
| DownloadOurApp | Download our apps in {0}  | **#Format["Microsoft Store"]** |

will generate the following code:
```csharp
public static string DownloadOurApp
{
    get
    {
        return string.Format(_resourceLoader.GetString("DownloadOurApp"), "Microsoft Store");
    }
}
```

## Example
**XAML:**
```xaml
<TextBlock Text="{x:Bind strings:Resources.DownloadOurApp}" />
```

**Result:**

`Download our apps in Microsoft Store`

# Use Literal Strings + Parameters

You can use literal strings in addition to parameters for string formatting.

| Key                   | Value               | Comment                |
|-----------------------|---------------------|----------------------|
| DonateToOurAssociation | Hey {1}, donate {2:C2} to {0}!   | **#Format["WWWF", String username, Int amount]** |

will generate the following code:
```csharp
public static string DonateToAssociation(string username, int amount)
{
    return string.Format(_resourceLoader.GetString("DonateToAssociation"), "WWF", username, amount);
}
```

**Usage**
```xaml
<TextBox
    x:Name="YourNameTextBox"
    Header="Enter your name"
    Text="Joe" />
<Slider
    x:Name="AmountSlider"
    Header="Amount"
    Maximum="127"
    Minimum="0"
    Value="35" />
<TextBlock
    Margin="0,12,0,0"
    FontWeight="Bold"
    Text="{x:Bind strings:Resources.DonateToAssociation(YourNameTextBox.Text, (x:Int32)AmountSlider.Value), Mode=OneWay}" />
```

**Result:**

<img src="https://user-images.githubusercontent.com/1226538/62277132-5a518a80-b3fa-11e9-9751-c7e721f0bbad.png" height="160" />


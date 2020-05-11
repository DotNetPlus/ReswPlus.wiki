By default, resw files do not support text emphasis, which makes it more difficult to localize strings using the font style (bold, italic, underline, strike, etc.).

ReswPlus tries to solve this problem, allowing you to use HTML tags to format your strings and apply the style you want to a full string or only a part of it. This feature was created with performance in mind, to ensure that your user interface remains fluid and highly responsive, using <TextBlock/> instead of <WebView /> or <RichTextBlock/> XAML controls.

## Supported tags

| Emphasis | Tags               | Options            |
|-------------------|-------------------|------------------|
| Bold | b, strong | **weight:** <br/>- thin, 100<br/>- extralight, 200<br/>- light, 300<br/>- semilight, 350<br/>- normal, 400<br/>- medium, 500<br/>- semibold, 600<br/>- bold, 700<br/>- extrabold, 800<br/>- black, 900<br/>- extrablack, 950|
| Italic| i, em, cite, dfn|  |
| Underline | u |  |
| Strike | s, strike, del |  |
| Font | font | **color:**<br/>- RGB<br/>- ARGB<br />- Color names<br/>**face**:<br/>- font family name|
| Console text | tt |  |
| Superscript text | sup |  |
| Subscript text  | sub |  |
| Line break | br |  |
| Hyperlink | a | **href** |



### Example

**Resw:**

| Key               | Value            | Comment           |
|-------------------|------------------|-------------------|
| PleaseInstallNetFramework | Please &lt;b&gt;Install &lt;i&gt;.Net Framework 4.6&lt;/i&gt;&lt;/b&gt; first.  |   |
| UseDesktopBridge| Use &lt;strike&gt;Centennial&lt;/strike&gt; Desktop Bridge to convert your app  |   |

**Usage:**

```xaml
<TextBlock reswplus:TextBlock.HtmlText="{x:Bind strings:Resources.PleaseInstallNetFramework}" />
<TextBlock reswplus:TextBlock.HtmlText="{x:Bind strings:Resources.UseDesktopBridge}" />
```

**Result:**

![image](https://user-images.githubusercontent.com/1226538/71437370-3d1da100-26a6-11ea-93d1-2ab20a4527d8.png)

You can also combine all the other ReswPlus features with HTML tags, like string formatting, parameters, etc...

**Resw:**

| Key               | Value            | Comment           |
|-------------------|------------------|-------------------|
| HelloUsername | Hello &lt;b&gt;{0}&lt;/b&gt;, have a good {1}?  |  #Format[String username, WEEKDAY] |
| SendDocumentToUser | Send &lt;i&gt;{0}&lt;/i&gt; to &lt;b&gt;{1}&lt;/b&gt;.  |  #Format[String filename, String username] |

**Usage:**

```xaml
<TextBlock reswplus:TextBlock.HtmlText="{x:Bind strings:Resources.SendDocumentToUser(DocumentNameTextBox.Text, UsernameTextBox.Text), Mode=OneWay}" />
<TextBlock reswplus:TextBlock.HtmlText="{x:Bind strings:Resources.HelloUsername(UsernameTextBox.Text)}" />
```

**Result:**

![image](https://user-images.githubusercontent.com/1226538/71437592-44917a00-26a7-11ea-81a5-4b4bdfff5a46.png)


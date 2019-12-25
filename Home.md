# 📦 Guide
⚡ [How to install ReswPlus](./How-to-install-ReswPlus) - Learn how to install ReswPlus for Visual Studio 2017 and 2019<br>
⚡ [Use ReswPlus in your project](./Use-ReswPlus-in-my-project) - Learn how to use ReswPlus in your projects

# 🔧 Features
### Strongly Typed class generator
_ReswPlus can generate a class exposing all strings from your .resw files as strongly typed static properties, providing a compile-time-safe way to access those strings XAML-side or code-side._

🗨 [How to generate a strongly typed class](./Features:-Strongly-typed-properties)
### Pluralization
_ReswPlus can add support of pluralization and plural forms to your localization strings. Plural forms of 196 languages are currently supported by ReswPlus._

🗨 [How to add pluralization](./Features:-Pluralization-support)<br>
⚙️ [Support Empty States](./Features:-Pluralization---Empty-states)<br>
⚙️ [Languages supported](./Languages-supported-for-pluralization)
### String Formatting
_To simplify your ViewModels and Views, ReswPlus can directly manage the formatting of your localization and generate strongly typed methods to format your strings._

🗨 [How to use String Formatting](./Features:-String-Formatting)<br>
⚙️ [Named parameters](./Features:-Named-parameters-for-String-Formatting)<br>
⚙️ [Use String References](./Features:-String-References-in-String-Formatting)<br>
⚙️ [Use Literal Strings](./Features:-Literal-Strings-in-String-Formatting)<br>
⚙️ [Use Macros](./Features:-Macros-in-String-Formatting)

### Emphasis using HTML Formatting
_Unlike Android localization files, resw files don't support emphasis (bold, italic, underline, hyperlink...). To address this lack, ReswPlus improves resw files and add support of emphasis using HTML tags (similar to Android)._ 

🗨 [How to use HTML formatting](https://github.com/reswplus/ReswPlus/wiki/Features:-HTML-Formatting)

### Variants
_ReswPlus can support many variants/versions of the same string and allow you to display the one you want based on criteria (variants to support genders, different messages depend on some criteria...)_

🗨 [How to use Variants](./Features:-Variants)

### .Net String formatting for C++ projects
_String formatting in C++ is quite different and more complicated than in C#/VB.Net. ReswPlus provides a way to use the same string templates as you use in .Net (via `String.Format`) but in your C++ project, making your resource files shareable with .Net libraries and simplifying your code._

🗨 [Use .Net String Formatting](./Features:-.Net-String-Formatting-for-Cpp)

# 💻 Command-line tool
_In addition to all the features to enrich resw files, ReswPlus also provides a command-line tools providing many features._

🗨 [Features available](https://github.com/DotNetPlus/ReswPlus/wiki/ReswPlusCmd)

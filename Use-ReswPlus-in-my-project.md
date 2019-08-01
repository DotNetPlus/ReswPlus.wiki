Right-click on the .resw file corresponding to the default language of your application (commonly `/Strings/en/Resources.resw` or `/Strings/en-us/Resources.resw`) and select the menu ReswPlus.


In the submenu, select:
- `Generate only accessors`: generate stronged typed generation accessors + custom markup
- `Generate advanced class`: all the above + string formatting, pluralization (including empty state), support of variants, string formatting...
<img src="https://user-images.githubusercontent.com/1226538/61084395-bc623580-a3e2-11e9-9836-eee8f0ea57c6.png" height="120" />

ReswPlus will then automatically generate a class associated to your Resource file:

<img src="https://user-images.githubusercontent.com/1226538/56481455-f111c100-6473-11e9-8c04-f512a6136fd2.png" height="120" />
<img src="https://user-images.githubusercontent.com/1226538/61084551-077c4880-a3e3-11e9-8e50-18ac0685d665.png" height="120" />

# C# support

ReswPlus will generate a `.cs` file associated to the .resw. 

You will not need to use the context menu afterwards, all the changes you make will automatically be taken into account when you modify the resource file after saving.

# C++/CX support

ReswPlus will generate a `.h` and a `.cpp` file associated to the .resw.

With C++ project, ReswPlus won't automatically detect that the resw file had changed, you will need to use the context menu again to take into account the future modifications.

# C++/WinRT support

ReswPlus will generate automatically a `.h`, `.cpp` and a `idl` file associated to the .resw.

With C++ project, ReswPlus won't automatically detect that the resw file had changed, you will need to use the context menu again to take into account the future modifications.

# VB.Net support

ReswPlus will generate automatically a `.vb` file associated to the .resw.

You will not need to use the context menu afterwards, all the changes you make will automatically be taken into account when you modify the resource file after saving.


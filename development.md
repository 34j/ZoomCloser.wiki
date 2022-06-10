# Development
## Collecting Licenses
We should make sure that all license text is included in the released app. [tomchavakis/nuget-license](https://github.com/tomchavakis/nuget-license)
1. Open PowerShell
2. `dotnet tool install --global dotnet-project-licenses`
3. `dotnet-project-licenses -i ZoomCloser -u -m`
4. Fill blanks of licenses.md
5. Copy it when you build the project.

## Translating Readme
1. Edit readme.ja.md since the project author speaks Japanese.
2. readme.yml will do the following when you `git push origin main`:

    1. Copy it to readme.md
    2. Use [dephraiim/translate-readme](https://github.com/dephraiim/translate-readme) to translate readme.md into English, write it down to readme.en.md.
    3. Copy translated readme.en.md to readme.md

## ILMerge
- This project uses [ScreenRecorderLib](https://github.com/sskodje/ScreenRecorderLib), which has unsafe codes. Therefore, we need to use /zeroPeKind option to merge the library.

    The follwing is what the [MSBuild.ILMerge.Task](https://www.nuget.org/packages/MSBuild.ILMerge.Task) document say, but it doesn't work and throws "Object reference not to set..." error. [Google serach](https://www.google.com/search?q=%22MSBuild.ILMerge.Task%22+%22object+reference+not%22)

    1. Install [MSBuild.ILMerge.Task](https://www.nuget.org/packages/MSBuild.ILMerge.Task).
    2. Copy %userprofile%/.nuget/packages/msbuild.ilmerge.task/2.0.0-pre501/content/ILMerge.props to ./ZoomCloser
    3. Replace `<ILMergeAllowZeroPeKind></ILMergeAllowZeroPeKind>` with `<ILMergeAllowZeroPeKind>True</ILMergeAllowZeroPeKind>`

- This is not working either.

    1. Add %userprofile%\.nuget\packages\ilmerge\3.0.41\tools\net452 to %PATH%
    2. `ilmerge ZoomCloser.exe *.dll /zeroPeKind /out:Merged.exe`
    3. `Could not load assembly from the location '...ZoomCloser.exe'`

## Binding
- [Bindables.Fody](https://github.com/notanaverageman/Bindables) for DependencyProperty.
- [PropertyChanged.Fody](https://github.com/Fody/PropertyChanged) for INotifyPropertyChanged.
- [Commander.Fody](https://github.com/DamianReeves/Commander.Fody) is no longer maintained...and there seems to be no replacement. [Github search](https://github.com/search?q=icommand+fody). [Singulink.WPF.Data.MethodBinding](https://github.com/Singulink/Singulink.WPF.Data.MethodBinding) or [MvvmCross.Plugin.MethodBinding](https://github.com/MvvmCross/MvvmCross/tree/develop/MvvmCross.Plugins/MethodBinding) (Note: This package is Ms-PL licensed) is the easyest way but this project was originally using .NET Framework and therefore is using DelegateCommand.

## UI
Using [`MahApps.Metro`](https://github.com/MahApps/MahApps.Metro) and [`MetroRadiance.Fork`](https://github.com/nishy2000/MetroRadiance.Fork).
First adopt `Mahapps.Metro` `ResourceDictionary` then adopt `MetroRadiance.Fork` `ResourceDictionary`, so that for `MahApps`' original controls their `ResourceDictionary` will be adopted and for common controls `MetroRadiance.Fork`'s.


## NotifyIcon
Using [Hardcodet.NotifyIcon.Wpf](https://github.com/hardcodet/wpf-notifyicon).

## Dependency Injection

| Simple→                | →                    | →Sophisticated                   |               |
| ---             | ---                 | ---                             | ---           |
| `Poor Man's DI` |                     | `Convention over Configuration` | Valuable<br>↑ |
|                 |                　   |                                 | ↑               |
|                 | `Explicit Register` |                                 | ↑<br>Pointless               |


Using [Unity.RegistrationByConvention](https://github.com/unitycontainer/unity) to integrate "Convention over Configuration" DI.
We want to do this:


`App.xaml.cs`
```
private void OnApplicationStartUp(object sender, StartupEventArgs e)
{
    container = new UnityContainer();
    container.RegisterTypes(AllClasses.FromLoadedAssemblies(), WithMappings.FromMatchingInterface, WithName.Default)
}
```

But we are using `Prism.Wpf` and IContainerRegistry does not have `RegisterTypes()` method. Therefore, we do like this.

`App.xaml.cs`
```
protected override void RegisterTypes(IContainerRegistry containerRegistry)
{
    foreach (var type in AllClasses.FromLoadedAssemblies())
    {
        foreach (Type interFace in WithMappings.FromAllInterfaces(type))
        {
            containerRegistry.Register(interFace, type, WithName.Default(type));
        }
        containerRegistry.Register(type);
    }
}
```

## Muting Window
Using [CoreAudio](https://github.com/morphx666/CoreAudio).

## Localization
[Gu.Wpf.Localization](https://github.com/GuOrg/Gu.Localization). Updating `Translator.Cultures` to refresh [LanguageSelector](https://github.com/GuOrg/Gu.Localization#autogeneratelanguages) at `CultureUtils.InitTranslator`.
Using [salarcode/AutoResxTranslator](https://github.com/salarcode/AutoResxTranslator) to translate resx files.

## Handling Zoom meetings window
[Vanara.PInvoke.User32](https://github.com/dahall/Vanara) for focusing window and so on, and [System.Windows.Automation](https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation?view=windowsdesktop-6.0) for getting window info.

## How to get the number of participants from Zoom Meetings window
[inspect.exe](https://docs.microsoft.com/en-us/windows/win32/winauto/inspect-objects) can be used to figure out the structure of the Zoom Meetings app.
1. When the window is minimized

    No way to get it.

2. When the window is normal or maximized

   1. Using System.Windows.Automation (UI Automation)


        1. "30"
"" ウィンドウ
"表示中、参加者パネルを閉じる、30参加者, Alt+U" ボタン
"" ウィンドウ
"ミーティング ツール" ウィンドウ
"ContentLeftPanel" ウィンドウ
"Zoom ミーティング" ウィンドウ
"デスクトップ 1" ウィンドウ
[ No Parent ]

        2. "表示中、参加者パネルを閉じる、30参加者, Alt+U" ボタン
"" ウィンドウ
"ミーティング ツール" ウィンドウ
"ContentLeftPanel" ウィンドウ
"Zoom ミーティング" ウィンドウ
"デスクトップ 1" ウィンドウ
[ No Parent ]


        Below are ONLY available when participants panel is opened. 


        3. "参加者 (30)"
"PListContainer" ウィンドウ
"ContentRightPanel" ウィンドウ
"Zoom ミーティング" ウィンドウ
"デスクトップ 1" ウィンドウ
[ No Parent ]


        4. "参加者 (30), 展開されています"
"" ウィンドウ
"" ウィンドウ
"PListContainer" ウィンドウ
"ContentRightPanel" ウィンドウ
"Zoom ミーティング" ウィンドウ
"デスクトップ 1" ウィンドウ
[ No Parent ]

   2. using user32.dll

        Below are ONLY available when participants panel is opened. 
        1. "参加者 (30)"
"PListContainer" ウィンドウ
"ContentRightPanel" ウィンドウ
"Zoom ミーティング" ウィンドウ
"デスクトップ 1" ウィンドウ
[ No Parent ]

# Windows 11 Acrylic GUI in RAD Studio
Windows 11 offers a new type of material called Acrylic.
Basically Acrylic is a Brush that can be used for translucent textures.

Microsoft provides an Acrylic [Acrylic Brush](https://docs.microsoft.com/en-us/windows/winui/api/microsoft.ui.xaml.media.acrylicbrush?view=winui-2.8) to generate surfaces with the Acrylic material.

Acrylic is a component of Microsoft's Fluent Design System and is intended to add physical texture (material) and depth to the surfaces of Windows apps.


# Acrylic support in RAD Studio

Windows 11 Acrylic material support is currently limited to Windows 11-specific UWP applications only. Microsoft may eventually extend Acrylic material support for traditional Win32 and .NET (WinForms, WPF) applications though that is not the case currently.

Since VCL is Windows-based and its implementations of common controls are wrappers of the Windows API, thus it is close to the ground and fully native. The behavior & looks of VCL applications is expected to be the same as that of Win32 and .Net applications on Windows 11. This applies to both Delphi and C++ applications.

Fortunately, VCL is very flexible and supports manually adjusting forms to modify background colors, translucency, and other attributes to replicate almost similar results as Windows 11's native Acrylic material.


There are several attributes of Acrylic Material, as listed on Windows 11 design guidelines website [here](https://docs.microsoft.com/en-us/windows/apps/design/style/acrylic).

> TintColor: the color/tint overlay layer.
> TintOpacity: the opacity of the tint layer.
> TintLuminosityOpacity: controls the amount of saturation that is allowed through the acrylic surface from the background.
> BackgroundSource: the flag to specify whether you want background or in-app acrylic.
> FallbackColor: the solid color that replaces acrylic in Battery Saver.


Microsoft provides a XAML definition for the Acrylic material, however, it is mostly intended to perform customizations to the Acrylic theme. The XAML definitions cannot be used directly in Win32 applications.

We can take a look at the various values and generate the values in VCL forms though,
the values are,

            `BackgroundSource="HostBackdrop"`
            `TintColor="#FFFF0000"`
            `TintOpacity="0.8"`
            `TintLuminosityOpacity="0.5"`
            `FallbackColor="#FF7F0000"/>`

In the following sections, we’ll create two different projects in RAD Studio 11 to cover both C++ and Delphi versions of the smoke effect. Since the settings for Acrylic are not the same for both dark and light themes, separate projects are required to be created for light and dark versions for each of the C++ and Delphi versions.


## Creating Acrylic Material in Windows VCL Application (C++ Builder)
**Note:**  Tint color can vary depending on the Form color.

To apply the acrylic colors we set our TForm properties to match the stated settings above.
Upon creating the form, we initialize it with the following settings,

`  TColor bgColor{RGB(248,249,253)};`<br/>
  `Form1->Color = bgColor;`<br/>
  `Form1->AlphaBlend = true;`<br/>
  `Form1->AlphaBlendValue = 250;`<br/>
  `Edit1->Color = bgColor;`<br/>

The full source code for the light version C++ is hosted on [AcrylicLight.cpp](https://github.com/Leghari-K/Win11AcrylicGUI/blob/main/AcrylicCPPLight/AcrylicLight.cpp).



The code for the dark version is,

`TColor bgColor{RGB(38,40,44)};`<br/>
`Form1->Color = bgColor;`<br/>
`Form1->AlphaBlend = true;`<br/>
`Form1->AlphaBlendValue = 253;`<br/>
`Edit1->Color = bgColor;`<br/>

The full source code for the dark version C++ is hosted on [AcrylicDark.cpp](https://github.com/Leghari-K/Win11AcrylicGUI/blob/main/AcrylicCPPDark/AcrylicDark.cpp).



## Creating Acrylic Material in Windows VCL Application (Delphi)
To achieve the Acrylic Material in Delphi, the same steps apply as above in the C++ Builder example,

The code for the dark version would look like this,<br/>

  `bgColor := RGB(38,40,44);`<br/>
  `Form1.Color := bgColor;`<br/>
  `Form1.AlphaBlend:= true;`<br/>
  `Form1.AlphaBlendValue := 253;`<br/>
  `MakeRounded(Panel1);`<br/>
  `MakeRounded(Panel2);`<br/>
  `MakeRounded(Panel3);`<br/>

The full source code for the dark version of Delphi is hosted on [Windo11AcrylicDelphiDark.pas](https://github.com/Leghari-K/Win11AcrylicGUI/blob/main/AcrylicDelphiDark/Windo11AcrylicDelphiDark.pas)

The full source code for the light version of Delphi is hosted on [Windo11AcylicDelphiLight.pas](https://github.com/Leghari-K/Win11AcrylicGUI/blob/main/AcrylicDelphiLight/Windo11AcylicDelphiLight.pas)

The acrylic output of VCL forms on a Windows 11 system would look like the following screenshots,


![AcrylicLight](https://github.com/Leghari-K/Win11AcrylicGUI/blob/main/Images/light.png)

(Acrylic Light theme VCL Forms RAD Studion)

![AcrylicDark](https://github.com/Leghari-K/Win11AcrylicGUI/blob/main/Images/dark.png)

(Acrylic Dark theme VCL Forms RAD Studion)


## Summary

To sum up, even though Microsoft currently offers no official solution for Acrylic material for Win32, WPF, and WinForms applications which means no solution exists for Delphi/ObjectPascal & C++ Builder solutions also. As shown in various sections with screenshots above, it is however possible to get desired Acrylic material by applying close approximate styles to your VCL forms.

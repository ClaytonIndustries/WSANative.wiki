## About

Personalise the users experience. Additional setup is required once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page

## Reference the library

``` C#
using CI.WSANative.Personalisation;
```

## Get the system accent colour

``` C#
WSANativePersonalisation.GetSystemAccentColour();
```

## Setup

Perform the following steps in the solution that is created by Unity when you build for the Universal Windows Platform

1. Open the solution and add the following using statement to MainPage.xaml.cs
``` C#
using CI.WSANative.Personalisation;
```
2. Add the following function below the MainPage.xaml.cs constructor
``` C#
private void InitialisePersonalisation()
{
    WSANativePersonalisation._GetAccentColour += () =>
    {
        Color colour;
        UnityEngine.WSA.Application.InvokeOnUIThread(() =>
        {
            colour = (Color)Resources["SystemAccentColor"];
        }, true);
        return new UnityEngine.Color(colour.R, colour.G, colour.B, colour.A);
    };
}
```
3. At the bottom of the MainPage.xaml.cs constructor call the function we just added
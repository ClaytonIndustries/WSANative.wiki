## About

Listen for input and get metadata about the event. If Independent Input Source is enabled then these events will not work. Additional setup is required once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page

## Reference the library

``` C#
using CI.WSANative.Input;
```

##  Listen for an input down event

``` C#
WSANativeInput.PointerPressed += (e) =>
{
    if (e.InputType == WSAInputType.Touch)
    {
    }
});
```

## Listen for an input up event

``` C#
WSANativeInput.PointerReleased += (e) =>
{
    if (e.InputType == WSAInputType.Touch)
    {
    }
});
```

## Setup

Perform the following steps in the solution that is created by Unity when you build for the Universal Windows Platform

1. Open the solution
2. Open MainPage.xaml.cs and add the following using statements
``` C#
using Windows.Devices.Input;
using Windows.UI.Input;
using CI.WSANative.Input;
```
3. Copy the below function and add it just below the MainPage constructor 
``` C#
private void ConfigureInput()
{
    Window.Current.CoreWindow.PointerPressed += (s, e) =>
    {
        if (WSANativeInput.PointerPressed != null)
        {
            PointerPointProperties pointerProperties = e.CurrentPoint.Properties;
            WSANativeInput.PointerPressed(new WSAPointerProperties()
            {
                InputType = e.CurrentPoint.PointerDevice.PointerDeviceType == PointerDeviceType.Touch ? WSAInputType.Touch :
                    e.CurrentPoint.PointerDevice.PointerDeviceType == PointerDeviceType.Pen ? WSAInputType.Pen : WSAInputType.Mouse,
                IsLeftButtonPressed = pointerProperties.IsLeftButtonPressed,
                IsRightButtonPressed = pointerProperties.IsRightButtonPressed,
                IsEraser = pointerProperties.IsEraser,
                IsInverted = pointerProperties.IsInverted
            });
        }
    };
    Window.Current.CoreWindow.PointerReleased += (s, e) =>
    {
        if (WSANativeInput.PointerReleased != null)
        {
            PointerPointProperties pointerProperties = e.CurrentPoint.Properties;
            WSANativeInput.PointerReleased(new WSAPointerProperties()
            {
                InputType = e.CurrentPoint.PointerDevice.PointerDeviceType == PointerDeviceType.Touch ? WSAInputType.Touch :
                    e.CurrentPoint.PointerDevice.PointerDeviceType == PointerDeviceType.Pen ? WSAInputType.Pen : WSAInputType.Mouse,
                IsLeftButtonPressed = pointerProperties.IsLeftButtonPressed,
                IsRightButtonPressed = pointerProperties.IsRightButtonPressed,
                IsEraser = pointerProperties.IsEraser,
                IsInverted = pointerProperties.IsInverted
            });
        }
    };
}
```
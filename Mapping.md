## About

Create and show a bing map which you can use to display locations. Additional setup is required once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page

## Reference the library

``` C#
using CI.WSANative.Mapping;
```

## Create a map

> You don't need to enter a bing maps key for testing but the text Warning: MapServiceToken not specified will continue to appear until you do

``` C#
WSANativeMap.CreateMap(string.Empty, 600, 600, new WSAPosition() { X = 0, Y = 0 }, new WSAGeoPoint() { Latitude = 50, Longitude = 0 }, 6, WSAMapInteractionMode.GestureAndControl)
```

## Centre the map

Center the map on the specified location and optionally change the zoom level

``` C#
WSANativeMap.CenterMap(new WSAGeoPoint() { Latitude = 60, Longitude = 10 });
```

## Add an element to the map

Add a marker to the map with the specifed text and optional image

``` C#
WSANativeMap.AddMapElement("Test", new WSAGeoPoint() { Latitude = 60, Longitude = 10 }, "OptionalImageUri");
```

## Clear the map of elements

``` C#
WSANativeMap.ClearMap();
```

## Destroy the map

``` C#
WSANativeMap.DestroyMap();
```

## Launch the maps app

Launch the built in maps app. You can pass in a query which controls what the map will display, do not include "bingmaps:?" at the start. See the Micosoft docs [here](https://docs.microsoft.com/en-us/windows/uwp/launch-resume/launch-maps-app) for available options

> If you are only using this function you do not need to follow the setup steps described below

``` C#
WSANativeMap.LaunchMapsApp("cp=40.726966~-74.006076");
```

## Setup

Perform the following steps in the solution that is created by Unity when you build for the Universal Windows Platform

1. Open the solution
2. Open MainPage.xaml.cs and add the following using statements
``` C#
using Windows.UI.Xaml.Controls.Maps;
using CI.WSANative.Mapping;
```
3. Copy the below function and add it just below the MainPage constructor (Note that GetSwapChainPanel() may have a slightly different name)
``` C#
private void ConfigureMap()
{
    MapControl mapControl = null;
    WSANativeMap.Create += (mapSettings) =>
    {
        if (mapControl == null)
        {
            mapControl = new MapControl();
            mapControl.Width = mapSettings.Width;
            mapControl.Height = mapSettings.Height;
            mapControl.Margin = new Thickness(mapSettings.Position.X, mapSettings.Position.Y, 0, 0);
            mapControl.Center = new Windows.Devices.Geolocation.Geopoint(new Windows.Devices.Geolocation.BasicGeoposition() { Latitude = mapSettings.Center.Latitude, Longitude = mapSettings.Center.Longitude });
            mapControl.ZoomLevel = mapSettings.ZoomLevel;
            mapControl.HorizontalAlignment = HorizontalAlignment.Left;
            mapControl.VerticalAlignment = VerticalAlignment.Top;
            mapControl.ZoomInteractionMode = mapSettings.InteractionMode == WSAMapInteractionMode.GestureAndControl ? MapInteractionMode.GestureAndControl : mapSettings.InteractionMode == WSAMapInteractionMode.GestureOnly ? MapInteractionMode.GestureOnly : MapInteractionMode.Disabled;
            mapControl.TiltInteractionMode = mapSettings.InteractionMode == WSAMapInteractionMode.GestureAndControl ? MapInteractionMode.GestureAndControl : mapSettings.InteractionMode == WSAMapInteractionMode.GestureOnly ? MapInteractionMode.GestureOnly : MapInteractionMode.Disabled;
            GetSwapChainPanel().Children.Add(mapControl);
        }
    };
    WSANativeMap.CenterMapToLocation += (mapSettings) =>
    {
        if (mapControl != null)
        {
            mapControl.Center = new Windows.Devices.Geolocation.Geopoint(new Windows.Devices.Geolocation.BasicGeoposition() { Latitude = mapSettings.Center.Latitude, Longitude = mapSettings.Center.Longitude });
            if (mapSettings.ZoomLevel >= 0)
            {
                mapControl.ZoomLevel = mapSettings.ZoomLevel;
            }
        }
    };
    WSANativeMap.AddElementToMap += (mapItem) =>
    {
        if (mapControl != null)
        {
            MapIcon mapIcon = new MapIcon()
            {
                Title = mapItem.Title,
                Location = new Windows.Devices.Geolocation.Geopoint(new Windows.Devices.Geolocation.BasicGeoposition() { Latitude = mapItem.Location.Latitude, Longitude = mapItem.Location.Longitude }),
                NormalizedAnchorPoint = new Point(0.5, 1.0),
            };
            if (mapItem.ImageUri != null)
            {
                mapIcon.Image = Windows.Storage.Streams.RandomAccessStreamReference.CreateFromUri(new Uri("ms-appx:///Assets/" + mapItem.ImageUri));
            }
            mapControl.MapElements.Add(mapIcon);
        }
    };
    WSANativeMap.ClearMapElements += () =>
    {
        if (mapControl != null) { mapControl.MapElements.Clear(); }
    };
    WSANativeMap.Destroy += () =>
    {
        if (mapControl != null)
        {
            foreach (UIElement child in GetSwapChainPanel().Children)
            {
                if (child == mapControl)
                {
                    GetSwapChainPanel().Children.Remove(child);
                    mapControl = null;
                    break;
                }
            }
        }
    };
}
```
4. Call the function we just added from the bottom of the MainPage constructor
5. Open the apps manifest file and add the internet client capability
6. You will need a bing maps key when you are ready to publish, you can register for one [here](https://www.bingmapsportal.com/)
## About

Show banner ads from AdDuplex and or Microsoft 

## Reference the library

``` C#
using CI.WSANative.Advertising;
```

## Initialise

Initialises the specified ad network - this should be called once for each ad network you intend to use
> You can test Microsoft ads with the values found [here](https://docs.microsoft.com/en-gb/windows/uwp/monetize/set-up-ad-units-in-your-app)

``` C#
WSANativeBannerAd.Initialise(WSABannerAdType.Microsoft, "AppId", "AdUnitId");
```

## Create a banner ad

> WSANativeBannerAd.AdRefreshed is raised each time a new ad is shown

> The width and height should be equal to or greater than the size of the ad - see the allowed sizes for Microsoft ads [here](https://docs.microsoft.com/en-gb/windows/uwp/monetize/supported-ad-sizes-for-banner-ads)

``` C#
WSANativeBannerAd.CreatAd(WSABannerAdType.Microsoft, 728, 90, WSAAdVerticalPlacement.Top, WSAAdHorizontalPlacement.Centre);
```

## Hide or show the banner ad

``` C#
WSANativeBannerAd.SetVisibility(WSABannerAdType.Microsoft, false);
```

## Reconfigure the banner ad

> The width and height should be equal to or greater than the size of the ad - see the allowed sizes for Microsoft ads [here](https://docs.microsoft.com/en-gb/windows/uwp/monetize/supported-ad-sizes-for-banner-ads)

``` C#
WSANativeBannerAd.ReconfigureAd(WSABannerAdType.Microsoft, 728, 90, WSAAdVerticalPlacement.Bottom, WSAAdHorizontalPlacement.Right);
```

## Destroy the banner ad

``` C#
WSANativeBannerAd.DestroyAd(WSABannerAdType.Microsoft);
```

## Events

Listen to these events for info about the ads lifecycle

``` C#
WSANativeBannerAd.AdRefreshed
```

``` C#
WSANativeBannerAd.ErrorOccurred
```
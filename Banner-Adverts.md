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

## 
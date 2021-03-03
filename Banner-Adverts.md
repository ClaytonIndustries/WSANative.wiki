## About

Show banner ads from AdDuplex and or Microsoft. Additional setup is required once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page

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

## Setup

Perform the following steps in the solution that is created by Unity when you build for the Universal Windows Platform

### .NET

1. Open the solution and add a reference to the ad sdks you wish to use
* AdDuplex SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AlanMendelevich.AdDuplexWindows10SDKXAML)
* Microsoft SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AdMediator.MicrosoftAdvertisingSDK#overview)
2. Download [this file](https://raw.githubusercontent.com/ClaytonIndustries/WSANative/master/Documents/BannerAdManager.cs) and add it to the project
3. Open the file you just added to the project and you'll see some #defines at the top with the names of ad networks, uncomment the ones you want to use. If you are using AdDuplex also uncomment the correct using statement
4. Open MainPage.xaml.cs and add the following using statement 
``` C#
using CI.WSANative.Advertising;
```
5. At the bottom of the MainPage.xaml.cs constructor add the following line
``` C#
BannerAdManager.Initialise(GetSwapChainPanel());
```
6. Open the apps manifest file and add the internet client capability

### IL2CPP

1. Open the solution and add a reference to the ad sdks you wish to use
* AdDuplex SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AlanMendelevich.AdDuplexWindows10SDKXAML)
* Microsoft SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AdMediator.MicrosoftAdvertisingSDK#overview)
2. Download [this file](https://raw.githubusercontent.com/ClaytonIndustries/WSANative/master/Documents/BannerAdManager.h) and add it to the same project we just edited the properties of. Make sure it is in the same folder as MainPage.xaml.cpp
3. Open the file you just added to the project and you'll see some #defines at the top with the names of ad networks. Replace the 0 with a 1 next to the ones you plan to use
4. Open MainPage.xaml.cpp and add the following includes
``` C#
#define GENERATED_PROJECT 1
#include "WSAAdvertisingBridge.h"
#include "BannerAdManager.h"
```
5. At the bottom of the MainPage.xaml.cpp constructor add the following line 
``` C#
BannerAdManager::Initialise(m_DXSwapChainPanel);
```
6. Open the apps manifest file and add the internet client capability 
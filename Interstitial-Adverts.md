## About

Show interstitial video ads from AdDuplex, Microsoft and or Vungle. Additional setup is required once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page

## Ad Network Specifics

### AdDuplex

* RequestAd only needs to be called once as calling ShowAd() will automatically fetch one - you can use RequestAd to preload the ads if you wish though
* AdReady may not be fired for the first requested ad
* The Cancelled event will never be raised

### Vungle

* When calling Initialise you don't need to specify an ad unit id
* RequestAd only needs to be called once as ads will automatically be fetched from then on

## Reference the library

``` C#
using CI.WSANative.Advertising;
```

## Initialise

Initialises the specified ad network - this should be called once for each ad network you intend to use

> You can test Microsoft ads with the values found [here](https://docs.microsoft.com/en-gb/windows/uwp/monetize/set-up-ad-units-in-your-app)

``` C#
WSANativeInterstitialAd.Initialise(WSAInterstitialAdType.Microsoft, "AppId", "AdUnitId");
```

## Request an ad

> WSANativeInterstitialAd.AdReady is raised once the ad is ready to play

> WSAInterstitialAdVariant is only relevant to Microsoft ads, any value can be specified for other ad networks

``` C#
WSANativeInterstitialAd.RequestAd(WSAInterstitialAdType.Microsoft, WSAInterstitialAdVariant.Video);
```

## Show the ad

> WSANativeInterstitialAd.Completed is raised if the ad plays to completion

> WSANativeInterstitialAd.Cancelled is raised if the ad is closed early by the user

``` C#
WSANativeInterstitialAd.ShowAd(WSAInterstitialAdType.Microsoft);
```

## Events

``` C#
WSANativeInterstitialAd.AdReady
```

``` C#
WSANativeInterstitialAd.Cancelled
```

``` C#
WSANativeInterstitialAd.Completed
```

``` C#
WSANativeInterstitialAd.ErrorOcurred
```

## Setup

Perform the following steps in the solution that is created by Unity when you build for the Universal Windows Platform

### .NET

1. Open the solution and add a reference to the ad sdks you wish to use
* AdDuplex SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AlanMendelevich.AdDuplexWindows10SDKXAML)
* Microsoft SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AdMediator.MicrosoftAdvertisingSDK#overview)
* Vungle SDK can be found [here](https://dashboard.vungle.com/sdk)
2. Download [this file](https://raw.githubusercontent.com/ClaytonIndustries/WSANative/master/Documents/InterstitialAdManager.cs) and add it to the project
3. Open the file you just added to the project and you'll see some #defines at the top with the names of ad networks, uncomment the ones you want to use
4. Open MainPage.xaml.cs and add the following using statement
``` C#
using CI.WSANative.Advertising;
```
5. At the bottom of the MainPage.xaml.cs constructor add the following line 
``` C#
InterstitialAdManager.Initialise();
```
6. Open the apps manifest file and add the internet client capability 

### IL2CPP

1. Open the solution and add a reference to the ad sdks you wish to use
* AdDuplex SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AlanMendelevich.AdDuplexWindows10SDKXAML)
* Microsoft SDK can be found [here](https://marketplace.visualstudio.com/items?itemName=AdMediator.MicrosoftAdvertisingSDK#overview)
* Vungle SDK can be found [here](https://dashboard.vungle.com/sdk)
2. Download [this file](https://raw.githubusercontent.com/ClaytonIndustries/WSANative/master/Documents/InterstitialAdManager.h) and add it to the same project we just edited the properties of. Make sure it is in the same folder as MainPage.xaml.cpp
3. Open the file you just added to the project and you'll see some #defines at the top with the names of ad networks. Replace the 0 with a 1 next to the ones you plan to use
4. Open MainPage.xaml.cpp and add the following includes
``` C#
#define GENERATED_PROJECT 1
#include "WSAAdvertisingBridge.h"
#include "InterstitialAdManager.h"
```
5. At the bottom of the MainPage.xaml.cpp constructor add the following line
``` C#
InterstitialAdManager::Initialise();
```
6. Open the apps manifest file and add the internet client capability 
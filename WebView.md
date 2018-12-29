## About

Show a web browser. Additional setup is required once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page


## Reference the library

``` C#
using CI.WSANative.Web;
```

## Create the web view

``` C#
WSANativeWebView.Create(0, 0, 400, 400, new Uri("http://www.claytoninds.com"));
```

## Destroy the web view

``` C#
WSANativeWebView.Destroy();
```

## Navigate to a new page

``` C#
WSANativeWebView.Navigate(new Uri("http://www.claytoninds.com"));
```

## Events

``` C#
WSANativeWebView.NavigationStarting
```

``` C#
WSANativeWebView.UnviewableContentIdentified
```

``` C#
WSANativeWebView.DOMContentLoaded
```

## Setup

Perform the following steps in the solution that is created by Unity when you build for the Universal Windows Platform

1. Open the solution
2. Open MainPage.xaml.cs and add the following code to the end of the constructor 
``` C#
CI.WSANative.Web.WSANativeWebView.Configure(GetSwapChainPanel());
```
3. Open the apps manifest file and add the internet client capability
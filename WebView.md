Show a web browser in your game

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

Listen to these events for info about the webviews lifecycle

``` C#
WSANativeWebView.NavigationStarting
```

``` C#
WSANativeWebView.NavigationCompleted
```

``` C#
WSANativeWebView.UnviewableContentIdentified
```

``` C#
WSANativeWebView.DOMContentLoaded
```
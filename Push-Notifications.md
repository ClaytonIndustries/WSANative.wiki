## Reference the library

``` C#
using CI.WSANative.Notification;
```

## Show a toast notification

``` C#
WSANativeNotification.ShowToastNotification("Title", "Some text", null, null);
```

## Schedule a toast notification for a specified time

``` C#
WSANativeNotification.ShowScheduledToastNotification("Title", "Some text", DateTime.Now.AddMinutes(1), null, null);
```

## Remove a toast notification

``` C#
WSANativeNotification.RemoveToastNotification("Tag");
```
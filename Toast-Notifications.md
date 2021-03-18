Show toast notifications to the user

## Reference the library

``` C#
using CI.WSANative.Notification;
```

## Show a toast notification - the tag and image are optional

``` C#
WSANativeNotification.ShowToastNotification("Title", "Some text", null, null);
```

## Schedule a toast notification for a specified time - the tag and image are optional

``` C#
WSANativeNotification.ShowScheduledToastNotification("Title", "Some text", DateTime.Now.AddMinutes(1), null, null);
```

## Remove a toast notification

``` C#
WSANativeNotification.RemoveToastNotification("Tag");
```
## Reference the library

``` C#
using CI.WSANative.Dialogs;
```

##  Show a popup menu with specified options

> Positioning may not work correctly on windows phone - if this is the case specify (0, 0) for the position to center it

> Max of 6 buttons for desktop and 5 for windows phone - if more than max are added an exception will be thrown

``` C#
WSANativePopupMenu.ShowPopupMenu(0, 0, new List<WSADialogCommand>() { new WSADialogCommand("Option 1"), new WSADialogCommand("Option 2"), new WSADialogCommand("Option 3") }, WSAPopupMenuPlacement.Above, (WSADialogResult result) =>
{
});
```
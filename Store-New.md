## About

**You must target Windows 10 Anniversary Edition (10.0; Build 14393) or a later release to use these features**

**To enable the new store features you must uncomment the line #define NEW_STORE_ENABLED in WSANative/StoreNew/WSANativeStore.cs**

Calls to store functions should be wrapped in try / catch blocks as they can throw exceptions

## Testing

See the Microsoft documentation [here](https://docs.microsoft.com/en-us/windows/uwp/monetize/in-app-purchases-and-trials#test-your-in-app-purchase-or-trial-implementation) for details on how to test your in-app purchases

## Reference the library

``` C#
using CI.WSANative.Store;
```

## Get available add ons

``` C#
WSANativeStore.GetAddOns(products =>
{
});
```

## Purchase an add on / app

``` C#
WSANativeStore.RequestPurchase("id", result =>
{
});
```

## Consume a consumable add on

> Quantity should be 1 for developer managed consumables and the amount to consume for store managed consumables

> If a consumable add on is not reported as fulfilled it cannot be purchased again

``` C#
WSANativeStore.ConsumeAddOn("id", 1, result =>
{
});
```

## Get the remaining balance for a consumable addon

``` C#
WSANativeStore.GetRemainingBalanceForConsumableAddOn("id", result =>
{
});
```

## Gets license info for the current app, including licenses for add-ons

``` C#
WSANativeStore.GetAppLicense();
```

## Get Microsoft Store listing info for the current app

``` C#
WSANativeStore.GetAppInfo(result =>
{
});
```
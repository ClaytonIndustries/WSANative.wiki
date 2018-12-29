## About

**If you are targeting Windows 10 Anniversary Edition (10.0; Build 14393) or a later release then we suggest using the new store implementation which supports store managed consumables and subscriptions**

Calls to store functions should be wrapped in try / catch blocks as they can throw exceptions

Product purchases will not show as successful if your app is in trial mode

You can simulate product purchases during testing by enabling test mode (see below)

When you are ready to go live you should create your products on windows dev center and remove any calls to EnableTestMode and ReloadSimualtor as these will cause your app to fail certification

## Reference the library

``` C#
using CI.WSANative.IAPStore;
```

## Enable test mode

Test mode can be used to simulate product purchases before you publish to the store, any calls to this must be removed before certification

``` C#
WSANativeStore.EnableTestMode();
```

## Reload Simulator

> Your device / emulator must be in developer mode if you are calling this function - Settings -> Update & security -> For developers

> Only works when in test mode - any calls to this must be removed before certification

> When in test mode products and info about your app are defined in an xml file called WindowsStoreProxy.xml which can be found at C:\Users\<username>\AppData\Local\Packages\<app package folder>\LocalState\Microsoft\Windows Store\ApiData\WindowsStoreProxy.xml (will only be created after the windows store solution has been run for the first time), alternatively you can copy one from [here](https://claytoninds.com/files/WindowsStoreProxy.xml)

> You can copy the file to the Assets folder (this is the Assets folder in the solution that is created when you do a build from Unity) and call reload simulator to configure the simulated store

``` C#
WSANativeStore.ReloadSimulator();
```

## Get available products

``` C#
WSANativeStore.GetProductListings((List<WSAProduct> products) =>
{
});
```

## Purchase a product

``` C#
WSANativeStore.PurchaseProduct("id", (WSAPurchaseResult result) =>
{
});
```

## Report a consumable product as fulfilled

> You can get the transaction id from the purchase result or using the GetUnfulfilledConsumableProducts function

> If a consumable product is not reported as fulfilled it cannot be purchased again

``` C#
WSANativeStore.ReportConsumableProductFulfillment("id", transactionId, (WSAFulfillmentResult result) =>
{
});
```

## Get a list of unfulfilled consumable products

``` C#
WSANativeStore.GetUnfulfilledConsumableProducts((List<WSAUnfulfilledConsumable> result) =>
{
});
```

## Purchase your app

``` C#
WSANativeStore.PurchaseApp((string response) =>
{
});
```

## Get license info for your app

``` C#
WSANativeStore.GetLicenseForApp();
```

## Get license info for a product

``` C#
WSANativeStore.GetLicenseForProduct("id");
```
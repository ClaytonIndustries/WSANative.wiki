## About

Launch the Feedback Hub. Additional setup is required once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page.

## Reference the library

``` C#
using CI.WSANative.Engagement;
```

## Check if the Feedback Hub is supported

``` C#
WSANativeEngagement.IsFeedbackHubSupported();
```

## Show the Feedback Hub

``` C#
WSANativeEngagement.ShowFeedbackHub();
```

## Setup

Perform the following steps in the solution that is created by Unity when you build for the Universal Windows Platform

1. Open the solution and add a reference to the Store Services SDK - use the one from [here](https://marketplace.visualstudio.com/items?itemName=AdMediator.MicrosoftStoreServicesSDK)
2. Open MainPage.xaml.cs and add the following using statement
``` C#
using Microsoft.Services.Store.Engagement;
using CI.WSANative.Engagement;
```
3. Copy the below function and add it just below the MainPage constructor 
``` C#
private void InitialiseFeedbackHub()
{
	WSANativeEngagement._IsFeedbackHubSupported += () => 
	{
		return StoreServicesFeedbackLauncher.IsSupported();
	};
	WSANativeEngagement._ShowFeedbackHub += async (feedbackProperties) =>
	{
		if (StoreServicesFeedbackLauncher.IsSupported())
		{
			if (feedbackProperties != null)
			{
				await StoreServicesFeedbackLauncher.GetDefault().LaunchAsync(feedbackProperties);
			}
			else
			{
				await StoreServicesFeedbackLauncher.GetDefault().LaunchAsync();
			}
		}
	};
}
```
4. Call the function we just added from the bottom of the MainPage constructor
5. Open the apps manifest file and add the internet client capability
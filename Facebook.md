## About

Your users can login to your application using facebook after which you can request information about them. Additional setup is required on Facebook and once you have built the Universal Windows Platform solution from Unity - see the setup section at the bottom of the page

**Dialogs are not supported in IL2CPP**

## Login flow

Once a user has successfully logged in their access token is automatically saved so you do not need to direct the user to the login screen everytime - check WSANativeFacebook.IsLoggedIn first 

A users access token generally expires after 60 days and at this point they will have to be directed back to the login page again, you can tell when an access token has expired as any calls to facebook apis will fail and the error message will have the AccessTokenExpired property set, WSANativeFacebook.IsLoggedIn will also be set to false

## Reference the library

``` C#
using CI.WSANative.Facebook;
```

## Initialise

Initialises the facebook api - you should call this when your app starts up

> You can find the facebookid on your facebook developer account under the app you created

> WindowsSID must match the SID entered on your facebook developer account for your app. You can find your application SID on dev center under app identity if you app is published. If your app is not yet published you can generate a temporary one by running the following code from your uwp solution "Windows.Security.Authentication.Web.WebAuthenticationBroker.GetCurrentApplicationCallbackUri().ToString();" and removing "ms-app://" from the start

``` C#
WSANativeFacebook.Initialise("facebookId", "windowsSID");
```

## Login

Shows the facebook login dialog to the user

> You can request any permission you want e.g "public_profile, email, user_birthday, user_likes" etc - you should only request what you need

> If the login dialog doesn't show then it is likely that you don't have the internet client capability set or your SIDs don't match

``` C#
WSANativeFacebook.Login(permissions, r => 
{
    if(r.Success)
    {
    }
});
```

## Logout

Logs the user out i.e removes their access token and sets IsLoggedIn to false

> If you pass true for uninstall then your app will be uninstalled from the users facebook account

``` C#
WSANativeFacebook.Logout(uninstall);
```

## Get user details

Requests details about the logged in user based on the permissions you asked for when they logged in

``` C#
WSANativeFacebook.GetUserDetails(r =>
{
    if(r.Success)
    {
        WSAFacebookUser user = r.Data;
    }
});
```

## Has a user liked a page

Determines whether a logged in user has liked a page

> You can get the page id from this [website](https://findmyfbid.com/) by copying in the pages url

``` C#
WSANativeFacebook.HasUserLikedPage("PageId", r =>
{
    if (r.Success)
    {
        bool hasUserLikedPage = r.Data;
    }
});
```

## Read any other data about a logged in user from the Graph Api

Allows you to manually call any read operation on the graph api - see the api reference [here](https://developers.facebook.com/docs/graph-api/reference/)

> The response will contain a string property called Data which has the json response from the server

``` C#
WSANativeFacebook.GraphApiRead("me/photos", null, r =>
{
    if (r.Success)
    {
        var photos = r.Data;
    }
});
```

## Show the feed dialog

Allows a user to publish a story to their timeline - this does not require any special permissions nor does it require the user to be currently logged in

> You don't need to specify all of the parameters, null the ones you don't want

> The closed action is raised when the dialog is closed

``` C#
WSANativeFacebook.ShowFeedDialog("link", "source", () =>
{
});
```

## Show the request dialog

Allows the user to send invites / requests to their Facebook friends - this does not require any special permissions nor does it require the user to be currently logged in

> The closed action is raised when the dialog is closed and includes the ids of the Facebook users who requests were sent to

``` C#
WSANativeFacebook.ShowRequestDialog("title", "message", () =>
{
});
```

##  Show the send dialog

Allows the user to send a private message containing a link to their Facebook friends - this does not require any special permissions nor does it require the user to be currently logged 

> The closed action is raised when the dialog is closed

``` C#
WSANativeFacebook.ShowSendDialog("link", () =>
{
});
```

## Setup

### Facebook

1. Register as a developer [here](https://developers.facebook.com/)
2. Create a new app
3. From the app dashboard click the plus icon next to products from the left menu
4.  Add facebook login
5. Under Client OAuth Settings enable the following (Client OAuth Login, Embedded Browser OAuth Login and Use Strict Mode for Redirect URIs)
6. Add http://www.facebook.com/connect/login_success.html to Valid OAuth Redirect URIs
7. Under setting - basic note the App ID, you’ll need this in your code
8. On the same page, scroll to the bottom and click add platform and then Windows
9. Note the Windows Store SID (ignore the phone one), if your app is already published to the store you can enter the package SID here which is found under app identity on windows dev center (in the form of “s-x-xx-x-” etc). If your app is not published you need to generate one by building your unity project for Windows Store, adding the following code to MainPage.xaml.cs constructor, running the code and copying what is generated minus the “ms-app://”. Keep a note of the SID as you will need it later. NOTE: If you take the SID from windows dev center it will only work if your windows store solution has been associated with the store. In visual studio go to "Project" --> "Store" --> "Associate App with the Store..."
``` C#
string sid = Windows.Security.Authentication.Web.WebAuthenticationBroker.GetCurrentApplicationCallbackUri().ToString();
```

### App

Add the internet client capability to your apps manifest file

If you are targeting Windows 8.1 or wish to use any of the dialogs then you must add the following code to the end of the MainPage.xaml.cs constructor once you have built for Windows Store - CI.WSANative.Facebook.WSANativeFacebook.ConfigureDialogs(GetSwapChainPanel());

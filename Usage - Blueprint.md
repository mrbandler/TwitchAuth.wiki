## Plugin Content

There are two examples included in the content of the plugin. There you can get you hands wet without re-drawing the blueprints below.

To access the content you just have to enable *Show Plugin Content* in the Content Browser.

![PluginContent](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/PluginContent.png)

## Browser Cache

While testing and implementing your Twitch authentication within your game you are likely to test with different Twitch accounts, as the web browser used within UE4 autmatically caches the previous authentications (when sucessfull) you need to clear the browser cache before you test with a different account.

You can delete the cache in your projects when you delete this project folder `Saved/webache`.
Sadly you have to shut down the editor to this.

## In-Game Web Browser Setup

To use the plugin we need a web browser to display the Twitch authentication page.
The plugin is designed so that you can place the web browser in a Widget Blueprint any way you want.

Create a Widget Blueprint and add a web browser to the canvas. The web browser can be found under the experimental category.
> **NOTE:** If you can not find the web browser please enable it in the plugins setting of your project.
>
> It can be found under *Build-In* -> *Widgets* menu.

![WebBrowserSetup](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/WebBrowserSetup.png)

## Twitch Authentication Actor

Now we need a new Blueprint Actor that will use the `TwitchAuthComponent` that comes with this plugin.

Let's create the Actor and add the component to it.

![AddComponent](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/AddComponent.png)

## Twitch Auth Component Properties

There are two properties on the component. 

1. Twitch application *Client ID* that will be needed to communicate to the Twitch API
2. Flag, whether the authentication is verified every time the user start the game.

![ComponentProperties](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/ComponentProperties.png)

> **NOTE:** Please read the wiki page [*Twitch Developer Account*](https://github.com/mrbandler/TwitchAuth/wiki/Usage---Twitch-Developer-Account) on how to retrieve your *Client ID*.

## Twitch Auth Component Events

Before we start implementing the actual blueprint let's create the needed events that the component provides for us.
As we are dealing with HTTP requests to the Twitch REST API we need callback events when we trigger an action on the component.

![ComponentEvents](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/ComponentEvents.png)

#### On User Authenticated
This is the callback event for when the authentication process has finished.

#### On User Subcribed To Channel
This is the callback event for when the check for a subscription against the Twitch API finishes.

#### On Authentication Page Loaded
This event is a little different. It is meant to be used to control the flow of the UI.
Common use case for this event is the enabling of the mouse cursor so that the player can interact with the authentication web page.

#### On Access Token Page Loaded
This event is fired when the access token page is loaded into the web browser. As this page is only used to extract the access token from the processed authentication we can use it to hide the web browser.

Now we can start implementing the authentication logic.

### On BeginPlay

On BeginPlay we will create web browser widget and start the authentication process via the previously added component.

![OnBeginPlay](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/OnBeginPlay.png)

### On Authentication Page Loaded

On Authentication Page Loaded we will enable the mouse cursor so that the player can interact with the web browsers content.

![OnAuthenticationPageLoaded](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/OnAuthenticationPageLoaded.png)

### On Access Token Page Loaded

On Access Token Page Loaded we will again disable the mouse cursor and hide the web browser as the access token page does not contain any content.

![OnAccessTokenPageLoaded](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/OnAccessTokenPageLoaded.png)

### On User Authenticated

On User Authenticated we can check if the authentication went through successfully. If it did we can retrieve the authenticated user and check if the user is subscribed to a channel. If the authentication did not finish successfully we can retrieve the last error and print it.

#### Authentication Successful

![OnAuthenticationSuccessful](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/OnAuthenticationSuccessful.png)

#### Authentication Failed

![OnAuthenticationFailed](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/OnAuthenticationFailed.png)

### On User Subscribed To Channel

On User Subscribed To Channel we can now process to continue the game, in the given case we just printed a message.

![OnUserSubscribedToChannel](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/OnUserSubscribedToChannel.png)

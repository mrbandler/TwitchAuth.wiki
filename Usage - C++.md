## In-Game Web Browser Setup

To use the `TwitchAuthComponent` in C++ we also needed to setup the a Blueprint Widget with a web browser.

> As the setup is explained in the [Blueprint Usage Page](https://github.com/mrbandler/TwitchAuth/wiki/Usage---Blueprint) please head there and read it.

## Browser Cache

While testing and implementing your Twitch authentication within your game you are likely to test with different Twitch accounts, as the web browser used within UE4 autmatically caches the previous authentications (when sucessfull) you need to clear the browser cache before you test with a different account.

You can delete the cache in your projects when you delete this project folder `Saved/webache`.
Sadly you have to shut down the editor to this.

## Modules Setup

As we are trying to use the plugins content through C++ we have to added it as a dependency.

![ModulesSetup](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/ModulesSetup.png)

> **NOTE:** We also need to add the dependency for the *"WebBrowserWidget"* as **TwitchAuth** depends on it.

## Twitch Authentication Actor 

First we need to create a new C++ Actor that will serve as a host to our component.

Choose Actor as the *Parent Class*:

![ParentClass](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/ParentClass.png)

And give the child a name:

![NameClass](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/NameClass.png)

Once the class has been added and the compilation finished successfully Visual Studio will open automatically.

## Twitch Auth Component 

Now that we have a new *Actor Class* we can add the `TwitchAuthComponent` to it.

### Twitch Auth Component Events

Before we start implementing the actual code let's create go over the events that the component provides for us.
As we are dealing with HTTP requests to the Twitch REST API we need callback events when we trigger an action on the component.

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

### Implementation (Header)

First we need to include the header file of the component: 

```c++
#include "TwitchAuthComponent.h"
```

Then let's add the component as a public property and create our constructor:

```c++
public:	
	ATwitchAuthExampleActor();

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Twitch Auth")
    class UTwitchAuthComponent* TwitchAuthComponent;
```
Finally we need callback methods that will handle our above mentioned events:
```c++
protected:    
	UFUNCTION()
    void HandleOnAccessTokenPageLoaded();

    UFUNCTION()
    void HandleOnAuthenticationPageLoaded();

    UFUNCTION()
    void HandleOnUserAuthenticated(bool bAuthenticated);

    UFUNCTION()
    void HandleOnUserSubscribedToChannel(bool bSubscribed, FTwitchSubscription TwitchSubscription);
```
> **NOTE:** It is important to mark all this methods as *UFUNCTION*s as does will be bound to the events provided by the component.

At last we write a little helper function to print a Twitch error if we encounter one:

```c++
private:
    void PrintTwitchError(FTwitchError TwitchError);
```

This is our complete header file:

```c++
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TwitchAuthComponent.h"
#include "TwitchAuthExampleActor.generated.h"

UCLASS()
class FFGPLUGINS_API ATwitchAuthExampleActor : public AActor
{
	GENERATED_BODY()
	
public:	
	ATwitchAuthExampleActor();

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Twitch Auth")
    class UTwitchAuthComponent* TwitchAuthComponent;

protected:
    UFUNCTION()
    void HandleOnAccessTokenPageLoaded();

    UFUNCTION()
    void HandleOnAuthenticationPageLoaded();

    UFUNCTION()
    void HandleOnUserAuthenticated(bool bAuthenticated);

    UFUNCTION()
    void HandleOnUserSubscribedToChannel(bool bSubscribed, FTwitchSubscription TwitchSubscription);

private:
    void PrintTwitchError(FTwitchError TwitchError);

};
```

### Implementation (Source)

As we are dealing with a component we have to create and add it to the actor in the constructor:

```c++
ATwitchAuthExampleActor::ATwitchAuthExampleActor()
{
	PrimaryActorTick.bCanEverTick = false;

    // Creating the Twitch Auth component.
    TwitchAuthComponent = CreateDefaultSubobject<UTwitchAuthComponent>(TEXT("Twitch Auth"));
    
    // Set the client ID.
    TwitchAuthComponent->ClientId = "<your_client_id_here>";
    // And the verification.
    TwitchAuthComponent->bForceVerify = true;

    // Finally, we wire up our handler methods.
    TwitchAuthComponent->OnAuthenticationPageLoaded.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnAuthenticationPageLoaded);
    TwitchAuthComponent->OnAccessTokenPageLoaded.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnAccessTokenPageLoaded);
    TwitchAuthComponent->OnUserAuthenticated.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnUserAuthenticated);
    TwitchAuthComponent->OnUserSubscribedToChannel.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnUserSubscribedToChannel);
}
```

To handle the visibility aspect of the web browser displaying the authentication page and receiving the access token URL page we can use the following callback methods:

```c++
void ATwitchAuthExampleActor::HandleOnAccessTokenPageLoaded()
{
    // We hide the web browser when the access token URL comes in.
    UWebBrowser* webBrowser = TwitchAuthComponent->GetWebBrowser();
    webBrowser->SetVisibility(ESlateVisibility::Hidden);
}

void ATwitchAuthExampleActor::HandleOnAuthenticationPageLoaded()
{
    // We show the web browser when the authentication web page loaded in.
    UWebBrowser* webBrowser = TwitchAuthComponent->GetWebBrowser();
    webBrowser->SetVisibility(ESlateVisibility::Visible);
}
```

When the authentication process finishes we have access to the authenticated user and can start to check for subscriptions:

```c++
void ATwitchAuthExampleActor::HandleOnUserAuthenticated(bool bAuthenticated)
{
    // First we check if the authentication went through successfully.
    if(bAuthenticated == true)
    {
        // Now we can retrieve the authenticated Twitch user.
        FTwitchUser user = TwitchAuthComponent->GetUser();

        // Writing out a little debug message.
        const FString message = user.display_name + " just signed in!";
        GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Green, message);

        // And now we can check if the authenticated Twitch user is subscribed to a Twitch channel.
        TwitchAuthComponent->IsUserSubscribedToChannel("hardlydifficult");
    }
    else
    {
        // If authentication was not successful we get the last error and print it.
        FTwitchError error = TwitchAuthComponent->GetLastError();
        PrintTwitchError(error);
    }
}
```

After the subscription check process finishes we have access to the subscription data and know what to do with the player:

```c++
void ATwitchAuthExampleActor::HandleOnUserSubscribedToChannel(bool bSubscribed, FTwitchSubscription TwitchSubscription)
{
    // First we check if a subscription is present.
    if(bSubscribed == true)
    {
        // We again here get the Twitch user, but only to print a debug message.
        FTwitchUser user = TwitchAuthComponent->GetUser();

        // Creating and printing the debug message.
        const FString message = user.display_name + " is subscribed to the channel " + TwitchSubscription.channel.name;
        GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Green, message);
        
        // Load up the game...
    }
    else
    {
        // If the request was not successful we get the last error and print it.
        FTwitchError error = TwitchAuthComponent->GetLastError();
        PrintTwitchError(error);
        
        // Show message that to the player "Nope, you're not a subscriber..."
    }
}
```

Finally the source code for our little helper method we used throughout the implementation:

```c++
void ATwitchAuthExampleActor::PrintTwitchError(FTwitchError TwitchError)
{
    // Creating the print message out of the given Twitch error.
    const FString message = TwitchError.error + "(" + FString::FromInt(TwitchError.status) + "): " + TwitchError.message;
    
    // And print it.
    GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Red, message);
}
```

This is our complete source file:

```c++
#include "TwitchAuthExampleActor.h"

ATwitchAuthExampleActor::ATwitchAuthExampleActor()
{
	PrimaryActorTick.bCanEverTick = false;

    // Creating the Twitch Auth component.
    TwitchAuthComponent = CreateDefaultSubobject<UTwitchAuthComponent>(TEXT("Twitch Auth"));
    
    // Set the client ID.
    TwitchAuthComponent->ClientId = "<your_client_id_here>";
    // And the verification.
    TwitchAuthComponent->bForceVerify = true;

    // Finally, we wire up our handler methods.
    TwitchAuthComponent->OnAuthenticationPageLoaded.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnAuthenticationPageLoaded);
    TwitchAuthComponent->OnAccessTokenPageLoaded.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnAccessTokenPageLoaded);
    TwitchAuthComponent->OnUserAuthenticated.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnUserAuthenticated);
    TwitchAuthComponent->OnUserSubscribedToChannel.AddDynamic(this, &ATwitchAuthExampleActor::HandleOnUserSubscribedToChannel);
}

void ATwitchAuthExampleActor::HandleOnAccessTokenPageLoaded()
{
    // We hide the web browser when the access token URL comes in.
    UWebBrowser* webBrowser = TwitchAuthComponent->GetWebBrowser();
    webBrowser->SetVisibility(ESlateVisibility::Hidden);
}

void ATwitchAuthExampleActor::HandleOnAuthenticationPageLoaded()
{
    // We show the web browser when the authentication web page loaded in.
    UWebBrowser* webBrowser = TwitchAuthComponent->GetWebBrowser();
    webBrowser->SetVisibility(ESlateVisibility::Visible);
}

void ATwitchAuthExampleActor::HandleOnUserAuthenticated(bool bAuthenticated)
{
    // First we check if the authentication went through successfully.
    if(bAuthenticated == true)
    {
        // Now we can retrieve the authenticated Twitch user.
        FTwitchUser user = TwitchAuthComponent->GetUser();

        // Writing out a little debug message.
        const FString message = user.display_name + " just signed in!";
        GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Green, message);

        // And now we can check if the authenticated Twitch user is subscribed to a Twitch channel.
        TwitchAuthComponent->IsUserSubscribedToChannel("hardlydifficult");
    }
    else
    {
        // If authentication was not successful we get the last error and print it.
        FTwitchError error = TwitchAuthComponent->GetLastError();
        PrintTwitchError(error);
    }
}

void ATwitchAuthExampleActor::HandleOnUserSubscribedToChannel(bool bSubscribed, FTwitchSubscription TwitchSubscription)
{
    // First we check if a subscription is present.
    if(bSubscribed == true)
    {
        // We again here get the Twitch user, but only to print a debug message.
        FTwitchUser user = TwitchAuthComponent->GetUser();

        // Creating and printing the debug message.
        const FString message = user.display_name + " is subscribed to the channel " + TwitchSubscription.channel.name;
        GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Green, message);
        
        // Load up the game...
    }
    else
    {
        // If the request was not successful we get the last error and print it.
        FTwitchError error = TwitchAuthComponent->GetLastError();
        PrintTwitchError(error);
        
        // Show message that to the player "Nope, you're not a subscriber..."
    }
}

void ATwitchAuthExampleActor::PrintTwitchError(FTwitchError TwitchError)
{
    // Creating the print message out of the given Twitch error.
    const FString message = TwitchError.error + "(" + FString::FromInt(TwitchError.status) + "): " + TwitchError.message;
    
    // And print it.
    GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Red, message);
}
```

That's it, now you just have to call the `Authenticate` method within a child blueprint:

![OnBeginPlay](https://raw.githubusercontent.com/wiki/mrbandler/TwitchAuth/images/usage/OnBeginPlay.png)
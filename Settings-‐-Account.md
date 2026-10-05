# Account
In this section of settings, you will find options to customize your account and your profile; what you display to other users. 

## Profile Information

### Avatar
An avatar is a profile photo that shows beside your name. By default, Concord Voice generates one for for you based on your color scheme in your client and the first initial of your username. You can upload a new photo at any time, given it is a PNG, JPEG, or WebP, up to a maximum of five (5) megabytes. 
> GIFs, or animated photos, will be allowed at a later date, once subscriptions are enabled, which will also increase the allotted size for your avatar as well.

### Profile Banner
An additional photo used to customize your profile, the banner is a short-and-wide format that is presented across the top of your profile when viewed by users. Similar to your Avatar, it can be a PNG, JPEG, or WebP, up to a maximum of five (5) megabytes. 
> GIFs, or animated photos, will be allowed at a later date, once subscriptions are enabled, which will also increase the allotted size for your profile banner as well.

### Username
Usernames are what you're identified as on the platform. It is your consistent moniker and the only thing besides your email that has some' permanence' on your account. We allow free users to change their username once every six (6) months, while paid users can change every three. 

#### Why time-gate and limit username changes?
There is a trust layer added when a user subscribes to the service. A user who's paid for the service is less inclined to misuse or abuse the service, thus, is less of a risk to go and begin changing their usernames to attempt to impersonate or pretend to be a user they are not. 

This isn't fool-proof on its own, but its one layer we leverage to reduce misuse and abuse on the platform. 

### Display Name
To counter that you can't change your username, we also allot a Display Name, which functions as what is shown to users when you send messages and join voice calls, as well as appear in friends and member lists. A Display Name is dynamic and can be changed at anytime. Your username will still appear on your profile below your display name, so it can be referenced at any time. 

### About
A simply summary field to provide some details about yourself. Please be nice.

### Links
A way to connect to people off-platform. You can share links to your social media, GitHub, and more!

> These links are not vetted, so please use them at your own risk. If something doesn't look familiar or trustworthy, don't click it! 

## Change Password
A place for you to change your password. Enter your current one and your new one twice and it will update!

## NSFW Content Access
Here, you can set your account flag to allow access and visibility into NSFW-flagged content. Not Safe For Work content is exactly as it sounds, but if you need specifics, we will release a full written policy on how it works once we get closer to implementing the flag. 

> NSFW Content flagging isn't fully baked yet, so this setting currently does not have any effect. However, if you wish to be preemptively opted into NSFW when it does arrive, you may go through the motions of validating your Date-of-Birth. 

### I'm worried about sharing my personal data, like Date of Birth
Completely understandable! There is nothing enforcing you to input your DoB into the platform. This simply just means where content flagged as NSFW, which is up to Server Owners, Admins, and Moderators, will not appear for you without this enabled. There is no way for Concord Voice (our developers, admins, etc) to directly or indirectly moderate this content, as end-to-end encryption makes it impossible for us to see the content of any message, attachment, voice stream, or video stream.

If you want to learn more on how we handle this check, we made a blog post [here](https://concordvoice.com/blog/proving-youre-old-enough-without-proving-who-you-are/) detailing how the device your app is running on handles a basic birthday check and then passes on a simple 'Is 18+' flag to the server, which is stored and protected on our side. This blog post also details how we plan on dealing with Age Verification, ID checks, etc as things continue to evolve. 

#### No show me the code!
You can find the specific code that manages the DoB functionality in the following files:
* [NsfwContentGate.tsx](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/client/desktop/src/renderer/components/Settings/NsfwContentGate.tsx#L39)
* [evaluateAge.ts](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/client/desktop/src/renderer/services/system/ageClaim/evaluateAge.ts#L18)
* [ageClaimService.ts](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/client/desktop/src/renderer/services/system/ageClaim/ageClaimService.ts#L95)
* [age/handler.go](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/services/control-plane/internal/age/handler.go#L66)
* [table schema - migration 000069](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/services/control-plane/migrations/000069_age_verification.up.sql#L8) _(this number was a WILDLY ironic coincidence, I swear)_
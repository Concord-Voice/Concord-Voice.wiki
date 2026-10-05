Concord Voice features several layers of settings for both normal users and power users. 

# Location
You can find the settings menu by navigating to the Cog icon in the bottom left of your screen, on the left-hand modal. 
<img width="136" height="100" alt="image" src="https://github.com/user-attachments/assets/39d1ffe4-8d1e-4d5f-a1ff-fe0d54d7b466" />

## Navigation
In order of appearance in the left-hand menu:

* Appearance
* Privacy & Security 
* Account
* Subscriptions
* Notifications
* Audio & Video
* Accessibility
* About & Updates

# Appearance
The Appearance settings page is where users can customize the look of Concord Voice's application, including colors and fonts. 

# Live Preview
This space is for users to actively see the changes and appearance of the client based on the settings you select below.

# Color Scheme
Concord Voice ships with fifteen (15) + one (1) custom color scheme options. 

Default is Concord Voice.
<img width="1722" height="358" alt="image" src="https://github.com/user-attachments/assets/b5e1a443-ba57-42f5-8220-e795f133eff9" />

# Theme
In addition to scheme, you can select theme. This is simply Light Mode, Dark Mode, and follow the System Preference. 

Default is Dark Mode.

# Application Font 
This section allows users to choose between two options with selecting fonts, or the way text appears. The highlighted font will show the one currently selected, while 'Active with the current theme' is the currently applied. This is most prominent when you select Scheme Default, which will notate when a font family changes per Scheme.

## One Font
One Font specifies a single, global font system. 

<img width="1966" height="1948" alt="image" src="https://github.com/user-attachments/assets/cf8160aa-a116-4e05-8819-740f6a67177d" />

* By Default, Scheme Default is set. This means that if you change your theme, certain themes come with dedicated font packs. One such option is the Color Scheme 'Agency'. 
* Concord Voice Default applies the default theme used in most places of the client, except for certain schemes. 
* System Default applies the default fonts provided by the host operating system. 
* [OpenDyslexic](https://opendyslexic.org/) is a font created by [Abbie Gonzalez](https://abbiegonzalez.com/) to provide a more accessible font for users who live with Dyslexia. This is not the same as applying the Dyslexia support option under Accessibility settings, as it does not globally apply it like Accessibility does. 
* Other Fonts may be packaged in the client, based on licensing and availability. These are there for users to use at their preference. 

## Font by Area
In contrast to One Font, Font by Area allows users to fine tune which fonts apply to what areas of the client. The same options for each font area will appear as they did under One Font. 

By Default, Messages, Headings, and Navigation are set to 'Match Interface', while Interface is set to 'Scheme Default'.

<img width="1898" height="2146" alt="image" src="https://github.com/user-attachments/assets/b31edb86-5e32-4a79-b68a-4feb3c7d0852" />

* Messages - Chats, direct messages, and voice UI text areas
* Headings - Titles, section headers, and buttons.
* Navigation - The server bar, folders, and left and right sidebar spaces
* Interface - Settings, labels, and everything else. 

## Font Size
Font size is a simple, quick access toggle to change the size of the font on a simple scale. It is a percentage change that applies to all text globally. Default is 'Default'. 

<img width="1912" height="166" alt="image" src="https://github.com/user-attachments/assets/58f0f6d2-3e64-46ff-b123-7d467582c6e9" />

# Layout

<img width="2022" height="460" alt="image" src="https://github.com/user-attachments/assets/db84ad0f-3277-4550-8815-3036df1b21ff" />


## Lock Interface
This allows users to enforce the current sizes of the following UI elements to prevent accidental resizing and pin-toggling. It is a local-only setting and will not apply to clients on other systems.

Default is Off.

* Left and Right Sidebars
* Server Bar
* Folder Bar

## User separate DM and server sidebar layouts
When you move the left and right sidebars, or pin or unpin them, that behavior is shared in the Direct Messages and Server interfaces. When you toggle this setting on, it allows your client to persist different sizes and pin states for the left and right sidebars for when you're in Direct Messages and in Servers. 

Default is Off.

# Client Behavior
This area is to have the client determine how to act when you select the Close [X] and Minimize [-] buttons located in the top bar of the application (Windows on the right, MacOS on the left, Linux depends on the flavor). When you select one option, it will lock-out and prevent the other setting to take that option. 

<img width="2014" height="950" alt="image" src="https://github.com/user-attachments/assets/786d8cc0-4dfb-4c5d-8b42-5d639c0219e4" />

## To Tray
When you want the client to close it's Window but persist in the background, living in a tray icon when a user wants to bring it back to front in a window. 

Default is Close [X]

## To Toolbar
When you want to keep the client Window open but minimized and out of the way. 

Default is Minimized [-]

# Privacy & Security
Privacy & Security holds many of the core functional features that manage how Concord Voice presents you to other users, and how accessible you want to make you, the user, to other users. 

## Privacy 

### Protect Concord windows from screen capture 
This setting is used to let Windows or macOS (not available on Linux) to hide Concord Voice windows from screen capture capabilities. This is not always fool-proof, but provides a layer of protection to hide your client from accidentally being shared to other users by Concord Voice or other screen-sharing software. 

Default is Off.

### Who Can DM You
This setting is used to determine who can send you direct messages. You can select:
* No One - Direct Messages are virtually disabled for you, and no one can reach out to you directly. 
* Friends - Anyone who you've friended on the client is able to send you messages.
* Friends + Server - Anyone you've friended or users you share a mutual server with can send you messages. 
* Everyone - Anyone and everyone who finds you as a user can send you a message. Even with this enabled, its still kinda difficult to reach out to you unless you make yourself more easily findable; see 'Search Visibility' below.

Default is Friends + Server

### Allow Friends-of-Friends
This toggle allows you to, in addition to the setting above, also allow Second-Degree messages from Friends of Friends on your friends list. This is togglable only when the Friends and Friends + Server options are selected above. When No One is selected, it is force-toggled Off, and when Everyone is selected it is force-toggled on. 

> Important Note: This also expands the visibility of your Rich Presence feature, if you have it enabled, to these users, specifically when it is set to Friends tier. See 'Rich Presence' below for more info. 

Default is On.

### Auto-Accept Friend Request from Codes
By Default Friend Codes are the only way to send and receive friend requests, and the user who sends a friend code must manually accept all friend requests that come to them using that code. If users want to make the process more streamlined, they can choose to, by default, allow all friend codes sent to auto-accept any friend requests received via that code. 

Default is Off. 

### Who Can Send you Friend Requests
In addition to controlling direct message access, you can control who is allowed to send you Friend Requests, even if the sender has a Friend Code. This prevents the accidental leak of a Friend Code you shared from being used outside your intended audience. 

* No One - No one can send you friend requests, which effectively disables your ability to add new friends.
* Mutual Servers - Anyone part of a mutual server can send you a friend request.
* Everyone - Anyone with your friend code can send you a friend request.

Default is Mutual Servers

### Require Authentication before purging
When you attempt to purge messages using the Purge feature in Direct Messages and Servers where you have permission to manage your own messages, you will be asked to authenticate before you can purge. This prevents an attack where your account is taken over and the attacker attempts to delete your message content without your consent. 

There is also a secondary effect to this setting, where if you delete more than 15 messages in 30 seconds, or 100 messages in 24 hours, the next message you attempt to delete will also trigger an authentication. This is here to prevent a 'slow bypass' technique that allows an attacker to just use the delete message feature rapidly to simulate purging instead.

Default is On. 

### Allow Embedded Content
This controls what links are allowed to 'Embed' themselves for rich formatting inside of messages. This can be things like website thumbnails, link previews, and other content. Servers also have a server-level setting that manages this behavior as well. A Server set to On will not override a User's Off (blocks servers who allow embedded content), but a Server set to Off will Override a user's On (block users who allow embedded content). 

This setting does NOT apply to content from KLIPY or messages with attachments.

Default is Off. 

### Load GIFS from KLIPY automatically
Animated photos, known as .GIF files, are loaded automatically from our service provider, KLIPY. All traffic to and from KLIPY is through our servers, so your client, thus your device, isn't revealing your IP or other data to KLIPY. 

Default is On.

### Share GIF personalization with provider
To use some of the features of KLIPY, such as Recents, Concord Voice saves a unique identifier and provides that to KLIPY, our service provider. This identifier obfuscates and masks the user, and prevents exposing user-identifying information. Turning this off means your client will routinely rotate this identifier, making it difficult to track you individually across services. 

Default is On.

#### Personalization ID
In conjunction with sharing, you can see the ID directly. If you desire at anytime, you can rotate this key manually. 

### Search Visibility
Allows you to be found by more than just a friend code, which can be used to send you friend requests or direct messages. 
* Username
* Email
* Phone Number

## Rich Presence
Rich Presence is a feature that allows Concord Voice and third-party apps that connect with us to display your activity both inside of Concord Voice and other apps such as games. This adoption is based on the applications implementing rich presence features, but at a basic level, Concord Voice can potentially identify things like games and display them as your current activity to other users you want to see it.

### Share Rich Presence
Enables or disables this feature.

Default is On

### Server Voice
Allows you to set who can see when you're in a Voice Channel inside a server. Note that this is only visible to members of that server and friends who are members of that server. Additionally, they must have the privilege/right to see that Voice Channel on the server. Else, this does not appear. 

Default is Friends in server
Show details Defaults to Off.

### Private Call
Like Voice Channels in Servers, you can also broadcast when you are in a private call with a user or a group.

Default is Friends.
Show Details Defaults to Off. 

### Who can See Your Custom States
In addition to Rich Presence, you can set a custom status. This determines who can see this custom status in addition to your Rich Presence. 

#### Exceptions
This allows you to set exceptions to custom statuses and prevent certain Friends from seeing them. 

## System Permissions 
These are the permissions Concord Voice will ask your operating system for access. This is to enable certain core features from functioning. 

### Secure Storage 
This is the only permission which is required by Concord Voice to function. This is how we store your authentication tokens and secure keys, preventing them from being easily fetched and exposed by someone who may have access to your system without your consent. 

### Microphone
Required in order for people to hear you while in a Voice Call.

### Camera
Required in order for people to see you when you're in a Voice Call and activating your Camera.

### Screen Recording 
Required in order for you to share individual applications or your screen while in Voice Calls. 

### Notifications
Required if you want notified of incoming messages or calls when the application is not in focus. 

## Multi-Factor Authentication
Allows users to set up an additional layer of protection for their account's protection. MFA, as its abbreviated, makes it so you have to have your password plus one additional method to log into your account. People most commonly know it as a temporary one-time-password (TOTP) code that is generated by an application on your phone, but there are a few ways to establish MFA. 

* Hardware Keys - These are physical devices required to have possession of, and if configured, know an access code or PIN to in order to use for login. These are typically considered the most secure method of MFA as its an isolated device you must have physical possession over in addition to your password and device with the app.  
* Platform Authenticator - These are authenticators that are typically tied to your host's operating system, like Windows Hello, Apple Face ID or Touch ID, etc. These will likely require some form of biometrics in order to use. 
* Authenticator App.- The trusted workhorse for the vast majority of people, these generate temporary one-time passwords (TOTP) every thirty seconds. You can scan a QR code or manually paste the code to gain access. In addition to setting this mode up, you will be given Backup Codes that can be used as an emergency method to gain access to your account.

> Please ensure you save and secure your copies of the backup codes to have in an emergency, such as losing access to your authenticator app or device it is on. 

* Email / SMS - Not recommended, but better than nothing. Concord Voice will not allow users to activate this form until another form above is already active. It is generally agreed upon in cybersecurity that emails and text messages being used for authentication aren't actually considered real forms of MFA. 

> SMS/Text Messages are currently not available just yet as we work to get working with a provider. This takes a bit more time than you think, with lots of legal hurdles regarding sending text messages and carrier rules that differ based on country. 

### Email / SMS Additional Settings
To combat this being a potentially vulnerable means of getting access to your account, there are two settings we provide, which can reduce exposure.

* Recovery only - Limits the use of Email/SMS codes to the use of account recovery, however, they won't be used for login or sensitive actions. 
* Hardened Mode (COMING SOON) - Enforce the use of BOTH Email and SMS codes instead of just one or the other. This makes the use of email and SMS a bit more secure, since it needs both forms. Attackers would then need to both compromise your email account and your phone or phone number. 
* Back Email - Similar to Recovery only above, a backup email is just for the use of recovering an account if both the account and email it is associated to is compromised. 

### Recovery Key
Recovery keys are your last resort to gaining access back to your account when all else fails. If you fail to maintain it along with any other method to your account, you may lose access to your message history or even be permanently locked out of your account. 

### Trusted Devices
Allows you to set a trusted device that has elevated privilege to recover your account should you be locked out. 

### Recovery Circle
You can choose to distribute your recovery key amongst your friends list. This technique is known as Shamir's Secret Sharing, which creates a trusted circle that share pieces of your recovery key that your friends then encrypt. In order to protect it from misuse, you need a minimum of two (2) people in this circle, but can have as many as seven (7). The more in the circle, the less likely the key is lost due to users losing their own access. Each has their own share of the key, and would take multiple members to reassemble it. 

When using it to recover your account, the users will receive a notification asking them to verify the recovery of your account and you are recovering it. 

## SSO Security
Single Sign-On, or SSO, is when you use Apple or Google to login to Concord Voice. 

* Trust SSO provider verification - If you enable this, it will allow you to bypass MFA when you login with Apple or Google.

Default is Off.  
> We highly recommend keeping this disabled, and only enable it if you enforce MFA with your provider's account.

* Require SSO for sign-in - If off, it allows passwords to be used to login to the account. If on, it forces the use of SSO to sign into the account. 

Default is On if you originally created your Concord Voice account with Google or Apple. Default is Off if you did not. 

## Activity History 
Allows you to keep a self-only timeline of Rich Presence activity for you to audit at anytime. 

> Currently this feature is paused and will be released at a later date. 

## Active Sessions 
Shows you devices that are actively logged into your account, including a semi-masked IP address to identify hosts you may not be familiar with. 

### Session Revocation
* Secure - Authentication is required to revoke sessions under most circumstances to prevent account takeovers and lockouts. 
* Simple - Authentication isn't required to revoke sessions except under rare circumstances. 

### Revoke All Sessions
Allows you to, in a single button, revoke all active sessions.

> Warning: Revoking your individual session or all sessions will log you out of the client you are currently in as well. Use this at your own risk!

## Past Sessions
Shows you past sessions on your account over the last 30 days to audit any unknown or suspicious activity. 
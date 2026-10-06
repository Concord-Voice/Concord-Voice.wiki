Use Privacy & Security to choose who can contact you, what others can see, and how you protect your account.

**Default rollout:** The stated Friends-of-Friends, incoming friend-request, server-voice detail, and private-call defaults are planned for new settings. Older builds can differ. Existing saved choices remain yours.

## Privacy

### Protect Concord windows from screen capture

On Windows and macOS, Concord Voice asks the operating system to keep its main window and picture-in-picture call windows out of screen captures. Some capture methods can still record them, so check your share preview before you go live. This control is unavailable on Linux.

Default is Off.

### Who Can DM You

Choose who can send you direct messages (DMs):

* **No One** - Nobody can start or continue a DM with you while this is selected. Existing conversations stay in your history.
* **Friends** - People you have added as friends can DM you.
* **Friends + Server** - Friends and people in a server you share can DM you.
* **Everyone** - Anyone who can find or otherwise identify your account can try to DM you. Search Visibility below controls whether you appear in ordinary search.

Default is Friends + Server.

### Allow Friends-of-Friends

Turn this on to allow eligible friends of friends to DM you when Who Can DM You is set to Friends or Friends + Server. No One forces this Off. Everyone already permits those messages. When Rich Presence is shared with Friends, this can also expand who sees it.

Default is On.

### Auto-Accept Friend Request from Codes

A friend code gives someone a way to request you as a friend even without a shared server. By default, you review and accept that request yourself. Turn on auto-accept if you want requests made through your code accepted for you. No One under Who Can Send You Friend Requests still blocks incoming requests.

Default is Off.

### Who Can Send You Friend Requests

This controls incoming requests. You can still send a request to someone whose settings allow it.

* **No One** - Other people cannot send you friend requests, including through a friend code.
* **Mutual Servers** - Someone in a server you share or with an accepted friend in common can send a request. A valid friend code also works without either connection.
* **Everyone** - Someone who knows your exact username, user ID, or friend code can send a request. Search Visibility still controls whether ordinary search shows your account.

Default is Mutual Servers.

**Status:** The mutual-friend and friend-code exceptions are planned with the friend-request update. Older builds may use a narrower gate.

### Require Authentication before purging

When this is on, Concord Voice asks you to authenticate before you bulk-purge your messages in DMs, group chats, or servers where you have purge permission. A separate safety limit slows repeated single-message deletes: after 15 in 30 seconds or 100 in 24 hours, confirm with multifactor authentication (MFA) or wait for the window to end.

Default is On.

### Allow Embedded Content

Turn this on to load link previews and other embedded content in messages. Turn it off to show links as text. In a server, previews load only when both your setting and the server's setting allow them. Either side can turn them off. Moderators with Manage All Messages can also suppress an embed on an individual message. This setting does not apply to KLIPY GIFs or message attachments.

Default is Off.

### Load GIFs from KLIPY automatically

Turn this on to load GIFs automatically through Concord Voice's KLIPY proxy. Your device does not make the GIF request directly to KLIPY.

Default is On.

### Share GIF personalization with provider

Concord Voice stores a rotatable value on your device. Its server combines that value with your account ID to make a different ID for KLIPY. KLIPY does not receive your account ID or the value shown in Settings. Leave personalization on for features such as Recents. Turn it off to use a temporary value that changes about every 30 minutes. Recents will be unavailable. A stable provider ID can still link activity, so this is a privacy choice, not an anonymity guarantee.

Default is On.

#### Personalization ID

Settings shows the rotatable value your device sends to Concord Voice, not the ID KLIPY receives. You can rotate it manually whenever you like.

### Search Visibility

Username search is available when you turn it on. You may also see Email and Phone number toggles in Settings, but account search does not use them yet. Those methods are planned:

* Username
* Email
* Phone number

Each is Off by default. A planned update will let someone who shares a server or an accepted friend with you find you through Add Friend even with username search Off, unless you set incoming friend requests to No One. A valid friend code gives someone a way to request you without either connection once the friend-request update ships. Search Visibility does not override Who Can Send You Friend Requests.

## Rich Presence

Rich Presence lets you choose who sees your activity in Concord Voice, such as a server voice session or private call.

### Share Rich Presence

Turn Rich Presence on or off.

Default is On.

### Server Voice

Choose who can see that you are in a server voice channel. Viewers must also be allowed to see that channel. Show details can include the channel and server name.

Default is Friends in server. Show details defaults to Off.

### Private Call

Choose who can see that you are in a private call: Off, Friends, or Servers. Servers lets people in a server you share see that a private call is happening. Show details can include the participant count for group calls, but never participant names.

Default is Friends. Show details defaults to Off.

### Who Can See Your Custom Status

Choose who can see the status you write for yourself.

#### Exceptions

You can hide your custom status from selected friends.

## System Permissions

Concord Voice asks your operating system for these permissions when a feature needs them.

### Secure Storage

Secure Storage is required to keep login tokens and encryption keys safe on your device.

### Microphone

Allow this so people can hear you in a voice call.

### Camera

Allow this so people can see your camera video when you turn it on.

### Screen Recording

Allow this to share an application or your screen in a voice call.

### Notifications

Allow this to get desktop alerts for messages and incoming calls.

## Multifactor Authentication

Multifactor authentication (MFA) adds another check when you sign in or perform a sensitive action. You can choose from these methods:

* **Hardware key** - A physical security key you have with you. It may ask for a PIN or another local check.
* **Platform authenticator** - A built-in passkey method supplied by your device or operating system. It may ask for a PIN or biometric check.
* **Authenticator app** - An app that generates a time-based one-time password, usually a new code every 30 seconds. Scan the QR code during setup, then use the current code when you sign in. Save your backup codes somewhere safe in case you lose access to the app.
* **Email / SMS** - Weaker options, so start with a security key, platform authenticator, or authenticator app. Concord Voice requires a stronger method before you can activate email codes. SMS is not available yet.

### Email / SMS Additional Settings

* **Recovery only** - Use email codes for account recovery, not ordinary sign-in or sensitive actions.
* **Hardened Mode (planned)** - Require both email and SMS codes when this option becomes available.
* **Backup Email** - Set another email address for account recovery if you lose access to the address on your account.

### Recovery Key

Your recovery key is a last resort for regaining access. Store it somewhere safe. If you lose it along with your other recovery methods, you may lose message history or access to your account.

### Trusted Devices

Choose a device you trust to help recover your account if you are locked out.

### Recovery Circle

Concord Voice splits your encrypted-message private key into shares and encrypts one share for each trusted contact. Choose two to seven contacts, then set how many must help restore the key. At least two are required. No single contact can reconstruct the full key alone.

## SSO Security

Single sign-on (SSO) lets you sign in with Apple or Google.

* **Trust SSO provider verification** - When enabled, this lets a sign-in through that provider bypass Concord Voice's MFA check. Keep it off unless you have strong MFA on the provider account.

Default is Off.

* **Require SSO for sign-in** - When on, you must sign in through the linked SSO provider rather than with a password.

Default is On if you created the account with Google or Apple. Otherwise, it is Off.

## Activity History

A private timeline of your Rich Presence activity is planned. This feature is currently paused.

## Active Sessions

Review devices that are signed in to your account. Revoke a session you do not recognize.

### Session Revocation

* **Secure** - Concord Voice asks you to authenticate when you revoke sessions under certain circumstances.
* **Simple** - Authenticate once, then manage sessions without repeating the check for a short period.

### Revoke All Sessions

Revoke every active session with one action. This includes the session you are using now, so Concord Voice will sign you out.

## Past Sessions

Review recent session activity for a device or sign-in you do not recognize.

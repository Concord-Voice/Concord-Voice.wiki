Use Privacy & Security to choose who can contact you, what others can see, and how you protect your account.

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

Turn this on to allow eligible friends of friends to DM you when Who Can DM You is set to Friends or Friends + Server. No One forces this Off. Everyone already permits those messages. When Rich Presence is shared with Friends, this expands who sees it to Friends-of-Friends as well.

### Auto-Accept Friend Request from Codes

A friend code lets someone request you as a friend when your incoming-request setting allows it. By default, you review and accept that request yourself. Turn on auto-accept if you want eligible code requests accepted for you. No One under Who Can Send You Friend Requests still blocks incoming requests.

You can still manually enable or disable Auto-Accept when you generate friend codes to share, so this is not permanent via this setting only.

Default is Off.

### Who Can Send You Friend Requests

This controls incoming requests. You can still send a request to someone whose settings allow it. Sending a Friend Code to someone does not guarantee the request makes it back to you, as it will still be dictated by this setting.

* **No One** - Other people cannot send you friend requests, including through a friend code.
* **Mutual Servers** - Someone in a server you share can send a request. 
* **Everyone** - Someone who can search you based on your search visibility, shares a mutual server, is in a mutual group DM, or has a friend code can send a request. Search Visibility still controls whether ordinary search shows your account.

### Require Authentication before purging

When this is on, Concord Voice asks you to authenticate before bulk-purging messages in a DM or group chat. Repeated single-message deletes and large self-purges in servers can also trigger an identity check before more messages are deleted. Depending on your account and the server's rules, that check may use multi-factor authentication (MFA) or your password. This helps reduce the risk of malicious actors purging your account during account takeovers (but is not fool-proof).

Default is On.

### Allow Embedded Content

Turn this on to load link previews and other embedded content in messages. Turn it off to show links as text. In a server, previews load only when both your setting and the server's setting allow them. Either side can turn them off. Moderators with Manage All Messages can also suppress an embed on an individual message. This setting does not apply to KLIPY GIFs or message attachments.

Default is Off.

### Load GIFs from KLIPY automatically

Turn this on to load GIFs automatically through Concord Voice's KLIPY proxy. Your device does not make the GIF request directly to KLIPY, so your IP and host's information isn't exposed.

Default is On.

### Share GIF personalization with provider
Turn this on to use one ID for GIF browsing and sharing. That ID connects GIFs you share to your Recent list. Concord Voice creates it from the Personalization ID shown below and your account ID. KLIPY receives neither of those original values. Turn this off to use a temporary ID for GIF browsing. It changes about every 30 minutes, and the Recent tab is unavailable. KLIPY can still connect requests that use the same temporary ID.

Default is On.

#### Personalization ID

Think of this as the reset handle for your GIF history. Concord Voice uses it to make the separate ID KLIPY sees. Rotate it to start a new Recent list. Rotating does not ask KLIPY to delete activity tied to the old ID. Turn personalization off, and Concord Voice keeps your saved ID on this device, but stops using it for GIF browsing, and instead the ID shown here becomes a different, temporary ID that changes about every 30 minutes. If you turn personalization back on, Concord Voice uses your _originally_ saved ID again.

### Search Visibility

Turn on Username search if you want others to find you by username. 
> Note: The Email and Phone number switches do not make accounts searchable at this time. Search Visibility does not override Who Can Send You Friend Requests.

## Rich Presence

Rich Presence lets you choose who sees your activity in Concord Voice, such as a server voice session or private call.

### Share Rich Presence

Turn Rich Presence on or off.

Default is On.

### Server Voice

Choose who can see that you are in a server voice channel. Viewers must also be allowed to see that channel. Show details can include the channel and server name.

The default audience is Friends in server.

### Private Call

Choose who can see that you are in a private call: Off, Friends, or Servers. Servers lets people in a server you share see that a private call is happening. Show details can include the participant count for group calls, but never participant names.

Show details defaults to Off.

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

## Multi-factor Authentication

Multi-factor authentication (MFA) adds another check when you sign in or perform a sensitive action. You can choose from these methods:

* **Hardware key** - A physical security key you have with you. It may ask for a PIN, biometrics, or another local check.
* **Platform authenticator** - A built-in passkey method supplied by your device or operating system. It may ask for a PIN or biometric check.
* **Authenticator app** - An app that generates a time-based one-time password (commonly referred to as TOTP), usually a new code every 30 seconds. Scan the QR code during setup, or copy-and-paste the key directory into your app, then use the current code when you sign in. Save your backup codes somewhere safe in case you lose access to the app.
* **Email** - A weaker option than a security key or authenticator app. Concord Voice requires a stronger method before you can activate email codes.

### Email Additional Settings

* **Recovery only** - Use email codes for account recovery, not ordinary sign-in or sensitive actions.
* **Backup Email** - Set another email address for account recovery if you lose access to the address on your account.

> SMS functionality is currently not available at this time. Mainly, lots of regulations tied to text messaging protections and laws that prevent spam, and they differ from country-to-country.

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

Default is On if you created your Concord Voice account with Google or Apple. Otherwise, it is Off.

## Active Sessions

Review devices that are signed in to your account. Revoke a session you do not recognize.

### Session Revocation

* **Secure** - Concord Voice asks you to authenticate when you revoke sessions under certain circumstances to reduce account takeover risk.
* **Simple** - Authenticate once, then manage sessions without repeating the check for a short period, which is slightly less protective but still can reduce risk of account takeovers.

> Note: If you revoke your currently active session, Concord Voice will immediately sign you out, requiring you to login again.

### Revoke All Sessions

Revoke every active session with one action. This includes the session you are using now, so Concord Voice will sign you out.

## Past Sessions

Review recent session activity for a device or sign-in you do not recognize.

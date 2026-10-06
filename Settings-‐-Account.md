Here you can change your account settings and choose what other people see on your profile.

## Profile Information

### Avatar

Your avatar is the photo beside your name. By default, Concord Voice makes one from your username's first initial and your current color scheme. Free accounts can upload a PNG, JPEG, or WebP image up to 5 MiB. The Premium policy allows up to 8 MiB where available.

> Animated avatars and larger uploads are planned for subscribers.

### Profile Banner

Your banner is the wide image across the top of your profile. Free accounts can upload a PNG, JPEG, or WebP image up to 5 MiB. The Premium policy allows up to 8 MiB where available.

> Animated banners and larger uploads are planned for subscribers.

### Username

Your username is the stable name people use to identify you. Free accounts can change it once every six months. Paid accounts can change it every three months. Your display name gives you something you can change in the meantime.

**Status:** These calendar-month cooldowns are the planned policy. Older builds use fixed 365-day and 91-day waits. Your account shows the next eligible date that its current build enforces.

#### Why time-gate and limit username changes?

A cooldown makes rapid impersonation harder by limiting how often someone can switch usernames. Paid accounts have a shorter cooldown under our planned subscription policy. Payment alone does not prove someone is trustworthy. This is one layer in a broader abuse-prevention system.

### Display Name

You can change your display name at any time, even while your username is on cooldown. People see it in messages, calls, and member lists. Your username stays on your profile.

### About

A short space to tell people about yourself. Please be nice.

### Links

A way to connect to people off-platform. You can share links to your social media, GitHub, and more!

> These links are not vetted, so please use them at your own risk. If something doesn't look familiar or trustworthy, don't click it!

## Change Password

Enter your current password and your new password twice to change it.

## NSFW Content Access

The age check is active in the beta, but server-level NSFW content labels and access rules are still planned. Your device checks the birthday you enter and sends signed eligibility results, not the date itself. Check the date before you confirm: a result under 16 disables the account and ends its sessions. Ages 16–17 cannot turn on the NSFW preference. Adults can save it ahead of the content features.

### I'm worried about sharing my personal data, like Date of Birth

Completely understandable! You do not need to enter a birth date to create an account or use ordinary channels. If you choose to enter one for this setting, your device checks it locally. The server stores two signed yes/no results: whether you meet the account's minimum age and whether you are old enough for NSFW access. It does not store your birthday.

Concord Voice cannot read end-to-end encrypted message, attachment, voice, or video contents in transit. The service still handles delivery metadata, and server owners and moderators manage their communities.

Read [how Concord Voice checks age without storing your birthday](https://concordvoice.com/blog/proving-youre-old-enough-without-proving-who-you-are/) for more detail on the current check and what we are still planning.

#### No, show me the code!

You can find the specific code that manages the DoB functionality in the following files:

* [NsfwContentGate.tsx](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/client/desktop/src/renderer/components/Settings/NsfwContentGate.tsx#L39)
* [evaluateAge.ts](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/client/desktop/src/renderer/services/system/ageClaim/evaluateAge.ts#L18)
* [ageClaimService.ts](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/client/desktop/src/renderer/services/system/ageClaim/ageClaimService.ts#L95)
* [age/handler.go](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/services/control-plane/internal/age/handler.go#L66)
* [table schema - migration 000069](https://github.com/Concord-Voice/Concord-Voice/blob/89d6e7d31e8b7712a89d40d285728b9f8d7202e3/services/control-plane/migrations/000069_age_verification.up.sql#L8) _(this number was a WILDLY ironic coincidence, I swear)_

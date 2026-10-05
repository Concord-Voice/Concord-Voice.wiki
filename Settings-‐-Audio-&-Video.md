# Audio & Video
This section of settings is the real meat and potatoes of Concord Voice. Here you customize your audio and video experience with as little or as much control as we can currently offer.

## Device Configuration
Allows you to set what devices you want audio and your webcam to flow through. You also have the option to test each one of these devices to ensure it is functioning correctly. 

### Input
This is your microphone, and is used to send data into your computer and out to others. 

Default is System Default.

### Output
This is your speakers, headphones, or earbuds, and is used to receive data input from others and output to you. 

Default is System Default.

### Camera
This is the video camera you will use when streaming a visage of your physical form (typically a webcam). Astral projections may or may not render correctly. 

Default is System Default.

## Audio Configuration 
Audio Configuration can be done in either a basic settings format, where we've preconfigured profiles for you to make things as simple as moving a slider and picking a toggle here and there, or advanced settings, where you gain maximum control over your transmission.

### Basic Settings

#### Quality 
There are a total of seven presets of quality for Concord Voice, four of which are free and three are tied to a subscription. 

Feel free to adjust the slider to determine what works best in terms of performance vs quality. Performance goes more left, while quality slides to the right.

Default is Standard - 96 kbps.

#### Processing 
* Noise Cancellation - Used to actively filter out background noise as to isolate your voice and not send sounds from around you. Default is On.
* Echo Cancellation - Used to prevent 'back feeding' audio coming from your own speakers, which specifically occurs when a user in your channel speaks and your microphone accidentally picks up their voice, thus sending that back to the users in your voice channel. This simulates an echo for everyone else. Default is On. 
* Auto Gain Control - This setting automatically adjusts how much 'energy,' or gain, is in your voice, which changes how loud others perceive you are. This is useful if you have a stationary microphone and move around your space a bit, which then allows the client to compensate by making you louder or softer based on positioning. The drawback is that it also can amplify unintended sounds, and suddenly approaching your mic after being far away might not give it time to adjust down. It's also known to just making itself super sensitive in an attempt to pick up any noise when there are prolonged silences, tho features like DTX tend to negate this at least a little. Everyone should test individually to determine the best fit for their acoustics and setup. Default is Off. 
* Input Noise Gate - Very useful, especially when paired with Noise Cancellation. This is essentially an 'auto-mute' feature, which enforces a gate that turns your mic on and off once a certain amplitude (or loudness) threshold is achieved, denoted in something called [decibels relative to full scale](https://en.wikipedia.org/wiki/DBFS), or dBFS. When you talk, you register a certain dBFS level. As you do, you can use that level to make a determination on approximately what is the minimum amplitude your voice comes through, then set that number as your gate. This prevents softer sounds, background noise, and things like taps from coming through your mic, supplementing as Noise Cancellation. When enabled, you will see the Gate Threshold slider appear below it so you can set the gate level. Default is Off, because we encourage users to turn it on and test first. 
> Please note that dBFS is technically a negative, so if you want a higher threshold, you go closer to zero (0) dBFS. If you want a lower one, go closer to negative-eighty (-80) dBFS. Default is Off. 
> Note: This setting is always thrown a bit off with Auto Gain Control, as adjusting gain can make your dBFS go up and down. 
* Boost Quiet Users - This setting allows those receiving audio to boost that incoming audio if it falls under a certain threshold, almost opposite of a Noise Gate. You can adjust this setting to ensure that users who fall below a certain dBFS get boosted to a more comfortable level so you can still hear them. This is great for users who might be quiet sometimes, but you don't want to constantly tinker with the volume sliders on their profile. When enabled, a Boost Threshold will appear, which you can adjust when to apply the threshold (when a user gets too quiet to hear). Default is Off. 
> Note: This setting can be a bit buggy still. Please provide us feedback about using it! 

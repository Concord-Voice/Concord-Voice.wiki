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

### Advanced Settings
We will only cover what changes with advanced settings and will not rehash anything that basic settings have already covered. 

#### Quality
Quality now because a basic bit-rate slider for your audio, but the same level of bit-rate tiers apply. Adjust based on your bit-rate needs!

#### Processing
Nothing changes with this section, and it remains the same as Basic Settings. Please reference above.

#### Opus Codec
Concord Voice leverages the famous opus codec for real-time audio streaming and processing. Here, you can find settings that tweak how its implemented.

* Music Mode - This setting requires a subscription to active, as this mode enforces 'wide open' bit-rate and maximum quality on the client, and optimizes the client to pick up instruments and other sounds instead of just isolating the human voice. 
* Adaptive Frame Size (AFS) - Frames are used to segment up your voice audio into consistent, or static, streams. When AFS is set to on, Concord Voice will constantly assess your device utilization and network conditions, then adjust the frame size from 20ms (10ms for subscribers) to 60ms depending on packet loss, latency, and bandwidth. Frames are essentially a bundle of audio samples that you generated by talking, packaged up and sent approximately every frame interval in milliseconds. The lower the size, the lower latency and slightly better quality (both with a diminishing return), but higher resource and bandwidth utilization due to more packets flying out of your system. Default is On.
* Frame Size (ptime) - In conjunction with AFS, you can set frame size. If AFS is on, this is a preferred setting, and Concord Voice will do its best to maintain it. If AFS is off, this is a enforced setting, and it won't be changed.  Default is 20ms, whether or not AFS is on. 
* Silence Detection (DTX) - When you fall silent for a period of time, instead of sending packets with no sound, Concord Voice will assess the silence and engage DTX, which lets other clients know you're still alive with a consistent heartbeat interval, but you're not transmitting any sound. This uses less bandwidth and can reduce resource utilization, but some users might find it has a small sub-second delay in reinitializing your mic when you speak again for the first time after it triggers, potentially causing the very first slice of your words to cut off. Default is On.
* Mic Channel Mode - This setting applies how your microphone should broadcast, either in mono or stereo. Mono means that it is a single, unified audio channel, so when someone receives you speaking, it is applied equally to their left and right speakers (assuming most people have a simple stereo speaker or headset they use.) If you have a high quality microphone or multi-mic setup, you might have more than a single channel that your mic outputs to, thus, you can leverage Stereo instead, causing your voice to come in based on how the different channels perceived you, which can cause 'directionality' if its not balanced. Its recommended to keep this on Mono unless you have a specific use case. Default is Mono. 

#### Error Correction & Reliability
* In-Line Forward Error Correction (FEC) - If you are on a questionable connection, there is a chance that your packets might be lost while streaming your audio. When this happens, you might cut off or come in garbled for the other users. FEC is a 'safety net' to help assist if this occurs, where every packet includes both your frame from now plus a lower-quality copy of the frame you just sent. If the frame you just sent is lost, the next incoming frame has a basic copy on it that the recipients' clients will do its best to reassemble coherently. This shifts your bit-rate to slightly to reduce the potential impact when there isn't much data on the frames you're sending or the frames you just sent. Users may want to turn this off if they have a reliable connection and want to have a minor reduction in their bandwidth, while also having a minor improvement in their audio quality to other users. This is because FEC takes up a little bit of that frame's room that it would have otherwise used for itself, reducing the total amount of 'data' that can stored, thus reducing quality. Default is On.
* Grant FEC Headroom - If you want to maintain FEC as a safety net while minimizing the loss in audio quality, you can enable this feature to allow the Client to increase its bit-rate slightly to compensate for the additional size of the FEC's backup frame it appends to your current frame. This increase is only about a few kbps, so don't expect major improvements over disabled. Default is Off. 
* NACK (Retransmission) - A more old-school form of preventing data loss which can cause voices to cutoff or garble, NACK resends packets that are lost when they are requested. This adds latency but can improve reliability more if FEC just isn't cutting it for your environment. Default is Off. 

#### Transport 
* Quality of Service for Audio - Quality of Service (QoS) is a way for your networks, orchestrated by your router, to prioritize specific kinds of traffic as a means of ensuring it gets there as quick as possible. This is vital for latency-sensitive applications, include real-time media like Concord Voice. There isn't a guaranteed way for us to let your router know we are important and are a real-time service, but we do tag our packets from the client following a network standard called [Differentiated Services Code Point (DSCP)](https://en.wikipedia.org/wiki/Differentiated_services) tags. These tags are essentially little hints that the client gives to your computer, which then passes those hints off to your network. Those hints are intended to say 'hey, I'm important and here's my special hall pass, can I go first?' It is fairly inconsistent if a router will accept this behavior or ignore it, and it is known that many internet service providers outright strip DSCP tags from traffic once it hits their boundary, but it none the less _could_ help so we included it. We use RFC's 2474, 2597, and 5127 to specify what kind of tag is applied base on three profiles: Low (DF), Default (AF41), and High (EF). Default is set to Default (AF41).

## Video Configuration 
Video Configuration can be done in either a basic settings format, where we've preconfigured profiles for you to make things as simple as selecting a drop down, picking a toggle here and there, or advanced settings, where you gain maximum control over your video streams.

### Basic Settings

#### Camera 
* Camera Preset - Specifies the resolution and frames per second your camera streams at. Free users are limited to 720p at 60fps, while subscribed users can set up to 4k. 
* Automatic Camera Bitrate - Concord Voice will adjust the bitrate based on your resolution, framerate, and codec encoding your camera stream. You can turn this off to manually adjust, tho changing this can have impact on performance and quality. Default is On. 

#### Screen Share
* Resolution - Specifies the default resolution your screen shares will broadcast at.
* Frame Rate - Specifies the default frames per second your computer will stream at the given resolution above. 
> Note: Free users are limited to 1080p at 30fps, or 720p at 60fps. Subscribed users can stream at whatever their computer is capable of, up to a maximum bitrate. Streaming at a resolution or frame rate that exceeds the bitrate cap can result in degraded stream quality. Cap is designed to handle up to 4k at 60fps. 

* Content Type - Concord voice will attempt to optimize the encoding process based on the type of content that is being streamed. Auto will attempt to guess the type of content based on the frequency of shifts, where Motion or Static optimize for their respective styles. Default is Auto. 
Automatically tune into screen shares - When this setting is enabled and you join a voice channel with active screen shares ongoing, Concord Voice will automatically tune into all of them at join, so the streams will begin immediately for your viewing. You can still manually tune out of any and all streams once you join. Default is Off. 

### Advanced Settings 
We will only cover what changes with advanced settings and will not rehash anything that basic settings have already covered. 

#### Congestion Priority - Similar to Content Type, Concord Voice will attempt to prioritize either quality of stream of smoothness of stream under less-than-favorable conditions that limit your ability to have both. 

#### Codec & Hardware
Under Codec & Hardware, you can view what active codecs are in use by your client and whether they are hardware or software, as well as all available ones your client can use. These are based on your host, and will change device from device. 

* Enable HDR - Enforces whether Concord Voice will prioritize codecs with HDR support or not. When on, if your available codecs that support HDR are software-based and you have Hardware Acceleration turned on, HDR will override Hardware Acceleration and prefer the first available HDR-capable codec to stream with, ignoring you non-HDR codecs that can be done. If your device does not support HDR, this setting will be disabled. Defaults to Off.
> Note: If Concord Voice detects you have HDR capability, it will always attempt to prioritize HDR-supported codecs for streaming. Users who do not support HDR but are tuned into an HDR stream will automatically have their streams downscaled to SDR, with no need for intervention. Vice-versa, users with HDR tuned into an SDR stream can have their streams upscaled, but not always, by their operating system, which can cause contrast issues. 
 
* Video Codec - Allows you to set a preference as to which codec your system will use. By Default, Concord Voice has a prioritization schedule of AV1 > VP9 > AVC/H.264 > VP8. If you have Hardware Acceleration turned on, it will default to Hardware first and exhaust that order before reverting to Software and restarting the order of prioritization. We have plans to support more codecs in the future. Default is set to Auto. 
> Note: Even if you set a preferred codec, Concord Voice will prioritize the 'codec floor', which means that your preference will be honored if all users can accept it, however, if a user does not support your codec (meaning they can't decode your streams) your client will automatically check the codec floor for the next best available codec and begin streaming via that codec instead. 

* Support SVC - Scalable Video Coding (SVC) is a technique where your device will take a single stream, encoded at full quality, then break it into smaller parts using what are essentially 'bookmarks' in each frame. When those reach the server, the server understands the different bookmarks (even tho it can't see the frame itself because it is encrypted), which then a user who tunes in has their client negotiate a quality level. If that client doesn't want the full quality for whatever reason, they can choose to subscribe to only bookmark 1 or bookmarks 1 and 2, leaving bookmark 3 alone. This allows them to receive a lesser quality stream, reducing decoding burden and bandwidth consumption for that client, while having little impact on the streaming user as it is only having to deal with a single stream. Default is On. 
> Note: Its highly recommended to keep this option enabled to improve performance for yourself and everyone when you are streaming an SVC-supported codec like AV1 or VP9. 

* Support Simulcast - Similar to SVC, Simulcast also provides layers in which users can negotiate with the server, however, it is more costly, as it uses a more brute force method of encoding three simultaneous streams at three layers of quality. While it doesn't equate to three-times the impact, it can still add more overhead and resource utilization compared to SVC. However, it does still improve user experience for all participants tuning in, as it allows them to still negotiate a quality level that best suits them. Recommended for most on modern hardware to keep on, but older generations, roughly anything older than 2018, is subject to testing. It's also important to note that Simulcast is only applied to H.264 and VP8 codecs, which are a lower scheduling priority than AV1 and VP9 (the two of which are extraordinarily common on today's hardware). AV1 and VP9 use SVC, which is far more efficient for everyone. Default is On. 
* Hardware Acceleration - When enabled, allows Concord Voice to use hardware like your GPU, or graphics card, to improve encoding and decoding operations for video streams, which are far more efficient than software based ones that leverage your CPU instead. Highly recommended to keep on. Default is On. 

#### Bandwidth 
* Automatic Bandwidth - Allows Concord Voice to automatically set the bandwidth of your video streams, which are based on your resolution, frame rate, and codec combination. The tooltip below references what to generally expect on bandwidth utilization based on those settings. Turning this off will allow you to set your own bitrate, up to a maximum of 5 Mbps for Free Users. 
> Note: While you may increase your bitrate higher than the recommendation, it may or may not result in any noticeable difference, but could impact your performance. Likewise, setting it too low can drastically alter stream quality. It's recommended to increase or decrease the resolution and/or frame rate before adjusting bitrate in either direction as a means to control quality and performance. 

#### Transport 
* Quality of Service for Camera/Screen Share - Quality of Service (QoS) is a way for your networks, orchestrated by your router, to prioritize specific kinds of traffic as a means of ensuring it gets there as quick as possible. This is vital for latency-sensitive applications, include real-time media like Concord Voice. There isn't a guaranteed way for us to let your router know we are important and are a real-time service, but we do tag our packets from the client following a network standard called [Differentiated Services Code Point (DSCP)](https://en.wikipedia.org/wiki/Differentiated_services) tags. These tags are essentially little hints that the client gives to your computer, which then passes those hints off to your network. Those hints are intended to say 'hey, I'm important and here's my special hall pass, can I go first?' It is fairly inconsistent if a router will accept this behavior or ignore it, and it is known that many internet service providers outright strip DSCP tags from traffic once it hits their boundary, but it none the less _could_ help so we included it. We use RFC's 2474, 2597, and 5127 to specify what kind of tag is applied base on three profiles: Low (DF), Default (AF43/AF42), and High (EF). Default is set to Default (AF43/AF42).
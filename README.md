# BYD Destroyer Suite

I drive a BYD Destroyer 05. It only has Android 10  (Dilink 3.0), a very old version that limits what apps can do, and it has no Google services. So I make my own apps for it, and patches for the ones I missed, and I made sure they work properly on it. They're free, and they work with each other.

Everything here has only been tested on my own car, a BYD Destroyer 05 (DiLink 3.0, Android 10). I'd like to support other cars too, but I need your help for that: [send me your car's logs](https://github.com/darkfakinaway69/BYD-Destroyer-Services#get-your-car-supported).

## Apps

All five apps are made with Kotlin and have a [Rust](https://www.rust-lang.org/) core. You can use them in English, Español, Русский, 简体中文, Português (Brasil), ไทย and Bahasa Indonesia.

[Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant) is a voice assistant that runs on Gemini with your own API key. It has seamless voice commands for music: ask for a song and it plays in the background, or tell it to pause or skip. For that, use my YouTube Music and Spotify patches below. It also tells you the weather, and it can change the car climate if you have Services.

<table>
<tr><th>Neural</th><th>Neural: Destroyer (Cosmos black)</th><th>Material</th></tr>
<tr>
<td><img src="pictures/assistant-neural.webp" alt="Assistant in the Neural style"></td>
<td><img src="pictures/assistant-destroyer.webp" alt="Assistant in the Neural Destroyer style, Cosmos black"></td>
<td><img src="pictures/assistant-material.webp" alt="Assistant in the Material style"></td>
</tr>
</table>

[Services](https://github.com/darkfakinaway69/BYD-Destroyer-Services) reads the car: battery, fuel, range, tyres. It also controls the climate and learns how much the car really uses. Most of the other apps get their car data from it, so install this one first.

![Services showing battery, fuel, gear, range and tyre pressure](pictures/services-2.png)

[Launcher](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher) is a home screen with cards for the car, radio, camera and the Assistant. It also has a new, fast split screen: two apps open side by side at once, and you drag the bar between them to change their sizes.

![Home screen with cards for the car, radio, camera and assistant](pictures/launcher.webp)

[Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera) takes photos, videos and time lapses with the dashcam. It's for fun, it doesn't replace your dashcam recording. You need the BYD dashcam, plugged into the multimedia box (the blue-green plug, Fakra I think). There's no official mount for it, so you'll have to improvise, for example with a 3D-printed one.

![Camera in Photo mode, with a black view](pictures/camera.webp)

[Voice](https://github.com/darkfakinaway69/BYD-Destroyer-Voice) reads directions and answers aloud, without internet. It comes with a GLaDOS voice, and you can import other Piper voices. Google Text-to-speech, under Patches, is still my first pick. This one is for when you want a different voice.

![Voice with the GLaDOS voice speaking](pictures/voice.png)

## Patches

You need [Morphe](https://morphe.software) for these.

[Google Maps](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer) shows your music and your car next to the map. With Services it also estimates the battery and fuel you'll arrive with, hybrids included.

![Google Maps with the music and car cards on the right](pictures/maps-2.webp)

[YouTube Music and Spotify](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer) shows the song title on the instrument cluster, behind the steering wheel. It also adds seamless voice commands using the Assistant: ask for a song and it plays in the background, so your map stays on the screen. You also get 11 music widgets for your home screen, and it sends Spotify's lyrics to Maps.

<img src="pictures/cluster-song.jpg" width="400" alt="Instrument cluster of a BYD Destroyer 05 with the song title under the gear">

[Google Text-to-speech](https://github.com/darkfakinaway69/google-tts-for-byd-destroyer) gives Maps and the Assistant a proper voice. This is the one I recommend.

[Files by Google](https://github.com/darkfakinaway69/files-by-google-for-byd-destroyer) and [Files (DocumentsUI)](https://github.com/darkfakinaway69/documentsui-for-byd-destroyer) are two file managers that can open USB drives.

## Tools

[LiveKit wake word maker](https://github.com/darkfakinaway69/livekit-wakeword-maker) lets you call the Assistant by any name you like. Type an English phrase on your Windows PC, listen to how it sounds, and it trains a wake word you can import in the Assistant. It's free and runs on your own PC, which needs plenty of memory and preferably an NVIDIA graphics card.

![LiveKit wake word maker, with the wake word on the left and the words it should ignore on the right](pictures/wakeword-maker-2.png)

## Will it work on my BYD?

Everything here has only been tested on my own car, a BYD Destroyer 05 (DiLink 3.0, Android 10). I'd like to support other cars too, but I need your help for that: [send me your car's logs](https://github.com/darkfakinaway69/BYD-Destroyer-Services#get-your-car-supported).

Found a bug? Open an issue in that app's repo.

Please set things up while parked. This is a hobby project and has nothing to do with BYD, Google or Spotify. The numbers in the pictures are samples.

If you like it, you can [buy me a coffee](https://ko-fi.com/darkfakinaway69).

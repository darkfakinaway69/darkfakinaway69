# BYD Destroyer Suite

I drive a BYD Destroyer 05. It  has no Google services, so I make my own apps for it, and patches for the ones I missed. They're free, and they work with each other.

## Apps

[Assistant](https://github.com/darkfakinaway69/BYD-Destroyer-Assistant) is a voice assistant that runs on Gemini with your own API key. It can change the climate if you have Services.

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

[Launcher](https://github.com/darkfakinaway69/BYD-Destroyer-Launcher) is a home screen with cards for the car, radio, camera and the Assistant.

![Home screen with cards for the car, radio, camera and assistant](pictures/launcher.webp)

[Camera](https://github.com/darkfakinaway69/BYD-Destroyer-Camera) takes photos, videos and time lapses with the dashcam. It's for fun, it doesn't replace your dashcam recording. You need the BYD dashcam, plugged into the multimedia box (the blue-green plug, Fakra I think). There's no official mount for it, so you'll have to improvise, for example with a 3D-printed one.

## Patches

You need [Morphe](https://morphe.software) for these.

[Google Maps](https://github.com/darkfakinaway69/google-maps-automotive-for-byd-destroyer) shows your music and your car next to the map. With Services it also estimates the battery and fuel you'll arrive with, hybrids included.

![Google Maps with the music and car cards on the right](pictures/maps-2.webp)

[YouTube Music and Spotify](https://github.com/darkfakinaway69/ytmusic-spotify-for-byd-destroyer) sends the song and lyrics to Maps, adds music widgets, and adds seamless voice command using the Assistant.

[Google Text-to-speech](https://github.com/darkfakinaway69/google-tts-for-byd-destroyer) gives Maps and the Assistant a proper voice.

[Files by Google](https://github.com/darkfakinaway69/files-by-google-for-byd-destroyer) and [Files (DocumentsUI)](https://github.com/darkfakinaway69/documentsui-for-byd-destroyer) are two file managers that can open USB drives.

There's also a [wake word maker](https://github.com/darkfakinaway69/livekit-wakeword-maker) for Windows, if you want to call the Assistant by another name.

## Will it work on my BYD?

Everything here has only been tested on my own car, a BYD Destroyer 05 (DiLink 3.0, Android 10). I'd like to support other cars too, but I need your help for that: [send me your car's logs](https://github.com/darkfakinaway69/BYD-Destroyer-Services#get-your-car-supported).

Found a bug? Open an issue in that app's repo.

Please set things up while parked. This is a hobby project and has nothing to do with BYD, Google or Spotify. The numbers in the pictures are samples.

If you like it, you can [buy me a coffee](https://ko-fi.com/darkfakinaway69).

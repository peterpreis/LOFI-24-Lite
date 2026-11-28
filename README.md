# LOFI 24 Lite — a film camera app for Android phones, old or new

**_Make memories slow again._**

![LOFI 24 screens](screenshots/overview.png)

LOFI 24 Lite is a disposable film camera on your phone. You load a roll, shoot, wait for the lab and pull your prints out of an envelope, one by one. It works as a regular app next to everything else. And if you have an old phone in a drawer, you can turn it into a **one app phone**: set LOFI 24 Lite as the home screen, and the phone boots into the camera and does nothing else.

It's not a new idea. Disposable-camera apps and screenless cameras already exist. I just love DIY, and this one was vibe-coded with [Claude Code](https://claude.com/claude-code) on a 2012 Samsung Galaxy S III mini.

**[⬇ Download LOFI24-Lite-1.29.apk](download/LOFI24-Lite-1.29.apk)**

---

## Why "Lite"?

This is the light version with **4 films** instead of 8. I kept only the ones I actually shoot with myself — **Portrait 400, Sunny 200, Tungsten 800 and Mono 400**.

That lets me focus on the big app, **LOFI LAB**: the same film camera plus **Super 8 and VHS video simulation** — cartridges and tapes, a lab that develops your scenes, projector-style playback. It's in testing on my old phones right now.

## Shoot, test, tell me 📸

This is a hobby project, and it gets better with every roll you shoot.

- **Shoot.** Load a roll, take it everywhere for a week, wait for the lab.
- **Test.** Try it on whatever old phone you have lying around. Odd brands and old Android versions are the most interesting.
- **Tell me.** Bugs, crashes, dark or strange frames, what you love, what you miss — open an [issue](../../issues) or write to Instagram. Please mention your phone model and Android version.
- **Share your prints on Instagram.** Tag **[@lofi_lab_app](https://www.instagram.com/lofi_lab_app)** and add it as a **collaborator** on your post (Tag people → Invite collaborator). I'll repost the best rolls.

---

## Features

- **Load a roll.** 35mm (12 / 24 / 36 exposures) or 120 medium format (6×6 with 12 exposures, 6×4.5 with 16). The viewfinder shows the frame shape, sprocket holes and a frame counter. Several rolls can be loaded at once.
- **4 film looks**: Portrait 400, Sunny 200, Tungsten 800, Mono 400.
- **Shoot without a filter preview.** Live viewfinder, but you see the film look only after developing. No shutter sound, volume-key shutter, ±2 EV scale, optional 3×3 grid, flash auto / on / off. Hold the frame counter for 5 seconds to rewind early.
- **Auto white balance.** Before the film look is applied, the lab corrects the colour cast of the phone's camera, so the same film looks the same on different phones.
- **Develop.** After the last frame the roll rewinds itself and goes to the lab. Frames develop in the background while you shoot. A minute after the last frame the prints are ready.
- **The envelope.** The first time, you pull the prints out of the envelope one by one. After that the roll lives in an album with a full-screen viewer and a note.
- **My rolls.** Rolls in the camera, at the lab and your latest prints on one screen. Older rolls go to an archive grouped by month.
- **Share offline.** Photos are saved to `DCIM/LOFI 24/`, one folder per roll (visible over USB). Or share over Wi-Fi: the phone shows a QR code and a small web page in your home network with every roll, full-size photos and a zip per roll. No cloud, no account, no internet needed.

| My rolls | Load film | Viewfinder | Envelope | Album |
|---|---|---|---|---|
| ![](screenshots/01_my_rolls.png) | ![](screenshots/02_load_film.png) | ![](screenshots/03_viewfinder.png) | ![](screenshots/04_envelope.png) | ![](screenshots/05_album.png) |

---

## FAQ

**Where do I see the photo I just took?**
Nowhere — that's the point. Like a real film camera, you see your shots only after the roll is developed.

**How do I rewind a roll before the last frame?**
In the camera, press and hold the frame counter (bottom right) for 5 seconds. Or on **MY ROLLS**, long-press the roll in the camera → **Rewind & develop now**. A roll with no frames shot is simply taken out.

**How long does developing take?**
The lab needs **1 minute** after the roll is rewound (the envelope shows *READY IN 00:59*). Frames are developed in the background while you are still shooting, so on a recent phone the prints are usually ready right after that minute. A 2012 phone needs about a minute per frame, so a full roll can take a while longer — the envelope shows *PROCESSING 3 / 24* and *ALMOST THERE*.

**Does it develop when the app is closed?**
Developing runs while the app is open. If you close it, it simply continues the next time you open LOFI 24 Lite. Nothing is lost.

**Can I have several rolls at once?**
Yes. Load as many as you like and switch between them on **MY ROLLS** — each roll keeps its own frame count.

**Where are my photos?**
In the phone's gallery and in `DCIM/LOFI 24/`, one folder per roll. Or tap **SHARE** on MY ROLLS to get them over Wi-Fi on a computer: open the address or scan the QR code on a device in the same network.

**The flash stays on for about a second. Is that normal?**
Yes, on Android 9 and newer. The old camera API the app uses can't sync a real flash there, so it uses a short torch burst and lets the camera adjust.

**How do I delete a roll?**
Long-press its envelope on **MY ROLLS** → **Delete roll**. This also removes its prints from the phone.

**Why only 4 films?**
Lite has the 4 films I shoot with most. The full app, **LOFI LAB**, will add more films and Super 8 / VHS video.

**Does it need internet or an account?**
No. Everything happens on the phone.

---

## Requirements

| | |
|---|---|
| **Android** | 4.1 and newer. Tested on Galaxy S III mini (Android 4.1.2), Galaxy S II (LineageOS, Android 7.1), Nexus 4 (Android 5.1), Pixel 4a 5G (Android 14) and Pixel 10 (Android 16). Built for old phones first; on new phones it works as a regular camera app. |
| **Newer Android** | You may see "This app was built for an older version of Android" — tap **Install anyway**. Google Play Protect may also ask to scan it. |
| **Camera** | Any rear camera. Photos are capped at ~12 MP — plenty for the film look, and safe for memory. |
| **Memory** | 512 MB RAM or more. Developing a 5 MP frame takes ~40–60 s on a 2012 phone, a few seconds on a recent one. |
| **Permissions** | Camera (asked on first launch), storage (to save photos; not needed on Android 10+), Wi-Fi + local network (only for "Share over Wi-Fi"), status bar and overlay (only for the one-app mode). |

## Install

1. Download [`LOFI24-Lite-1.29.apk`](download/LOFI24-Lite-1.29.apk) to the phone (or copy it over USB).
2. In **Settings → Security**, allow **Unknown sources**. On newer Android you'll be asked to allow installing from your browser or file manager.
3. Open the APK and install. An older LOFI 24 Lite updates in place, your rolls stay.

**Had the older LoFi 24 (1.19 or earlier)?** It was signed with a different key, so Android won't update it. Uninstall it first, then install the Lite. Prints already saved in `DCIM` stay on the phone; rolls still in the camera or at the lab are lost, so finish them first.

Or with a computer: `adb install -r LOFI24-Lite-1.29.apk`

## Make it a one-app phone

LOFI 24 Lite works as a normal app. To turn the phone into a camera that does nothing else:

1. Press **Home** and choose **LOFI 24 Lite → Always**. The phone now boots into the camera, and Home always brings you back to it.
2. With LOFI 24 Lite as the home screen, it automatically:
   - shows its own status bar (time and battery) instead of the system one;
   - blocks pulling down the notification shade (works best on Android 4.x – 7; newer Android may still let the shade through);
   - prevents Back from leaving the app.
3. Optional, in **Settings → Apps**: disable apps you don't need (browser, store, voice assistant on double-Home, etc.) and turn on **airplane mode** + Wi-Fi.

**Hidden exit:** on the **MY ROLLS** screen, hold the title **"MY ROLLS"** for 5 seconds → choose the Android home screen or Android settings. Home brings you back to the camera.

**To undo:** Settings → Apps → LOFI 24 Lite → **Clear defaults**, then press Home and pick your old launcher.

No root needed.

## Known limits

- Old Android camera API: no RAW, no manual focus or shutter speed — on purpose.
- Some cameras change exposure only in whole stops, so the EV scale has fewer positions.
- On Android 9+ the flash works as a short torch burst (about a second) — the old camera API can't sync a real flash on modern phones.

## Credits

The film looks are my own presets, developed from publicly shared film-simulation recipes and color-matched against open film-emulation LUTs from [G'MIC](https://gmic.eu/). LOFI 24 is an independent project and isn't affiliated with any film or camera brand.

Built with [Claude Code](https://claude.com/claude-code). Free to use; please don't re-upload or sell the APK as your own.

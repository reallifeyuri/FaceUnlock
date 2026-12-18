# FaceUnlock
A neat Face-ID like unlock tool for Mac. Work in Progress.
[README.md](https://github.com/user-attachments/files/36568376/README.md)
# Face Unlock for Mac

A small menu bar app that unlocks your Mac's lock screen with your face, using the built-in webcam. When your face matches, it types your login password for you and plays a Dynamic Island-style "Unlocked" animation under the notch.

> **Read this first.** Macs have no Face ID hardware (no infrared depth sensor). This app only uses the regular camera, so a photo or video of you may be able to fool it. It is a **convenience feature, not a security upgrade**. Don't rely on it if someone you don't trust has physical access to your Mac.
>
> This project is not affiliated with or endorsed by Apple. "Face ID" is an Apple trademark; this app is called Face Unlock.

## Features

- Unlocks the lock screen by recognising your face with the built-in camera
- Starts scanning automatically when the screen locks or the Mac wakes
- Runs in the menu bar with no Dock icon
- Face data and password stay on your Mac (Keychain for the password, a local file for face data)
- Live **Test Recognition** mode to tune how strict matching is
- Notch animation after a successful face unlock: pill springs out, the face glyph draws in, then morphs into a green checkmark
- Optional launch at login
- One unlock attempt per lock, so a wrong password can't lock you out
- Everything is local: no network access, no accounts, no analytics

## Requirements

- macOS 13 Ventura or later
- A Mac with a built-in camera
- Xcode or the Xcode Command Line Tools (to build it)

## Build and install

1. Download or clone this repository.
2. Open Terminal and go to the project folder:
   ```bash
   cd path/to/FaceUnlock
   ```
3. If you've never built anything on this Mac, install Apple's developer tools:
   ```bash
   xcode-select --install
   ```
4. Build the app:
   ```bash
   bash build.sh
   ```
   This creates `build/Face Unlock.app`.
5. Move it to Applications and open it:
   ```bash
   mv "build/Face Unlock.app" /Applications/
   open "/Applications/Face Unlock.app"
   ```

The app has no window. Look for a small face icon in the menu bar at the top right of your screen.

> **If you rebuild later**, remove the old copy first (`rm -rf "/Applications/Face Unlock.app"`) and re-grant the Camera and Accessibility permissions (see [Troubleshooting](#troubleshooting)).

## Setup

Click the face icon in the menu bar and go through the first three items in order.

1. **Enroll My Face…** Allow Camera access when asked. Look at the camera and slowly turn your head a little while it captures 30 samples (about 12 seconds). Do this in the lighting you normally use your Mac in.
2. **Set Mac Password…** Enter your Mac login password. It's stored in your Keychain and only typed into the lock screen after your face matches.
3. **Grant Accessibility…** System Settings opens. Go to **Privacy & Security › Accessibility** and switch Face Unlock on. This lets the app type your password into the lock screen.
4. **Test Recognition (15 s)** Look at the camera. The menu bar shows something like `0.21 / 0.30 ✓`. See [Tuning](#tuning).
5. Optionally turn on **Launch at Login** so it's always running.

## Using it

1. Lock your Mac (`Ctrl + Cmd + Q`, close the lid, or let it sleep).
2. Wake the screen and look at the camera.
3. When your face matches, the app types your password and presses Return.
4. Once the desktop appears, the notch animation plays.

It scans for up to 30 seconds after the screen locks or wakes, then stops. If nothing happens, just type your password as normal. Locking again (or waking from sleep) starts a fresh scan.

## Menu reference

| Item | What it does |
| --- | --- |
| Enroll My Face… | Captures your face. Run it again to replace your saved face. |
| Set Mac Password… | Saves your login password to the Keychain. |
| Grant Accessibility… | Opens the permission prompt the app needs to type on the lock screen. |
| Test Recognition (15 s) | Shows live match distance and threshold in the menu bar for 15 seconds. |
| Preview Notch Widget | Plays the unlock animation so you can see it without locking. |
| Stricter Matching | Lowers the threshold by 10% (harder to match, fewer false accepts). |
| Looser Matching | Raises the threshold by 10% (easier to match, more false accepts). |
| Launch at Login | Starts the app when you log in. Works best from `/Applications`. |
| Delete Face Data & Password | Erases your saved face and removes the password from the Keychain. |
| Quit | Quits the app. |

## Tuning

Matching compares a face from the camera against your enrolled samples and gives a **distance**; lower means more similar. You're recognised when the distance is at or below the **threshold** for several frames in a row.

Use **Test Recognition** and read the numbers:

- If it shows ✗ when you look straight at the camera, click **Looser Matching**.
- If it shows ✓ for someone else, or for a photo, click **Stricter Matching**.
- If results are inconsistent in different lighting, re-enroll in your usual lighting and turn your head slightly during capture.

Enrolling again resets the threshold to the value calculated from your new samples.

## How it works

1. The app listens for the system's screen-locked and screen-unlocked notifications, and for wake events.
2. When the Mac locks, it starts the camera.
3. Apple's Vision framework detects the largest face in each frame, crops it, and generates an image feature print.
4. The feature print is compared with your enrolled samples. Four consecutive matching frames count as a match.
5. On a match, the app types your password with synthesized key events (this needs the Accessibility permission) and presses Return.
6. After unlock, the notch animation plays.

The face comparison uses generic Vision feature prints on a face crop, not a dedicated face-recognition model, so it is weaker than commercial face unlock. Swapping in a Core ML face-embedding model would be the biggest accuracy improvement.

## Privacy and data

| Data | Where it lives |
| --- | --- |
| Face samples (feature prints, not photos) | `~/Library/Application Support/FaceUnlock/face.dat` (permissions `600`) |
| Login password | macOS Keychain, service `com.local.FaceUnlock` |
| Settings (threshold, strictness) | The app's standard preferences |
| Activity log | `~/Library/Logs/FaceUnlock.log` |

No camera images are saved to disk, and nothing is sent over the network. To remove your data, use **Delete Face Data & Password** in the menu.

## Uninstall

1. Click **Delete Face Data & Password** in the menu.
2. Turn off **Launch at Login** (if enabled).
3. Choose **Quit**.
4. Delete `/Applications/Face Unlock.app`.
5. Optionally remove `~/Library/Logs/FaceUnlock.log`.
6. Remove Face Unlock from System Settings › Privacy & Security › Camera and Accessibility.

## Troubleshooting

**It doesn't unlock at all.** Check the log right after a failed attempt:

```bash
cat ~/Library/Logs/FaceUnlock.log
```

Look for a line like:

- `skip: Accessibility not granted` – turn Face Unlock on in Accessibility settings.
- `skip: Camera not allowed` – allow it in Privacy & Security › Camera.
- `skip: no password saved` – run **Set Mac Password…** again.
- `skip: no face enrolled` – run **Enroll My Face…**.
- `timed out, no match` – the camera didn't recognise you; see [Tuning](#tuning).

If there is no log file or no `screen locked` line, the app isn't running. Check with `pgrep -x FaceUnlock`, and to see crash output run:

```bash
"/Applications/Face Unlock.app/Contents/MacOS/FaceUnlock"
```

**It stopped working after I rebuilt it.** Each build has a new signature, so macOS treats it as a new app. Reset the permissions, then grant them again and re-enter your password:

```bash
tccutil reset Accessibility com.local.FaceUnlock
tccutil reset Camera com.local.FaceUnlock
```

Then quit and reopen the app, click **Grant Accessibility…**, click **Test Recognition** (allow Camera), and run **Set Mac Password…**. If an old Face Unlock entry is stuck in the Accessibility list, remove it with the minus button first.

**`permission denied` when running `./build.sh`.** Run `bash build.sh` instead.

**`permission denied` when moving the app to /Applications.** Put `sudo` in front of the `rm` or `mv` command.

**Nothing shows on the lock screen.** That's expected. macOS doesn't let regular apps draw over the lock screen, so the animation plays on the desktop right after you unlock.

**It unlocks the wrong person, or it won't recognise me.** See [Tuning](#tuning).

**The password is typed but the Mac doesn't unlock.** Your saved password may be out of date. Run **Set Mac Password…** again. The app only makes one attempt per lock, so it won't retry on its own.

## Limitations

- Webcam face matching can be fooled by photos or video of you.
- Matching accuracy depends on lighting, camera angle and glasses.
- The camera can't see anything with the lid closed.
- Typing the password into the lock screen relies on macOS accepting synthesized keystrokes there; behaviour may vary between macOS versions.
- Rebuilding the app resets its Camera and Accessibility permissions.
- The animation can't appear on the lock screen itself.

## Project structure

```
FaceUnlock/
├── Package.swift              Swift package definition
├── build.sh                   Builds and ad-hoc signs the .app bundle
├── Resources/Info.plist       Bundle info, camera usage text, menu-bar-only flag
└── Sources/FaceUnlock/
    ├── main.swift             App entry point
    ├── AppDelegate.swift      Menu, lock/wake handling, matching logic
    ├── FaceEngine.swift       Camera capture and Vision feature prints
    ├── FaceStore.swift        Saves enrolled samples and the match threshold
    ├── Keychain.swift         Stores the login password
    ├── Typer.swift            Types the password via synthesized key events
    ├── EnrollWindow.swift     Enrollment preview window
    ├── NotchWidget.swift      Face glyph icon and the notch animation
    └── Log.swift              Simple file logger
```

## Contributing

Issues and pull requests are welcome. Good starting points:

- Replace Vision feature prints with a Core ML face-embedding model
- Add a blink or head-turn liveness check
- Only unlock when you're looking at the screen
- A proper settings window

Thanks!
Real Life Yuri

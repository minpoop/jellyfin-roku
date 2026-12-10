# Jellyfin Ad Roll (Roku)

A copy of the official Jellyfin Roku app with support for the **Ad Roll**
server plugin (v1.7.0 or newer):

- Yellow **"Ad · 0:07"** badge and **"Skip in 5" → "Skip Ad"** during ads
  (press **OK** to skip). Seeking is blocked during ads; Back and Play/Pause work.
- Works for Cinema Mode pre-rolls and for mid-roll breaks.
- Yellow **markers** on the progress bar at each mid-roll break, and an
  **"Ad in 5"** warning before a break.
- Mid-rolls: the ads play, then the show **resumes at the same second**
  (no restart from 0:00).

All Ad Roll code is in `components/adroll/` and `components/video/AdRoll.bs`,
plus small hooks marked "Ad Roll" in VideoPlayerView, QueueManager and
ViewCreator, so upstream updates merge easily.

## Build

Push a tag (`git tag adroll-v1 && git push origin adroll-v1`). GitHub Actions
builds `jellyfin-adroll.zip` and attaches it to a release.

## Install on your Roku (developer mode)

1. On the Roku remote press: **Home ×3, Up ×2, Right, Left, Right, Left, Right**.
2. Note the IP address shown, enable the installer, set a password, reboot.
3. On your PC, open `http://ROKU-IP` in a browser, sign in as `rokudev`
   with that password.
4. Upload `jellyfin-adroll.zip` and click **Install**.

The app appears as **Jellyfin Ad Roll**. Turn on **Cinema Mode** in its
Settings → Playback for pre-rolls.

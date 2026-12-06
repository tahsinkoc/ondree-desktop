<p align="center">
  <img src="docs/banner.jpg" alt="Ondree" width="100%" />
</p>

<p align="center">
  <b>Voice and chat for your crew. Nobody else.</b><br />
  <a href="https://ondree.tahsinkoc.com">ondree.tahsinkoc.com</a> · closed beta<br />
  A small, fast desktop app for one group of friends: a few voice rooms, one chat, no strangers.
</p>

---

Ondree is a walkie-talkie for the people you already play with. There is no server list
to browse, no sign-up page and no feed. The admin creates an account for each friend,
hands them a username and password, and that's the whole crowd.

<p align="center">
  <img src="docs/apartment-windows.jpg" alt="An apartment building at night, a few lit windows, a friend with a headset in each" width="100%" /><br />
  <sub>Different rooms, one channel.</sub>
</p>

<p align="center">
  <img src="docs/screenshot.jpg" alt="Ondree main window: voice rooms on the left, the chat in the middle, who's online on the right" width="100%" />
</p>

## Download

**[Download Ondree for Windows](https://github.com/tahsinkoc/ondree-desktop/releases/latest/download/Ondree-setup.exe)** (Windows 10 and 11)

Every version is listed under [Releases](https://github.com/tahsinkoc/ondree-desktop/releases).
You only install it once: after that, Ondree updates itself.

Ondree is invite only: sign in with the account your group's admin made for you.

**"Windows protected your PC"?** Ondree isn't signed with a paid certificate, so Windows
doesn't recognise the publisher the first time. Click **More info**, then **Run anyway**.
Updates are signed with Ondree's own key, and the app refuses any update that wasn't.

## What it does

- **Voice rooms.** Several rooms, each with an optional size limit. Click to join, see who is talking.
- **One chat.** A single text channel for everyone. Edit, delete with undo, code blocks, @mentions.
- **Volume per friend.** Too loud or too quiet? Set each friend from 0 to 200%, or mute them just for you.
- **Your audio, your way.** Pick mic and speakers, master input and output volume, voice activity
  with a gate you drag on a live meter, or push to talk (mouse side buttons work too).
- **Who's around.** Online, away and offline, and who is in which room.
- **No public sign-up.** The admin adds members, resets passwords and manages rooms from inside the app.
- **Updates itself.** A small launcher checks for a new version on every start, installs it and opens the app.
- **Made for Windows gaming.** Frameless native window, light on memory, built with Tauri instead of Electron.

## Small and light

The whole installer is **2.4 MB**, about the size of one photo from your phone.

- **No browser packed inside.** Most desktop chat apps carry their own copy of Chrome
  (Electron), which is why their installers run to 80 MB and more. Ondree draws its window
  with WebView2, the engine already built into Windows 10 and 11, and does the rest in
  native code written in Rust.
- **A small interface.** All of Ondree's screens, fonts and artwork add up to 1.3 MB; the
  code that runs it, voice included, is about 260 KB compressed.
- **Light while it runs.** Under 100 MB of memory and about 1% CPU, measured on Windows 11 with
  four friends in a voice room through three CS2 matches (about 85 MB, everything Ondree runs
  counted).
- **Quiet while you play.** Push to talk and your other hotkeys work while a game has focus.
  Ondree only listens for its own keys and passes every key on to the game untouched.
- **Built small on purpose.** Release builds are optimised for size, with link-time
  optimisation, and debug information stripped out.

## A closer look

<table>
  <tr>
    <td width="50%"><img src="docs/user-volume.jpg" alt="Volume card for a friend" /><br /><sub><b>Per-friend volume.</b> Click anyone to turn them up or down. Only you hear the difference.</sub></td>
    <td width="50%"><img src="docs/audio-settings.jpg" alt="Audio settings with a live mic meter" /><br /><sub><b>Mic test.</b> Talk, watch the meter, drag the orange marker to set when your mic opens.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/admin-members.jpg" alt="Admin member list" /><br /><sub><b>Members.</b> The admin creates accounts and copies a ready-made invite with the login.</sub></td>
    <td width="50%"><img src="docs/offline.jpg" alt="Connection lost screen" /><br /><sub><b>Lost connection.</b> Ondree retries on its own and tells you when.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/login.jpg" alt="Sign in screen" /><br /><sub><b>Sign in.</b> With the account your admin made for you.</sub></td>
    <td width="50%" align="center"><img src="docs/launcher.jpg" alt="Launcher window" width="62%" /><br /><sub><b>Launcher.</b> Checks for updates, then opens the app.</sub></td>
  </tr>
</table>

## Made for late nights

<p align="center">
  <img src="docs/mood-together.jpg" alt="Three friends laughing, each in their own dark room" width="100%" />
</p>

<table>
  <tr>
    <td width="33%"><img src="docs/mood-mic.jpg" alt="A microphone on a boom arm in the dark" /><br /><sub><b>Clear voice.</b> Noise suppression keeps the fan and the keyboard out.</sub></td>
    <td width="33%"><img src="docs/mood-push-to-talk.jpg" alt="A thumb on a mouse side button" /><br /><sub><b>Push to talk.</b> Bind it to a mouse side button and keep your hands in the game.</sub></td>
    <td width="33%"><img src="docs/mood-late-night.jpg" alt="Headphones resting on a monitor next to a mug" /><br /><sub><b>Light on your PC.</b> Built with Tauri, so it stays out of the game's way.</sub></td>
  </tr>
</table>

## How to use it

1. Open Ondree. The launcher updates it if there is something new.
2. Sign in with the username and password your admin sent you.
3. Click a voice room to join. Use the hang-up button at the bottom left to leave.
4. Set up your mic once: **Settings → Voice & audio → Test microphone**.
5. Click a friend's name to change how loud they are for you.
6. Change your display name any time in **Settings → My account**. Your login username stays the same.

## Keys

| Action                 | Default            |
| ---------------------- | ------------------ |
| Toggle mute            | `Ctrl` `Shift` `M` |
| Toggle deafen          | `Ctrl` `Shift` `D` |
| Push to talk           | `Mouse 5`          |
| Settings               | `Ctrl` `,`         |
| Edit your last message | `↑` in an empty message box |
| Close a dialog         | `Esc`              |

All of these can be changed in **Settings → Keybinds**.

## Updates

The launcher checks for a new version every time you open Ondree, and the app checks again
every 30 minutes while it runs (you can turn that off in **Settings → Updates**). New
versions download in the background and never interrupt a voice call.

Now and then an update is **required**: when an old version has a serious bug, it is marked
as must-update and shows an **Update required** screen until you update (one click, and you
stay signed in). Only the versions marked are affected. Those marks, and whether Ondree is in
service at all, come from a small file in [`policy/`](policy), signed with the same key as the
updates; the app ignores it unless the signature is valid.

## What we're working on

The next five things coming to Ondree:

1. **Emoji.** An emoji picker in the chat, and reactions on messages.
2. **Images in chat.** Paste a screenshot or drop a file into the chat and everyone sees it.
3. **Notifications.** A desktop notification when someone @mentions you while Ondree is in the
   tray or behind your game.
4. **Ondree for macOS.** The same app, signed updates included, for friends on a Mac.
5. **GIF avatars.** Your own profile picture instead of initials, animated GIFs included.

## Privacy

<p align="center">
  <img src="docs/face-slits.jpg" alt="A face half hidden in the dark behind vertical slits of orange light" width="100%" />
</p>

Ondree talks only to its own server, plus GitHub here for updates and the signed policy
file. No analytics, no tracking, no third-party
accounts. Settings such as volumes and keybinds are saved on your own computer.

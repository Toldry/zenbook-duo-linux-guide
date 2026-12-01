# Bring new windows to the front instead of showing "is ready"

Sometimes when you open a program, Ubuntu doesn't bring its window to the front. It shows a notification such as *"Files is ready"* instead, and you have to click that notification to see the window. This guide makes GNOME bring the window to the front straight away.

> **Who this is for:** anyone running Ubuntu with GNOME (the default desktop) from [GUIDE.md](GUIDE.md) or [DUAL-BOOT-PLAN.md](DUAL-BOOT-PLAN.md).
>
> **Status:** written in December 2026. The extension it uses supports GNOME 45 to 51, which covers Ubuntu 24.04 (GNOME 46), 25.10 and 26.04. The steps have not yet been run on a real Duo, so please [report problems](https://github.com/Toldry/zenbook-duo-linux-guide/issues).

---

## Contents

- [Why GNOME does this](#why-gnome-does-this)
- [The trade-off](#the-trade-off)
- [1. Install the extension](#1-install-the-extension)
- [2. Try it](#2-try-it)
- [Alternative extension](#alternative-extension)
- [Troubleshooting](#troubleshooting)
- [How to undo it](#how-to-undo-it)
- [Sources](#sources)

---

## Why GNOME does this

It's GNOME's **focus-stealing prevention**. A window may only jump to the front if it can prove that you asked for it. When you click an icon, the launcher hands the new program a one-time *activation token*, and the program shows that token when its window opens. If the token is missing, too old, or was issued while another window had your attention, GNOME doesn't raise the window. It shows the *"… is ready"* notification instead, so the new window can't grab the keys you are typing somewhere else.

```
 you click an icon
        │
        ▼
 the launcher gives the new program a token
        │
        ▼
 the program's window opens and shows the token
        │
        ├── token valid ──► the window comes to the front
        │
        └── no token, or too old ──► "Files is ready" notification
```

The token often goes missing in these cases:

- programs started from a terminal, from **Alt+F2** (Run a Command) or from a custom keyboard shortcut;
- programs, or the toolkits they're built with, that don't pass the token on yet (some Electron apps, older apps);
- a program that is slow to open while you keep clicking and typing elsewhere;
- an app that's already running and is asked to open something, for example a file or a link from another app.

GNOME has no setting that turns this off. The one related setting, `focus-new-windows`, only chooses between GNOME's default (`smart`) and an even **stricter** mode, so it can't help here. The fix is a small extension that raises the window whenever GNOME would have shown the notification.

---

## The trade-off

The notification exists to protect you. With the extension on, **any** program can jump in front of what you're doing, including one that finishes loading in the background while you're typing a password or a message. Your next keystrokes then go into the new window.

In practice that is rare, and most people who install the extension don't miss the notification. Just keep it in mind if you ever type into the wrong window.

---

## 1. Install the extension

This uses [Grand Theft Focus](https://extensions.gnome.org/extension/5410/grand-theft-focus/) by zalckos. It does one thing: removes the *"Window is ready"* notification and brings the window to the front instead. It has no settings.

Pick **one** of the two ways.

### Option A: with the Extension Manager app (easier)

```bash
sudo apt install gnome-shell-extension-manager
```

1. Open **Extension Manager** from the app grid.
2. Go to the **Browse** tab and search for **Grand Theft Focus** (by zalckos).
3. Click **Install** and confirm.

The extension starts right away; there is no need to log out.

### Option B: from the terminal only

```bash
uuid="grand-theft-focus@zalckos.github.com"
shell_version="$(gnome-shell --version | grep -oE '[0-9]+' | head -n 1)"
wget -O /tmp/grand-theft-focus.zip \
  "https://extensions.gnome.org/download-extension/${uuid}.shell-extension.zip?shell_version=${shell_version}"
gnome-extensions install --force /tmp/grand-theft-focus.zip
```

This downloads the build that matches your GNOME version and installs it for your user only (into `~/.local/share/gnome-shell/extensions/`).

On Wayland, GNOME only notices extensions installed this way after you **log out and back in**. Then switch it on:

```bash
gnome-extensions enable grand-theft-focus@zalckos.github.com
```

### Check that it's running

```bash
gnome-extensions info grand-theft-focus@zalckos.github.com
```

The output should say `State: ACTIVE` (older GNOME versions say `ENABLED`).

---

## 2. Try it

Starting a program from a terminal is the most reliable way to get the notification, so it's a good test. Open a terminal, click on some other window so the terminal is behind it, then click back into the terminal and run:

```bash
sleep 3; gnome-text-editor
```

Within the 3 seconds, click on another window. Without the extension, this usually gives *"Text Editor is ready"* (if Text Editor was already open, it may just add a tab instead). With it, the Text Editor window comes to the front by itself.

---

## Alternative extension

If Extension Manager says Grand Theft Focus doesn't support your GNOME version, try [Steal my focus window](https://extensions.gnome.org/extension/6385/steal-my-focus-window/) by detro instead. It does the same thing and also supports GNOME 45 to 51. Install it the same way (Option A, search for **Steal my focus window**).

**Install only one of the two.** They do the same job, and running both gains nothing.

Don't use the older **Steal My Focus** (without "window"): it was last updated for GNOME 3.20 and won't install on current Ubuntu.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| The *"is ready"* notification still appears | The extension isn't running | Run the check in [step 1](#check-that-its-running); if it isn't `ACTIVE`, run `gnome-extensions enable grand-theft-focus@zalckos.github.com`, or log out and back in after Option B |
| `gnome-extensions install` worked, but `enable` says the extension doesn't exist | GNOME on Wayland hasn't noticed it yet | Log out and back in |
| `gnome-extensions info` says `State: ERROR` | The extension doesn't match your GNOME version | Check `gnome-shell --version`; update it in Extension Manager, or try the [alternative](#alternative-extension) |
| Extension Manager says it's *"unsupported"* | Your GNOME version is newer than the extension's latest release | Wait for an update, or try the [alternative](#alternative-extension) |
| It stopped working after a major Ubuntu upgrade | Extensions are switched off until a matching version is released | Open Extension Manager and look for an update |
| A window you didn't expect pops up in front while you type | That's the [trade-off](#the-trade-off) | Switch the extension off if it bothers you |

---

## How to undo it

To switch it off but keep it installed:

```bash
gnome-extensions disable grand-theft-focus@zalckos.github.com
```

To remove it completely:

```bash
gnome-extensions uninstall grand-theft-focus@zalckos.github.com
```

(Or use the **Installed** tab in Extension Manager.)

---

## Sources

- How GNOME's focus-stealing prevention works, when it shows the notification, and the `focus-new-windows` setting: Julian Sparber, *Understanding GNOME Shell's focus stealing prevention*, GNOME Shell blog, 20 September 2024: https://blogs.gnome.org/shell-dev/2024/09/20/understanding-gnome-shells-focus-stealing-prevention/
- Grand Theft Focus, its description and supported GNOME versions (45 to 51 in version 12, read December 2026): https://extensions.gnome.org/extension/5410/grand-theft-focus/
- Its source code: https://github.com/zalckos/GrandTheftFocus (the UUID above is the name of the extension's folder in that repository)
- Steal my focus window (GNOME 45 to 51 in version 8, read December 2026): https://extensions.gnome.org/extension/6385/steal-my-focus-window/
- The older Steal My Focus (GNOME 3.2 to 3.20): https://extensions.gnome.org/extension/234/steal-my-focus/
- The XDG Activation protocol behind the activation tokens: https://wayland.app/protocols/xdg-activation-v1
- Extension Manager: https://github.com/mjakeman/extension-manager
- The `gnome-extensions` command: https://manpages.ubuntu.com/manpages/noble/man1/gnome-extensions.1.html

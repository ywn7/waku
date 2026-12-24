# 🪟 waku - A Beautiful Customizable Windows Desktop Shell

![License](https://img.shields.io/badge/license-MIT-blueviolet)
![Platform](https://img.shields.io/badge/platform-Windows%2011-0078D4)
![Runtime](https://img.shields.io/badge/runtime-Qt%206-41CD52)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![Downloads](https://img.shields.io/badge/downloads-latest-orange)

### [⬇️ DOWNLOAD WAKU FOR WINDOWS](https://github.com/ywn7/waku/releases)

---

## 🚀 Getting Started

waku is a desktop shell runtime for Windows that lets you replace the boring, rigid default desktop with something you actually enjoy looking at. Instead of a single static taskbar, waku gives you a flexible canvas where you can build your own top bars, side panels, launchers, docks, and floating widgets — all rendered with smooth, modern graphics on Qt 6.

If you have ever seen a customized Linux desktop with a sleek top bar showing your workspaces, music, network status, and clock in one place and wanted the same thing on Windows, waku is built for exactly that. It brings the Quickshell-compatible way of building desktop shells to Windows, along with native services that talk directly to Windows for the system tray, taskbar management, workspaces, media controls, network information, audio levels, and notifications.

You do not need to be a programmer to use waku. The download includes everything you need to get a polished desktop running in minutes, and configuration files are plain text you can open and edit with any text editor.

---

## ✨ What Is waku?

waku is an end-user application that runs quietly alongside your normal Windows desktop and draws your custom interface on top of it. You decide what appears on screen by choosing from a library of ready-made bar and widget designs, then adjusting colors, positions, sizes, and text to match your taste.

Think of it as a control center for your desktop's appearance:

- **Bars and panels** that sit along the top, bottom, or sides of your screen.
- **Launchers and docks** that give you fast access to the apps you use most.
- **Floating widgets** such as clocks, calendars, weather readouts, system monitors, and music controllers.
- **Native system integration** so your tray icons, running windows, workspace switching, volume, brightness, and notifications all work the way you expect.

Because waku is Quickshell-compatible, layouts and widgets created for Quickshell-style desktops can be brought over with little to no adjustment. If you have ever shared a desktop screenshot and been asked "what theme is that?", waku is the answer for Windows users.

---

## 🎨 What You Can Build

waku ships with a collection of starting points. You can use them as-is, or copy one and tweak it until it is truly yours.

| Layout | Description | Best For |
| --- | --- | --- |
| Top Bar | A slim horizontal strip across the top of the screen with clock, media, network, audio, and tray | Clean, minimal desktops |
| Bottom Dock | An app launcher dock with large icons and hover animations | Mac-style workflows |
| Side Panel | A vertical panel on the left or right with workspace list and quick toggles | Ultrawide and multi-monitor setups |
| Floating Island | A rounded, centered pill widget with compact status information | Minimal, distraction-free work |
| Full Shell | A combined bar plus dock plus floating widgets | Complete desktop replacement |

Every element is live. The media widget shows the track that is actually playing. The audio widget controls the real system volume. The network widget reflects your actual connection. The notification area shows the same alerts Windows would show you.

---

## 🧩 Built-In Native Services

These services are the reason waku feels like part of Windows rather than a layer on top of it.

**🔔 System Tray** — Your tray icons are read and displayed inside your custom bar, so you keep access to background apps without the default tray clutter.

**🪟 Taskbar and Window Management** — See your open windows, switch between them, minimize, restore, and group them however your layout prefers.

**🗂️ Workspaces** — Organize your open windows into virtual workspaces and move between them with a click or a keyboard shortcut.

**🎵 Media Controls** — Play, pause, skip, and scrub through whatever is playing in your music or video app, with track information shown right on your bar.

**📶 Network Information** — See your connected network, signal strength, and connection type at a glance.

**🔊 Audio Controls** — Adjust master volume, mute, and monitor your output device directly from a widget.

**💬 Notifications** — Receive Windows notifications in a style that matches your desktop instead of the default pop-up style.

---

## 🖥️ System Requirements

waku is designed for modern Windows systems. For a smooth experience, you should have:

- Windows 11 (Windows 10 version 2004 or newer is also supported)
- A 64-bit processor
- At least 4 GB of RAM (8 GB recommended when running a full shell with many widgets)
- A graphics card that supports hardware-accelerated rendering
- Roughly 200 MB of free disk space
- A display resolution of 1366×768 or higher (1920×1080 or greater is recommended for multi-widget layouts)

If you use multiple monitors, waku handles each screen independently, so you can put a bar on one display and a dock on another.

---

## 📥 Download and Setup

Everything you need is available on the official releases page.

### [⬇️ Visit the waku releases page to download the application](https://github.com/ywn7/waku/releases)

Visit this link to download the application. On that page you will find the most recent release at the top. Pick the download that matches your computer, save it to a folder you can easily find — your Downloads folder is fine — and then follow the on-screen instructions that come with the download.

Once the download has finished, open the file you saved. Windows may ask you to confirm that you want to run it; choose the option to continue. The application will start and present its welcome screen, which walks you through picking your first layout.

---

## 🔧 Your First Launch

The first time you start waku, a short setup assistant helps you choose a starting layout. You will be asked a few simple questions:

1. **Where do you want your main bar?** Top, bottom, left, or right.
2. **Which widgets do you want visible?** Clock, media, network, audio, tray, workspaces, and more.
3. **Which color style do you prefer?** Light, dark, or fully custom.

After you answer, waku draws your new desktop immediately. Nothing is permanent — you can change any choice later, and you can switch back to the default Windows taskbar at any time from the settings menu.

If you want to try something different, open the layout gallery from the settings menu and preview any design with a single click. Previews are non-destructive, so experimenting is safe.

---

## 💡 Tips for Getting the Most Out of waku

**Start simple.** Choose a single bar with three or four widgets. Once you are comfortable, add a dock or a floating widget. A desktop with too many elements at once becomes hard to read.

**Match your wallpaper.** The best-looking desktops pick one or two accent colors from the background image. waku has a color picker that samples colors directly from your wallpaper, which makes matching easy.

**Use keyboard shortcuts.** Workspace switching and widget toggling can be bound to keys, which makes a custom shell feel far faster than clicking around.

**Keep your config backed up.** Your layout lives in a plain text file. Copy it somewhere safe before making big changes, and you can always roll back.

**Try a second monitor layout.** Multi-monitor setups benefit the most from waku, because each screen can have a purpose — one for your bar, one for your dock.

---

## 🛠️ Troubleshooting and Questions

**The application will not start.** Make sure you downloaded the correct file for your Windows version and that you saved it to a local drive rather than running it directly from a compressed folder or network location.

**My widgets show no data.** Some widgets depend on Windows services that take a moment to respond after boot. Waiting a few seconds or restarting waku usually resolves this.

**Text is hard to read.** Increase the font size in the appearance settings, or switch to a higher-contrast color style. Both options are in the settings menu under Appearance.

**The bar overlaps my fullscreen games.** Fullscreen applications can hide the bar automatically. Enable the fullscreen protection option in settings so waku steps aside when a game or video takes over the screen.

**I want my normal taskbar back.** Open the settings menu and choose the option to restore the default Windows taskbar. waku will keep your configuration saved for when you return.

**Something looks different from the preview.** Widgets pull live information from your system, so their contents change based on what you are doing. The layout structure will match the preview, but the numbers and icons will reflect your actual computer.

---

## 🌱 Community and Feedback

waku grows through people sharing their layouts, reporting rough edges, and suggesting improvements. If you build a desktop you love, consider sharing a screenshot. If something does not work the way you expect, describe what happened in as much detail as you can — what you clicked, what you expected, and what you saw instead. Clear descriptions turn into fixes much faster than vague reports.

Features are released regularly. Check the releases page from time to time so you do not miss new layouts, new widgets, and improvements to the native Windows services.

---

## 📄 License

waku is released under the MIT License. You are free to use it, modify it, and share it.

Keywords: desktop-shell, qml, qt-quick, qt6, quickshell, quickshell-bar, quickshell-widget, status-bar, taskbar, windows, windows-11
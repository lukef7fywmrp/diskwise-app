<a href="https://diskwise.app/?ref=github">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark-1-9-1.webp">
    <img src=".github/assets/banner-light-1-9-1.webp" alt="Diskwise for Mac: free up your Mac without breaking anything. Scan free, fix it for $24, once." width="100%">
  </picture>
</a>

# Diskwise

Diskwise is a Mac app that finds what fills your disk and clears what is safe to clear: old caches, build folders, leftovers from deleted apps, old installers and more. It sits in your menu bar with your free space, and it can clean on its own when space runs low.

**[Download Diskwise at diskwise.app](https://diskwise.app/?ref=github).** The first full scan is free. After that it's $24 once, for up to 3 of your Macs, with every 1.x update included. No subscription.

<img src=".github/assets/diskwise-tour-1-9-1.webp" alt="A short tour of Diskwise: Home shows how much space is free, Storage shows what fills the Mac, and Clean lists what is safe to clear" width="100%">

## Clear what comes back on its own

**Clean** lists what is safe to clear and how much each item frees. Caches and build folders are deleted because they come back on their own. Everything else goes to the Trash.

<img src=".github/assets/clean-1-8.webp" alt="The Clean screen in Diskwise, with old update files and unused caches ticked, the caches of open apps left alone, and a button that frees 7.0 GB" width="100%">

## See what fills your Mac

**Storage** shows where the space goes, from apps and their data to photos, downloads and developer tools.

<img src=".github/assets/storage.webp" alt="The Storage screen in Diskwise, showing 228 GB used of 245 GB, split into app data, code projects, macOS, developer tools and more" width="100%">

## Find the apps you no longer use

**Apps** lists your apps by size and when you last opened them.

<img src=".github/assets/apps.webp" alt="The Apps screen in Diskwise in light mode, with each app's size, its data and when it was last opened" width="100%">

## Also in Diskwise

- **Large Files** lists every file over 100 MB in your home folder, including packages such as the Photos library or a virtual machine.
- **Ports** shows the dev servers running on your Mac and the ports they hold.
- **Auto clean** steps in when free space runs low. It only takes what costs nothing to lose, and everything else waits until you review it.

There are also free guides to freeing up space on a Mac at [diskwise.app/guides](https://diskwise.app/guides?ref=github). Some to start with:

- [Is it safe to delete Install macOS, and how big is it?](https://diskwise.app/guides/delete-macos-installers?ref=github)
- [Why is System Data so high?](https://diskwise.app/guides/system-data?ref=github)
- [Delete Messages attachments](https://diskwise.app/guides/messages-attachments-mac?ref=github)
- [Shrink Docker.raw](https://diskwise.app/guides/docker-disk-space?ref=github)
- [Kill the process on a port](https://diskwise.app/guides/kill-process-on-port?ref=github)
- [Free up the space Chrome takes](https://diskwise.app/guides/chrome-storage-mac?ref=github)
- [mediaanalysisd taking up storage](https://diskwise.app/guides/mediaanalysisd?ref=github)
- [Clear the Lightroom cache](https://diskwise.app/guides/lightroom-cache-mac?ref=github)
- [Delete the aerial wallpaper videos](https://diskwise.app/guides/mac-aerial-wallpapers-storage?ref=github)

## Requirements

A Mac with Apple silicon (M1 or newer) running macOS 15 Sequoia or later.

## Releases

Diskwise updates itself from version 1.3 on. Full notes are in [CHANGELOG.md](CHANGELOG.md).

| Version | Date | What's new |
| --- | --- | --- |
| 1.9.6 | Jan 1, 2027 | Diskwise clears old build files and replaced copies of iPhone apps by itself. When space runs low it names the biggest thing, down to the app or dev server whose memory fills your disk. |
| 1.9.2 | Dec 29, 2026 | When space runs low, Home starts with what fills your Mac, biggest first. Temporary files carry the name of the app that left them, and a notification takes you straight to the biggest thing. |
| 1.9.1 | Dec 24, 2026 | Lists and pop-ups open smoothly, every click counts the first time, temporary files are one short list in Clean, and Diskwise has a new icon. |
| 1.9 | Dec 23, 2026 | Optional sign-in keeps your settings in step across your Macs and shows your licence in one place. Ports is a calmer list, clicks answer faster, updates are easy to spot, big temporary folders show up in Clean, and the setup works on macOS 27.3. |
| 1.8.1 | Dec 22, 2026 | Your Claude plan numbers stay right when Claude is open in several windows, and old numbers stay out of the menu bar. |
| 1.8 | Dec 21, 2026 | Calmer motion, matching controls, feedback from inside the app, and a simpler Storage card. |
| 1.7 | Dec 20, 2026 | Apps and Large Files get their own screens, plus Settings with Send Feedback, smoother motion and a new icon. |
| 1.6 | Dec 19, 2026 | A simpler Home and menu bar panel, and shortcut keys that show when you hold Command. |
| 1.5 | Dec 19, 2026 | A new look with a sidebar, light mode and a new icon. |

## Our other Mac apps

- Papervale, our live wallpapers for Mac, has its download here. See it at [diskwise.app/papervale](https://diskwise.app/papervale?ref=github).
- Shrinkvale, our app that shrinks and converts files, is downloaded from here too. See it at [diskwise.app/shrinkvale](https://diskwise.app/shrinkvale?ref=github).

## Not the open-source DiskWise

Diskwise from [diskwise.app](https://diskwise.app/?ref=github) is its own Mac app, made by Ali Codes, and diskwise.app is the only place to get it. A free open-source app on GitHub, an App Store app and Wise Disk Cleaner for Windows have similar names, but other people make them and they aren't related to Diskwise.

## Help

[Open an issue](../../issues/new) for a bug or an idea, or email support@diskwise.app. This repository holds the release notes and is the place to report a bug or ask for a feature. The app's code isn't here.

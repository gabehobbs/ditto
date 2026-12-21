# Ditto

A Mac app for downloading videos, and converting them if you want. Paste a link to get a video, just its sound,
or only part of it. Then keep it as it is, or convert it to the format you need.

Ditto is in beta.

## Download

Get the latest `Ditto-<version>.dmg` from [Releases](../../releases/latest).

You need a Mac with Apple silicon (M1 or newer) and macOS 26 or later.

## Install

1. Open the DMG and drag Ditto onto the Applications folder.
2. Open Ditto from Applications. The first time, macOS says it can't check the app for malicious software.
   Click **Done**.
3. Open **System Settings › Privacy & Security**, scroll down, and click **Open Anyway** next to Ditto.
   Confirm, and Ditto opens.

After that it opens normally. Ditto isn't from the App Store or notarized by Apple, which is why macOS asks this
once.

On first launch Ditto downloads the tools it uses (yt-dlp, ffmpeg and deno), which takes a minute.

## Updates

Ditto checks for a new version each time it opens and asks before it installs anything. An update waits for
downloads to finish. You can turn that check off, or check right away, in **Settings › General**.

This repository only holds the downloads and the update feed (`appcast.xml`).

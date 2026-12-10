# AndroLuaX English

<p align="center"><img src="icon.png" width="128" alt="AndroLuaX app icon"></p>

An English edition of **AndroLuaX** — a Lua IDE for Android that lets you write and package Android apps on the phone itself.

This build is the upstream app **translated from Chinese into English**. Nothing in how the app works has been changed: no feature added, removed or altered.

- **Original app:** AndroLuaX v3.4 (5.0.18) (Material 3) by Jesse205
- **Based on:** AndroLua+ 5.0.18 by nirenr
- **English translation:** Shri Govind, Tech Drishti
- **Package name:** `com.jesse205.androlua.androidX.material3`
- **Size:** about 13 MB

## What is translated

- The main interface: menus, dialog titles, buttons, toasts and status messages
- The welcome screen and the user agreement text
- The version-history screen
- The in-app credit dialog (see below)

## What is not translated

- The Chinese language resources (`values-zh-rCN`, `values-zh-rHK`, `values-zh-rTW`) are left in place, so a phone set to Chinese still shows Chinese.
- Some text inside the bundled help pages and code samples is still Chinese. These are being translated in a later release.
- Lua code you write, and the Java/Android API names, are unchanged — they must stay as they are.

## The first-run screen

On first launch the app shows a short dialog:

- Title: **Translated by Shri Govind**
- The full list of links under **Connect with us**
- A **Show description** button that expands a note explaining what was translated
- A **Don't show again** checkbox — tick it and the dialog never appears again
- A single **OK** button

## Requirements

- Android 5.0 (API 21) and above
- Works on both 64-bit (arm64-v8a) and 32-bit (armeabi-v7a) phones

## Install

1. Uninstall any older AndroLuaX first — this build has a new signature, so it will not update over an existing copy.
2. Install the APK. If Android asks, allow installs from this source.
3. Open the app and grant the storage permission it requests. The IDE needs it to read and write project folders.

## Links

- Website: https://tech-drishti.vercel.app
- Telegram group: https://t.me/Techdrishti
- Telegram channel: https://t.me/tech_drishti
- Feedback bot: https://t.me/techdrishtibot
- WhatsApp community: https://chat.whatsapp.com/IJGG6AhSudzD1NSwfQuCpX
- WhatsApp channel: https://whatsapp.com/channel/0029VbDEYaH6rsQyXMCcGo1S
- YouTube: https://www.youtube.com/@TechDrishti-o6c
- Second channel: https://www.youtube.com/@DrishtiTalesOfficial
- Email: shrigovind8090@gmail.com

## Licence and credits

AndroLuaX is released under the **MIT licence**. This English edition keeps the same licence, and the original copyright notice belongs to Jesse205 and the AndroLuaX contributors.

- AndroLuaX: https://github.com/AideLua/AndroLuaX (MIT)
- AndroLua+ by nirenr: https://github.com/nirenr/AndroLua_pro
- Upstream project page: https://gitlab.com/Jesse205/androluax/

Nothing here is affiliated with or endorsed by the upstream authors. This is a community translation.

## Releases

Each release attaches the signed APK. Later releases will continue the English translation — the help pages and any remaining Chinese text.

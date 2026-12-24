# Changelog — BlackBerry KEY2 (athena)

## New features

### Keyboard shortcuts

- **Keyboard shortcuts:** System > Buttons now includes a Keyboard shortcuts page with stacked Short press and Long press sections of circular A–Z keys; assigned keys show the chosen app or action icon. Tapping a key opens a unified action sheet with search and Apps, Dial & SMS and Device control tabs. Apps opens first by default, lists installed apps sorted for the selected letter first, and pins the currently assigned shortcut first; Dial & SMS offers quick actions to send a message or email plus a scrollable contact grid for direct speed dial; Device control offers 24 built-in actions such as voice search, speed dial, messages, recent apps, search assistant, camera, screen off, media playback, flashlight, calendar events, home, last app, split screen, screenshots, ringer mode, volume, brightness and notifications. The selected shortcut is shown in the sheet header and can be removed there.

- **Defaults and shortcuts:** Long-press shortcuts have defaults (Contacts, Compose email, Screen off, Calendar, Settings, Search assistant and Voicemail; Chrome is used for B when installed) and can be changed or cleared. Holding the Speed Key with a letter runs its short or long shortcut anywhere; plain letter keys run home-screen shortcuts on any launcher except while typing in a text field.

  ![Keyboard shortcuts page showing the Short press and Long press key grids](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/keyboard-shortcuts-editor.png)
  ![Shortcut action sheet on the Apps tab with Settings pinned first](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/keyboard-shortcuts-apps.png)
  ![Shortcut action sheet on the Device control tab with built-in actions](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/keyboard-shortcuts-device-control.png)

### Recents

- **Recents layouts:** Recents offers three layouts: Rolodex, Tiles and Masonry. All three use rounded cards, and Tiles and Masonry keep the status bar readable with a backdrop while cards scroll underneath.

- **Rolodex:** A vertical deck of recent apps. The active card stays pinned at the bottom as a title-only bar while recent apps stack above it; scrolling or flinging cycles those cards without moving the active card until it is tapped. Scrolling up also settles into a docked view where one card sits at the top and the next two share the remaining space equally; scrolling back reverses the same steps. A 9-dot indicator shows the position in the deck, and the CLEAR ALL pill clears all recent apps while keeping its label readable over any card title.

  ![Recents in the Rolodex layout with the CLEAR ALL pill and 9-dot indicator](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/recents-rolodex.png)

- **Tiles:** Six square cards in a 2×3 grid that scrolls vertically. Cards can be dismissed by swiping in either direction or with the close button, and the remaining cards move into the freed slot.

  ![Recents in the Tiles layout as a 2x3 grid of square cards](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/recents-tiles.png)

- **Masonry:** A varied card grid with two cards across the top, a stacked pair beside one tall card and a full-width large tile at the bottom; the arrangement varies from page to page.

  ![Recents in the Masonry layout with mixed card sizes](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/recents-masonry.png)

- **Transitions and layout switching:** Changing the Recents layout no longer restarts the launcher or flashes the navigation bar, and the chosen layout is used the next time Recents opens. Opening Recents zooms the app into its card with its live content inside, and tapping a card or pressing Recents again scales it back out. Switching apps right after a layout change targets the new layout immediately. Launching a card expands the app from its card content to fullscreen, and swiping a card back below the dismiss threshold snaps it into place.

## Improvements

- **Mobile Services:** The SIM screen is now called Mobile Services and keeps the active SIM card pinned at the top with a colourful Material 3 Expressive SIM icon. Network & Roaming puts Wi-Fi Calling, Mobile data and Roaming on the main screen as direct switches, with Wi-Fi Calling above Mobile data and Wi-Fi Calling/Roaming showing only On or Off. Access Point Names lists each APN with its value on the same screen. All rows use the Settings 60dp grid with expressive icons, aligned titles and chevrons.

- **Data Saver:** The Control Centre row shows a single On/Off state beside its chevron. Inside Data Saver, every app appears in one scrollable list with a switch on the right, in the same position and style as the Background App Manager. An All / On / Off filter sits above the list and defaults to All. On/Off replaces the old Restricted/Unrestricted wording, the per-app summary subtitles are gone, and the separate Unrestricted mobile data menu has been removed.

- **Keyboard wake:** BlackBerry Settings > Keyboard has a new switch that controls whether pressing a hardware key wakes the phone. PIN entry still wakes the phone, including the Alt-layer digit keys.

- **Background App Manager:** A new Show system apps switch is off by default. Turning it on or off now shows and hides system apps reliably instead of inverting the list.

- **Very Low vibration:** Every Vibration & haptics slider now includes Very Low. The vibrator runs it at a faint but perceptible strength, the preview uses the selected strength, and the slider dots have been removed.

- **Control Centre:** Battery moved to the top, and Connection Preferences is merged into Control Centre with Bluetooth removed. The screen is grouped logically, Connected Devices appears only when a device is attached, and the separate Other devices label is gone. Single-word states such as Automatic, Off and On sit at the end of the row, and USB and Google Cast statuses sit inline immediately before the chevron. The Calls & SMS and Mobile Network Security rows have been removed.

- **Private DNS:** The summary now shows the mode that is actually configured — Automatic, Off, Cloudflare DNS or the provider hostname — instead of a generic On label.

- **Sound & Vibration:** All six volume rows use the colourful Material 3 Expressive circle icons, including the vibrate and muted variants. The Ring and Notification circles also show their ring and bell glyphs.

- **Physical keyboard:** Keyboard > Physical keyboard layout now offers Automatic plus QWERTY, AZERTY and QWERTZ. Automatic uses the built-in keyboard's hardware layout when known, then the current keyboard app's hint, then the system language; a manual choice always wins and is applied live to the modifier keys.

- **Settings homepage:** The account row shows the signed-in Google account's profile name, phone number and email, with the real profile photo downloaded and cached; the profile is refreshed automatically in the background at boot, and a colour-matched initials avatar is used when no photo exists. Nothing is hardcoded or bundled.

- **Home screen:** Home settings has a new Show icon labels on dock switch beside the desktop and drawer label switches. It is off by default, and when enabled the dock makes room for readable app names that refresh live without restarting the launcher. The desktop and drawer label switches remain independent.

- **Localization:** Custom Settings labels now live in a shared `strings_custom.xml` and are translated into the 32 configured LibreTranslate languages, with existing AOSP translations reused where they match. The manual en-GB "Control Centre" override is preserved, and format placeholders such as `%1$s` and `%1$.1f%%` are kept intact. Translation sync, validation and patch updates use one tool (`~/scripts/settings-translations.sh`); every build validates the locale files read-only before compiling and stops early on missing or malformed translations. `TRANSLATE_BEFORE_BUILD=1` optionally syncs changed strings first, while the device patch is refreshed explicitly for changed strings.

## Fixes

- **Keyboard:** Plain presses of unconfigured BlackBerry keys no longer move the focus highlight between home-screen icons or Quick Settings toggles.

- **Keyboard:** When Function is set to Ctrl, Function plus a letter is now sent as Ctrl plus that letter instead of firing a Speed Key shortcut chord. Function alone still performs its configured action.

- **Keyboard:** Top-row typing and upward keyboard swipes no longer trigger accidental Back, Home and Recents presses. Credit to [@zapaca](https://github.com/zapaca) and [@tim-ecoder](https://github.com/tim-ecoder).

- **Battery:** Removed Battery light and Charging control from the Battery screen. Pulse if battery low and Turn off when fully charged now live in Notification light under a new Battery section.

- **Buttons / System navigation:** Restored the On-screen navigation bar switch (Settings > System > Buttons) and the System navigation menu (Settings > System > Gestures). Turning the on-screen bar on shows 3-button navigation or the gesture pill as configured, and disables the physical capacitive keys and their backlight; turning it off re-enables the physical keys and shows no on-screen bar or gesture pill. The disabled state is restored on boot before the lock screen, and changes apply live without a restart.

- **Quick Settings:** The date is now left-aligned with the large clock.

- **Accessibility:** The entry names are now Cursor & touchpad and Physical keyboard, without the redundant word Accessibility.

- **Chevrons:** Home-page and Control Centre chevrons now share the Account row's size, alignment and right inset, so they no longer sit in different columns.

- **Battery:** Removed the empty gap between Battery manager and Battery information.

- **Battery:** Removed the extra gap between the battery percentage/charge block and the Battery usage summary section below it.

- **Wallpaper & Styles:** Removed the built-in solid default wallpaper tile, so the carousel starts with the partner wallpapers.

- **Calls & SMS / Wi-Fi Calling:** Opening the page no longer crashes when the subscription list refreshes; the telephony callback is now registered once per SIM.

- **Keyboard backlight:** All keyboard backlight settings except the brightness slider now apply, and Only light on press no longer crashes BlackBerry Settings.

- **Spacebar:** Page-scroll no longer swallows SPACE in terminal and SSH apps such as Conduit. Text fields receive a normal space, and real scrollable content still pages with Space and Shift/Alt+Space.

- **Settings > System:** Fixed mislabelled entries such as Buttons showing as Backlight and System profiles showing as Create new profile. The stale package-parser cache is cleared on reboot so LineageParts labels and summaries resolve correctly.

- **Physical keyboards:** Opening Settings > Keyboards > Physical keyboards no longer flashes hidden or duplicate rows. The keyboard device and Options group appear once in their final positions from the first frame, and unavailable Accessibility and Extras entries stay hidden during the transition.

- **Dialer:** Missed calls from WhatsApp and other VoIP apps that store the caller's name without a phone number now show the contact name on the lock screen and in the missed-call notification instead of Unknown.

- **Wi-Fi hotspot:** The 5 GHz option in Settings > Hotspot > Speed & Compatibility is now enabled on the BlackBerry KEY2, and 5 GHz hotspots start reliably with automatic channel selection instead of failing on a DFS channel while Wi-Fi is connected. Clients can connect to the 5 GHz hotspot and share the active connection.

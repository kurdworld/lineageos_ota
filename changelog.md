# Changelog — BlackBerry KEY2 (athena)

## New features

- **Encryption & Upgrades:**
  - **Hardware-Backed Security:** Storage encryption uses the device's hardware security chip for stronger data protection. Apps can also store their cryptographic keys in secure hardware, though apps requiring strict hardware attestation (such as certain banking apps) may still fail to run.
  - **In-Place Upgrades:** Upgrading from LineageOS 22.2 preserves your existing data, though backing up with SeedVault beforehand is still recommended. ROMs by [@zzach](https://github.com/zapaca) and [@krab-ubica](https://github.com/tim-ecoder) can also upgrade in place—[@zzach](https://github.com/zapaca) has already verified a successful migration from his own ROM.
  - **Downgrade Warning:** Downgrading from Android 17 or 16 to 15 is not recommended and will fail. If you need to downgrade, you must perform a full data wipe and restore from a backup.

<br>

- **Settings homepage:** The Settings home page has a new account card at the top with the account photo, name, SIM phone number and email. The account card is separated from Airplane mode, the Mobile Services row shows the current SIM operator, and the Password & Keys and Wallpaper & Styles rows use their new names. The Google mark and chevron line up with the right edge of the other summaries, menu rows use a consistent 60dp height with 8dp text padding, and values such as Battery, Storage, Focus Mode and About phone are right-aligned. Battery shows just the percentage and Storage shows free space (for example `22.4 GB free`). The search bar stays hidden until you pull down from the very top; pulling down moves the account card and menus down instead of covering them, and scrolling up fades the bar away gradually. Hiding it again returns the home page to its initial position. The list is clipped below the status bar, so rows no longer scroll over the clock or status icons. Using the Material 3 Expressive style, menu icons on the System, Network & Internet, Accessibility, Storage, Users, Focus Mode and Control Centre screens now use the same larger 40dp pastel circles as the home page; the Do Not Disturb icon in Focus Mode is red.

  ![Settings homepage top, with the account card and search hidden](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/settings-homepage.png)
  ![Settings homepage bottom, from Apps to About phone](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/settings-homepage-2.png)
  ![Search revealed by pulling down from the very top](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/settings-search.png)

<br>

- **Vibration & haptics:** Vibration & haptics opens straight to individual intensity sliders for ring, notification, alarm, touch, media and keyboard instead of per-category on/off switches. Each slider controls Off/Low/Medium/High for that category independently, its Off and High labels sit either side of the slider track, the rows are compact, and the slider icons are accent-coloured. There is no separate Customise switch. Keyboard vibration strength now works on the KEY2 through the keyboard slider.

  ![Vibration and haptics intensity sliders](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/vibration-haptics.png)

<br>

- **Background App Manager:** Control Centre > Background App Manager opens a new screen with a Background apps master switch, a Sort by dropdown and a switch for every installed app. Each app has three states: Allowed, Optimised (the platform default) or Restricted; the switch is on for Allowed and Optimised, and tapping an enabled row opens the three-choice dialog. Under each app name the subtext shows `Used: 0.1%` on the first line and `Background: Allowed`, `Background: Optimised` or `Background: Restricted` on the second. Turning the master switch off snapshots each app's choice and restricts every listed app; turning it back on restores those choices. Sort by offers App name (A–Z), Restricted apps first, Optimised apps first, Allowed apps first and Background usage (high to low), and the row summarises the selected order. The screen uses Android's `RUN_ANY_IN_BACKGROUND` app-op, the same restriction used by Battery Saver and the app info battery screen. App-op writes run one at a time on a background thread, and the master switch is disabled while they are applied. The separate App battery usage entry in Apps was removed.

  ![Background App Manager with the master switch, Sort by and per-app states](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/background-app-manager.png)
  ![Allowed, Optimised and Restricted choices for an app](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/background-app-manager-modes.png)

<br>

- **Control Centre:** A new Control Centre menu (Control Center in US English) on the Settings home page, below VPN in the connectivity group, puts network, device, permission and battery controls in one place. Its summary reads Network, devices, permissions & battery, and each entry uses the same Material 3 Expressive pastel-circle icons as the home page. It has four sections:
  - **Network & Internet:** Hotspot & Tethering, Data Saver and Private DNS.
  - **Other Devices:** USB and Connection Preferences (Bluetooth, Android Auto, NFC).
  - **Permissions & Security:** Permission manager (moved from Security and privacy), Special app access (moved from Apps) and Restrict USB (moved from Security). Permission manager groups permissions into Location & personal data, Communication, Media & sensors, and Health, alerts & more. Special app access is grouped into Display & alerts, Device & connectivity, and Files, apps & data. Restrict USB offers Deny USB connections, Allow USB connections when unlocked, and Always allow USB connections.
  - **Battery:** Background App Manager (moved from Battery), unchanged with its single app list and Sort by.

  Searching Settings for any of these opens it in Control Centre. Notifications stays on the home page, now grouped into App notifications, Privacy & lock screen, Alerts & behaviour and System, with coloured icons.

  ![Control Centre menu with its section headers and pastel icons](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/central-management.png)
  ![Permission manager grouped into sections with coloured icons](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/central-management-permission-manager.png)
  ![Special app access grouped into Display & alerts, Device & connectivity, and Files, apps & data](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/central-management-special-app-access.png)
  ![Background App Manager opened from Control Centre](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/central-management-background-app-manager.png)
  ![Restrict USB options](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/central-management-restrict-usb.png)

<br>

- **Focus Mode:** Modes is renamed Focus Mode and moves on the Settings home page to directly below Sound & vibration. The Focus Mode screen and Settings search use the new name.

  ![Focus Mode directly below Sound & Vibration](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/settings-focus-modes.png)

<br>

- **Keyboard touchpad:** One-finger swipes scroll and fling like the retail firmware, with horizontal and vertical movement locked to one axis so a diagonal swipe does not scroll both ways. One-finger edge gestures can go Back, Home or Recent apps: swipe in from the left or right edge to go back, swipe up from the bottom edge to go home, or swipe up and pause for recent apps. Three-finger movement scrolls like any other touchpad swipe. The Keyboard touchpad and Keyboard scrolling Quick Settings tiles switch the surface and swipe scrolling on and off, and Settings > System > Touchpad > Reverse scrolling changes the swipe direction. The Touchpad screen explains the one-finger gestures.

  ![Touchpad gesture help and scrolling options](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/keyboard-touchpad.png)

<br>

- **Hardware spacebar:** SPACE page-scrolls real content scrollers instead of acting as a confirm key, so pressing it cannot click whatever currently holds the invisible focus. On Settings this stops the spacebar from opening search from the homepage or pressing Back after entering a submenu. Space still types in text fields; lists, NestedScrollView pages and web pages scroll down by about a screen, Shift+Space or Alt+Space scrolls up, and Enter/DPad Center still activate the focused view. The lock-screen clock and the Smart Launcher page no longer move, because only views that are real scroll containers or view groups with a scroll range are scrolled. Alt+Space keeps scroll-up available when Shift+Space is assigned to the IME switcher; the switcher default remains Alt+Enter.

<br>

- **Hardware keyboard and buttons:** The Sym, Function and Convenience keys can be remapped in System > Buttons to Ctrl, Tab, Super or any installed app. Sym and Convenience keep separate short, long and double-press actions, Function has one action, and every trigger remembers its own custom app. The Function key works as a held Ctrl or Super modifier, so shortcuts reach the focused app. Alt+Enter opens the input-method picker (Shift+Space, Ctrl or SYM can be selected instead). Settings > Keyboard adds a physical layout override (QWERTY, AZERTY or QWERTZ), and the German QWERTZ mapping is corrected.

<br>

- **PIN entry:** Typing a PIN on the physical keyboard now wakes the phone and opens the PIN bouncer. Alt-layer letter keys type 1–9 in PIN and dial fields (W/E/R/S/D/F/Z/X/C), and Enhanced PIN privacy no longer lags because the dots and field width snap instead of animating for every key.

<br>

- **Power button:** System > Buttons > Power button offers Long press for torch again, and double-pressing power can launch any installed app through the same icon picker used by the other button actions.

<br>

- **Quick Settings colours:** The tiles use the same colours as the Settings home page instead of plain grey icons. The colours stay easy to read in both light and dark theme. Active tiles and the brightness slider follow the system theme colour instead of a fixed blue accent.

  ![Quick Settings tiles with the new colours](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/quick-settings-colours.png)

<br>



<br>



<br>

- **Lift to wake:** Lift the phone from a flat, face-up position and tilt it towards you to turn the screen on; a raise only counts after the phone has been resting still and flat, and the detector measures the total tilt from that resting pose (starts at 10°, confirms at 14° for 80 ms, or wakes immediately at 22°) so it works regardless of how the wake-up accelerometer is mounted. The gyroscope is not required. Tilt it back down towards the desk to turn it off again, unless you have touched the screen. Lying the phone on its side or moving a phone held upright towards or away from your face no longer wakes it. You can turn this off in Settings > Display > Lift to wake.

  ![Lift to wake in Display settings](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/lift-to-wake.png)

<br>

- **EXPERIMENTAL - Unified call history:** Phone Recents now shows WhatsApp calls alongside SIM calls: incoming, outgoing and missed voice and video calls, each with the WhatsApp icon, the WhatsApp name and the call type (`WhatsApp - Voice call` or `WhatsApp - Video call`). Missed WhatsApp calls are bold and counted on the Call history tab, and Dialer posts a missed-call notification with a **Call back** action. Tapping a WhatsApp row's call or video button, or that **Call back** action, starts the WhatsApp call straight away when WhatsApp lists the caller in Contacts (WhatsApp does this only when it is registered on this phone, not when it is linked to another phone). Otherwise it uses WhatsApp's own missed-call **Call back** while WhatsApp still shows it, or opens the caller's WhatsApp chat so the call is one tap away, or opens WhatsApp when the number is unknown. Dialer asks for notification access once on first launch so WhatsApp calls can be captured; the list refreshes automatically when a call is logged. Other VoIP apps appear the same way once they log calls to the unified call log, with their icon and name, and their call and video buttons return through the app's Telecom account where it supports it; if the app has not registered its account yet after a reboot, Dialer asks you to try again instead of falling back to the SIM.

  ![WhatsApp voice and video calls in Phone Recents with the app icon, call type and missed-call badge](https://raw.githubusercontent.com/kurdworld/lineageos_ota/main/screenshots/unified-call-history.png)

## Fixes

- **Boot:** The virtual navigation bar no longer flashes during boot on the KEY2, which has no on-screen navigation bar.

- **Browsers:** Brave and Chromium tabs no longer crash on the 4.19 kernel; the sandboxed zygote ignores capabilities the kernel does not recognise, as the Java zygote already did.

- **Calls:** Incoming WhatsApp, Signal and Telegram calls no longer end before you can answer them. Calls made over Wi-Fi or the internet now use the phone's proper call audio, so sound works correctly through the earpiece, speaker, wired headset and Bluetooth. Music playing over the car's Bluetooth call audio is paused when a VoIP call starts and resumed when it ends.

- **Camera privacy:** Turning camera access off now keeps the camera off. Instead of switching the sensor to a black test pattern while it stayed powered, CameraService disconnects the app and returns `ERROR_CAMERA_DISABLED` until the camera is unblocked. Turning the camera off with the Quick Settings tile also ends a session that is already streaming, and switching between photo and video cannot reopen it.

- **Display and timeout:** The screen turns off after 30 seconds by default; installs still carrying the old 30-minute, 60-second or 15-second default are migrated on the next boot. Car and desk dock modes no longer hold the screen awake while charging, and the Developer options Stay awake switch is off by default. Display size defaults to 380 dpi and font scale to 1.0.

- **Encryption and key storage:** PIN and fingerprint verification stay hardware-backed through the QTI gatekeeper/keymaster TEE, and enrollment works after the encryption changes. TEE keystore keys work, and the keystore2 shared-secret handshake no longer retries the AOSP KeyMint 4.0 software service forever.

- **Haptics:** Physical key and button feedback now uses full-amplitude waveforms for long press, virtual key, keyboard tap, context click and power long-press. Fingerprint unlock and reject also use the device's full-strength biometric constants with longer pulses, giving the motor time to spin up so the feedback is clearly felt.

- **Navigation buttons and backlight:** The navigation buttons no longer blink on and off while the phone is charging and connected to Android Auto, and the physical keyboard backlight no longer flickers while the screen brightness changes. Setting the button light timeout to Disabled now keeps the buttons lit, and the brightness sliders follow your finger and reach full brightness at the end.

- **Notification LED:** The notification LED colour picker previews the chosen colour while the screen is on.

- **Recents blur:** Opening Recents and switching apps no longer stutters on the full-screen wallpaper blur. The render engine now blurs at half the previous linear resolution, cutting the blur work to roughly a quarter while the visible blur strength stays the same. Blur remains on in Recents, the notification shade and the rest of the UI.

- **Responsiveness:** Touching the screen now holds both CPU clusters at 1.4 GHz or higher, with a memory bus floor, until the screen stops changing; the old touch boost ended after only 58 ms. Opening an app runs both clusters and the memory bus at full speed for up to 5 seconds, ending as soon as the app is drawn, and blur in the notification shade and Recents gets a GPU floor. Swiping between home screens and through Recents drops far fewer frames, and the clocks return to normal as soon as the phone is idle. Battery Saver limits still apply.

- **Settings:** Choosing a Custom app in System > Buttons no longer crashes Settings. Pages that query the radio no longer freeze for about two seconds. Other Settings menus now use the same compact 60dp rows with 8dp text padding as the home page. The System > Gestures menu is no longer exposed, and One-handed mode and Circle to Search are removed from Settings as well.

- **Setup Wizard:** Setup Wizard buttons are back to their normal size. The large Start and accessibility buttons, the footer buttons, and the theme and navigation toggles now match the rest of the system instead of being oversized.

- **Tap to sleep:** The Tap to sleep option has been removed from Display settings, and the double-tap-to-sleep gesture is disabled by default.

- **Touchpad:** Three-finger movement scrolls like any other swipe, and swiping no longer crashes the foreground app: the touchpad handler reads the reverse-scrolling setting as the current user instead of asking for another user's settings.

- **Updater:** System update > Recent changes opens the rendered Markdown changelog from the `lineageos_ota` repository instead of the generic LineageOS device changes page.

- **Video playback:** Moving a video on screen in apps such as X no longer stalls playback for about two seconds; the hardware decoder reconnects to its new surface with the correct generation number.

- **Wi‑Fi calling and mobile data:** Mobile data works without Wi‑Fi because the IWLAN poll no longer stalls at `POWER_OFF`. Calls over Wi‑Fi no longer depend on experimental services, and outgoing Wi‑Fi calls now work in aeroplane mode with only Wi‑Fi connected. A permissions problem that could affect some carrier features has also been fixed.


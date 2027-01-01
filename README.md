# UbiFixIt

**Everything a fresh Windows 11 needs, in one app.** UbiFixIt is a free tool by UberyaStudios. It sets up a new or slow PC in a few clicks, and its tweaks can be undone in History.

## What it does

- **Simple start screen:** three big choices (unblock apps and sites, set up a new PC, make a slow PC faster) that take you through it step by step. All tools stay one click away.
- **Install:** popular apps (browsers, Discord, Steam, 7-Zip, VLC and more) in one go, and updates for the ones you have.
- **Debloat:** removes ads, suggestions, Copilot and the built-in apps you never use, in four levels; the fourth, "Old PC", makes an old or slow PC lighter. Each change says what you give up.
- **Tweaks:** 100+ settings such as the classic right-click menu, End task on the taskbar, dark mode, file extensions and privacy options.
- **Network:** fixes blocked Discord and Roblox with **Fix it** — encrypted DNS first, then packet reshaping (ByeDPI, zapret2, zapret, GoodbyeDPI), asking before the deeper steps. When a network blocks name lookups, it runs its own local DNS so apps can still connect, and **Fix my connection** on the Home page gets you back online when a sign-in page or forced DNS breaks things. Tick **Also fix the websites in my browser** to fix blocked sites in Chrome, Edge, Firefox, Opera, Brave and Vivaldi too. If an app still fails, **Still not working?** tries the next way. **Scan** writes a file you can send, and tells you when another unblocking tool is in the way.
- **Wi-Fi with a sign-in page:** on a café, mall or school Wi-Fi, UbiFixIt steps aside by itself, opens the sign-in page and tells you when you are online. This also works while UbiFixIt is closed, through a small task in Task Scheduler (switch it off in Settings → In the background).
- **Sites:** tick blocked sites such as Wattpad, Bitly and Pastebin, see which ones are closed on your connection, or press **A site does not open right** and UbiFixIt finds the site's blocked addresses by itself (Network → Sites).
- **Repairs:** no sound, Bluetooth, a stuck printer or a stuck Windows Update. It looks first, tries one thing at a time and asks whether it worked. When the Bluetooth adapter has disappeared from Windows, it searches for it again and shows what else can bring it back. It also lists devices that do not work, says what crashes point to, why the PC is slow and how worn the battery is, and gives a game the strong graphics card on a PC with two.
- **Privacy:** writes the letter that asks a company to delete your data (KVKK or GDPR) and reminds you after 30 days; you send it from your own email. The leak check says whether a password is in a known leak, without sending the password.
- **Phone:** sets up an Android phone over a USB cable, without root: the whole phone (every app and browser, with encrypted DNS) or only the apps you choose. It also installs or updates Discord and Roblox where Google Play doesn't offer them (Settings → Advanced tools).
- **Security:** runs Microsoft Defender scans and updates and checks the firewall, SmartScreen and more. It never turns any protection off.
- **Macro:** record and play macros, plus an auto clicker and hotkeys (Settings → Advanced tools).
- **Profiles:** save how this PC is set up and set up another PC from it (Settings → Advanced tools).
- **History and Put things back:** see every change, undo tweaks, and bring back removed Windows apps that Windows still has a copy of.
- **In the background (optional):** close UbiFixIt to the tray next to the clock, and let it start with Windows.

English and Türkçe, switchable at any time.

## Download

Go to **[Releases](../../releases/latest)** and download one of these:

- `UbiFixIt-<version>-setup.exe`: the installer (recommended).
- `UbiFixIt-<version>.zip`: no install. Unzip it and run `Start UbiFixIt.cmd`.

The app checks this page once a day and tells you when a new version is out. It also picks up newer **[fix lists](lists)** for the Network page, checked before use, so fixes can improve between versions. To update, go to **Settings → Update now**: UbiFixIt downloads the new version, checks it and opens again by itself. Your settings and history stay. (You can also install the new setup over the old one.)

**To uninstall**, go to **Settings → Uninstall UbiFixIt**, or use Windows' **Settings → Apps → Installed apps**. Either way, the network tools UbiFixIt set up are removed and your DNS is put back.

**The first time you run it**, Windows may show "Windows protected your PC" because the app is not signed. Click **More info → Run anyway**. UbiFixIt asks for administrator rights because it changes Windows settings.

## Needs

Windows 11, 64-bit. An internet connection for installing apps and for the network fixes.

## Contact

Problems or ideas: **uberyastudios@gmail.com**. In the app, **Report a problem** in the side menu makes a file you can send. It holds no IP address, user name or PC name. It can add a picture of the page you were on: look at it before you send it.

## Third-party tools

UbiFixIt includes or downloads these official tools, each under its own licence (see `engines\THIRD-PARTY-NOTICES.txt` in the app folder): ByeDPI, zapret2, zapret, GoodbyeDPI, WinDivert, DnsCrypt-Proxy, ProxiFyre, Windows Packet Filter, Cloudflare WARP (only when you choose it), and for the Phone page Google's Android platform tools, ByeByeDPI and Rethink (downloaded only when you use it).

© UberyaStudios

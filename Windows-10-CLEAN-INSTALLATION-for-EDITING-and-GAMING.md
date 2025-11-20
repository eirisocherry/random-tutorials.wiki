<details>
<summary> Getting ready </summary>
<br>

- View and backup your Windows 10 Licence Key (if you have a legal one): https://internet-lab.ru/winkey  
- Backup all your valuable data (passwords, game configs, plugins, scripts, presets, videos, photos etc) to a cloud or another disk that doesn't have windows installed on  
- Download Windows 10 ISO and make a bootable usb flash:  
Windows 10 ISO: https://uupdump.net/selectlang.php?id=c3d000fb-037b-488b-bf52-7530171bfbd3  
Rufus (bootable usb flash maker): https://rufus.ie/en/  

<br>
</details>



<details>
<summary> What NOT TO DO after windows installation </summary>
<br>

<details>
<summary> >>> Drivers </summary>
<br>

<img width="763" height="321" alt="Screenshot_3" src="https://github.com/user-attachments/assets/fdc31b3e-50a6-40b6-a772-7280327cbaa0" />  


Almost all necessary drivers will be automatically installed by Windows Updates  

Missing drivers should be installed manually from official websites  
Things that usually require manual drivers installation: GPU, Audio Interface, Microphone, fancy Mouse/Keyboard/Headphones  

Do not use any software that automatically installs/updates all drivers such as driver booster, driver pack etc  
They will most likely break or infect your system  

If you have a really old pc/laptop, then some drivers may indeed be missing and impossible to find  
For such case you can try to use trusted Snappy Driver Installer: https://www.glenn.delahoy.com/snappy-driver-installer-origin/  
Do not install/update all drivers at once, select only those that you have problems with  

<br>
</details>


<details>
<summary> >>> Optimizers </summary>
<br>

<img width="790" height="559" alt="image" src="https://github.com/user-attachments/assets/f8a2b008-b1c5-4a7d-8d90-a168ca72c8f8" />  

DO NOT use any optimizers such as Windows Manager, AusLogics BoostSpeed, Advanced SystemCare, AVG PC TuneUp (TuneUp Utilities) and many other  
They will not increase your fps and most likely will damage your system  

<br>
</details>


<details>
<summary> >>> Antivirus </summary>
<br>

<img width="641" height="326" alt="image" src="https://github.com/user-attachments/assets/2a9bf3dc-ac09-44cb-befc-b742009034ec" />  

You have only two choises:

1) Always have antivirus enabled and never ignore its warnings
```diff
+ Pros  
+ Your data will be slightly protected  

- Cons  
- Performance expensive: antivirus always scanning your system in realtime  
- Financially expensive: you will be forced to use only licenced apps which are usually paid (no cracks, no unlicenced apps)  
```

2) Fully disable antivirus
```diff
+ Pros
+ Performance boost: no more realtime scanning by antivirus  
+ Everything is free: you can use any cracks and unlicenced apps  

- Cons
- Your data can be easily stolen, but it's okay, I will tell later why  
```

I saw a lot of people disabling antivirus for a moment to install a crack, then turning it on again thinking they're safe now  
Please, never do this bs! If a crack is infected, then your data will be stolen the moment you open an .exe file (toggling antivirus won't change anything)  

<br>
</details>


<details>
<summary> >>> Safety </summary>
<br>

<img width="661" height="369" alt="image" src="https://github.com/user-attachments/assets/c9b22e97-023e-4530-b9df-9076dcb2136e" />  

NEVER store sensitive data on your pc, especially credit cards and crypto  
If your pc is connected to the internet, you're already at a risk of being hacked  
If you install even one unlicensed application, browser extension, or a cracked program, you should assume your data has already been stolen  

For maximum security, get a second phone (preferably an iPhone) and use it exclusively for payments and storing sensitive data  
Avoid connecting to Wi-Fi, use cellular data as it is more secure  

<br>
</details>


<br>
</details>



<details>
<summary> First steps after windows installation </summary>
<br>

- Activate windows  
- Check for windows updates  
- Sync time and date  
- Show seconds: https://www.youtube.com/watch?v=_C84RVolDpM  
- Add additional keyboard layout if needed (ex: Russian Keyboard Layout)  
- Install GPU drivers:  
NVIDIA: https://www.nvidia.com/en-us/drivers/  
AMD: https://www.amd.com/en/support/download/drivers.html  

<br>
</details>



<details>
<summary> Important libraries (necessary for most programs and games to work) </summary>
<br>

Microsoft Visual C++ Redistributable:
- Official link: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170  
- Unofficial link (installs all c++ packages at once): https://www.majorgeeks.com/files/details/visual_c_redistributable_runtimes_aio_repack.html  

.NET Framework: https://dotnet.microsoft.com/en-us/download/dotnet-framework  
DirectX: https://www.microsoft.com/en-us/download/details.aspx?id=35  
Microsoft Edge WebView2: https://go.microsoft.com/fwlink/p/?LinkId=2124703  

<br>
</details>



<details>
<summary> Cleaning & Optimization </summary>
<br>

### Most impactful
- Scan and repair corrupted system DLL files  
- Disable Windows Defender real time protection  
- Disable Windows Defender: https://www.sordum.org/9480/  
- Disable Windows Updates: https://www.sordum.org/9470/  

### Windows 10 Tweaker: https://win10tweaker.ru/  
- Delete metro apps  
- Get full admin access (Stop and disable User Account Control)  
- Unlock classic "Windows Photo Viewer" (optional)  
<img width="610" height="461" alt="image" src="https://github.com/user-attachments/assets/3cdebae1-0bc3-4b47-a202-4097a7febc41" />  

### Other
- Disable defragmentation for ssd  
- Disable remote control  
- Adjust Visual Effects (I like to keep them balanced)  
<img width="411" height="521" alt="image" src="https://github.com/user-attachments/assets/572b7074-c7cb-4144-a8d3-89ea8d273a18" />  

<br>
</details>



<details>
<summary> Input lag fix </summary>
<br>

### General
- Disable game bar  
- Set powerplan to "High Performance"  

### Mouse
- Disable mouse acceleration  
- Vertical scroll: 6 (for faster scroll)  

### Keyboard
- Set "Repeat delay" to "Short"  

### Nvidia
- Adjust Nvidia 3d settings  
- Adjust Nvidia display settings  

### Properties of a <game>.exe
- Disable Fullscreen Optimization

### Timer Resolution
- Disable HPET  
- DPC Latency Checker  
- Timer Resolution  

<br>
</details>



<details>
<summary> Network </summary>
<br>

- Switch to Google DNS to 8888 8844  
- MAC Adress Changer (allows to bypass automatic bans in some games, ex: roblox): https://technitium.com/tmac/  

<br>
</details>



<details>
<summary> Visual </summary>
<br>

### General
- Set a black theme in windows personalization  

### Taskbar
- Hide search
- Hide weather
- Disable notifications and notification icon
- Disable bluetooth

### Desktop
- Pin "Recycle Bin" to the "Explorer"  
- Hide "Recycle Bin" from desktop  
- Hide "Learn about this picture": https://www.youtube.com/watch?v=VFSev5mIC2I  

### Folder Options
- Uncheck "Show frequently used folders"  
- Uncheck "Hide extensions for known file types"  
- Choose "Show hidden files, folders, and drives"  

### Other
- Enable advanced clipboard  

<br>
</details>



<details>
<summary> Apps </summary>
<br>

### Browser
Google Chrome: https://www.google.com/chrome/ (change downloads path)  

Extensions:  
- AdGuard: https://chromewebstore.google.com/detail/adguard-adblocker/bgnkhhnnamicmpeenaelnjfhikgbkllg  
- Dark Reader: https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh  
- Volume Master: https://chromewebstore.google.com/detail/volume-master/jghecgabfgfdldnmbfkhmffcabddioke  
- Global Speed (change audio speed with pitch enabled): https://chromewebstore.google.com/detail/global-speed/jpbjcnkcffbooppibceonlgknpkniiff (enable "change pitch" option)  
- Save image as Type: https://chromewebstore.google.com/detail/save-image-as-type/gabfmnliflodkdafenbcpjdlppllnemd?pli=1  
- WhatFont: https://chromewebstore.google.com/detail/whatfont/jabopobgcpjmedljpbcaablpmlmfcogm  

### Socials
Discord: https://discord.com/ (disable overlays and startup on launch)  
Telegram: https://desktop.telegram.org/ (portable)  
Steam: https://store.steampowered.com/about/  
SDA (steam authenticator for pc): https://github.com/Jessecar96/SteamDesktopAuthenticator  

### Media Player & Codecs
K-Lite-Codec-Pack: https://codecguide.com/download_kl.htm (decline infatica p2b installation)  
Quicktime codec: https://support.apple.com/en-us/106375  
UtVideo codec: https://www.videohelp.com/software/Ut-Video-Codec-Suite  

### Audio
Focusrite (drivers for focusrite audio interface owners): https://downloads.focusrite.com/focusrite/scarlett-3rd-gen/scarlett-solo-3rd-gen  

### Recording
OBS: https://obsproject.com/  

### Clips
LosslessCut (clips cutter): https://github.com/mifi/lossless-cut  
Handbrake (video converter): https://handbrake.fr/  
.NET 6.0 Desktop Runtime (required for handbrake to work): https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.36-windows-x64-installer?cid=getdotnetcore  

### Utility
Lightshot: https://app.prntscr.com/en/index.html (set "Pause" and "End" binds)  
DeskPins: https://efotinis.neocities.org/deskpins/  

### Coding
Notepad++: https://github.com/notepad-plus-plus/notepad-plus-plus/releases (Settings > Preferences > Dark Mode)  
Visual Studio Code: https://code.visualstudio.com/  

### Roblox
Roblox Account Manager: https://github.com/ic3w0lf22/Roblox-Account-Manager  
- Set framerate cap to 0: `C:\Users\<USER>\AppData\Local\Roblox\GlobalBasicSettings_13.xml`  

<br>
</details>
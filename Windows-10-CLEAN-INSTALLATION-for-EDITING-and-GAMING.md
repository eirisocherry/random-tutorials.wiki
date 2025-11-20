# Disclaimer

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
<summary> First steps after windows installation </summary>
<br>

- Active windows  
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

Microsoft Visual C++ Redistributable (for most programs): ###  
.NET Framework (for most programs): https://dotnet.microsoft.com/en-us/download/dotnet-framework  
RuntimePack Lite (for old programs): ###  
DirectX (for games): https://www.microsoft.com/en-us/download/details.aspx?id=35  
Microsoft Edge WebView2 (for programs that use built-in browser): https://go.microsoft.com/fwlink/p/?LinkId=2124703  

<br>
</details>



<details>
<summary> Cleaning & Optimization </summary>
<br>

### Most impactful
- Scan and repair corrupted system DLL files  
- Disable Windows Defender real time protection  
- Disable Windows Defender with an utility  
- Disable Windows Updates with an utility  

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

### Properties of the <game>.exe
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
- WhatFont: https://whatfonttool.com/  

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
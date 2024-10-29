<details>
<summary> Clips recording </summary>
<br>

Ut Video (.avi): https://www.videohelp.com/software/Ut-Video-Codec-Suite  
Dxtory (video recorder): [buy](https://exkode.com/dxtory-features-en.html)  

If you're using Vegas Pro and want to change avi's framerate  
Avifrate: https://github.com/bLightZP/AVI-frame-rate-changer  

If you want to be able to import 1k+ fps avi files into After Effects  
Influx: [buy](https://www.autokroma.com/Influx/)  

<br>
</details>



<details>
<summary> Making edit in Vegas Pro </summary>
<br>



<br>
</details>



<details>
<summary> Making edit in After Effects </summary>
<br>

1. Set 32-bit project for best results  
To fix 'overexposure/blending modes' apply `Levels` effect and turn `Clip to Output Black` and `Clip to Output White` to `On`  
2. Set framerate of your edit to <16/20/24> (these are the best framerates to make edits in)  
3. Effects
- Amazing grain: `Renoiser` effect from `RG Magic Bullet Looks` plugin  
Grain kills quality, don't use it for no reason!  
But if you really need it, then make it super strong, so youtube compression doesn't delete it  
- FXAA: https://www.plugineverything.com/fxaa  
- SimpleLight: https://www.youtube.com/watch?v=W4bK-22gUEk  
4. When you finished making your edit, render it in uncompressed 32-bit .exr:  
![image](https://github.com/user-attachments/assets/f5b35a6f-cfd6-4be6-be07-139ec31d6428)  
- DJV (image sequence previewer, that supports exr): https://darbyjohnston.github.io/DJV/  

<br>
</details>



<details>
<summary> Topaz upscale </summary>
<br>

Topaz Video AI 5.2.0 or higher: [buy](https://www.topazlabs.com/topaz-video-ai)  

Since Topaz doesn't support exr import, you need to render your edit in 16-bit tiff:  
![image](https://github.com/user-attachments/assets/e3ab39aa-4dbf-4314-9459-ab3f78df903d)  

<details>
<summary> >>> Topaz preset </summary>
<br>

![image](https://github.com/user-attachments/assets/c79b193c-2c5e-4819-9617-37619695b8e7)  
![image](https://github.com/user-attachments/assets/a26269ad-580f-4b48-85bf-9c8f367ffbac)  
![image](https://github.com/user-attachments/assets/6fdfe162-6438-42f0-a97f-bd4bbcf0f617)  

<br>
</details>

<br>
</details>



<details>
<summary> After Effects upscale </summary>
<br>

<br>
</details>



<details>
<summary> Final render </summary>
<br>

![image](https://github.com/user-attachments/assets/a9ea1011-8098-41e8-b2c0-f3878f698fca)  

For good quality on youtube, render in 4k resolution and 48-60 fps via `UtVideo YUV444 BT.709 VCM` codec  
If you want the best quality on youtube, then render in 8k resolution and 48-60 fps via `UtVideo YUV444 BT.709 VCM` codec  

<br>
</details>



<details>
<summary> Force AV1 (best youtube codec) </summary>
<br>

- Youtube uses AV1 codec only in 8k videos or popular full hd videos  

YouTube playback settings: https://www.youtube.com/account_playback  
![image](https://github.com/user-attachments/assets/a32ce426-a219-4234-8bd6-183993a4e295)  

<br>
</details>


<details>
<summary> Comparison </summary>
<br>

<br>
</details>
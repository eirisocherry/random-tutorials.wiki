<details>
<summary> Clips recording </summary>
<br>

<details>
<summary> >>> Ut Video Codec Suite </summary>
<br>

Ut Video (.avi): https://www.videohelp.com/software/Ut-Video-Codec-Suite  

<br>
</details>



<details>
<summary> >>> K-Lite Codec Pack (video player) </summary>
<br>

K-Lite Codec Pack: https://codecguide.com/download_kl.htm  

<br>
</details>



<details>
<summary> >>> Bandicam (video recorder) </summary>
<br>

Bandicam: [buy](https://www.bandicam.com/)  

![Screenshot_175](https://github.com/user-attachments/assets/3f9c3cad-723a-47ec-9f23-9053617000d9)  
![image](https://github.com/user-attachments/assets/2f9deebb-d973-4bce-8364-4a5f009bf9e2)  

<br>
</details>


<details>
<summary> >>> Dxtory (video recorder) </summary>
<br>

It doesn't detect some games, so I recommend you to use bandicam instead  
Dxtory: [buy](https://exkode.com/dxtory-features-en.html)  

![Screenshot_176](https://github.com/user-attachments/assets/1b569507-a547-45db-8a69-38b4ce5226a6)  
![Screenshot_177](https://github.com/user-attachments/assets/8ba2275d-51ea-40f2-8241-1e50276f875b)  

<br>
</details>


<details>
<summary> >>> AVI framerate changer </summary>
<br>

If you're using Vegas Pro and want to change avi's framerate  
Avifrate: https://github.com/bLightZP/AVI-frame-rate-changer  

If you want to be able to import 1k+ fps avi files into After Effects  
Influx: [buy](https://www.autokroma.com/Influx/)  

<br>
</details>


<details>
<summary> >>> LosslessCut </summary>
<br>

Allows you to instantly cut long videos into short videos without quality loss  
LosslessCut: https://github.com/mifi/lossless-cut  

<br>
</details>


<details>
<summary> >>> OBS (video recorder) </summary>
<br>

OBS: https://obsproject.com/  

Video Encoder Settings: `x264-params=keyint=12:min-keyint=1:ref=1:bframes=0:qcomp=0.8:aq-strength=0.5:dct-decimate=0:fast-pskip=0:deblock=-2,-2:cabac=0:trellis=0`  
![image](https://github.com/user-attachments/assets/cc3a980e-f7e0-4b62-b94d-6942a0617bc1)  

<br>
</details>


<br>
</details>



<details>
<summary> Making edit in Vegas Pro </summary>
<br>

### Project settings for the best quality and accurate colors
![image](https://github.com/user-attachments/assets/4c88f87b-e2e5-4150-90fe-18a185f8d008)  

### Render settings for lossless output
![image](https://github.com/user-attachments/assets/3f65e6b9-b6aa-4d06-89cf-5c1e57038bae)  
![image](https://github.com/user-attachments/assets/08f9d664-0ed3-4ed0-b289-ed954a05dbe9)  

<br>
</details>



<details>
<summary> Making edit in After Effects </summary>
<br>

1. Set 32-bit project for best results  
To fix 'overexposure/blending modes' apply `Levels` effect and turn `Clip to Output Black` and `Clip to Output White` to `On`  
2. Set framerate of your edit to 15-24 (these are the most cinematic ones)  
3. Effects
- Good grain: `Renoiser` effect from `RG Magic Bullet Looks` plugin  
Grain kills quality, don't use it for no reason!  
But if you really need it, then make it super strong, so youtube compression doesn't delete it  
- FXAA: https://www.plugineverything.com/fxaa  
- SimpleLight: https://www.youtube.com/watch?v=W4bK-22gUEk  

<br>
</details>



<details>
<summary> Rendering edit in 32-bit EXR </summary>
<br>

When you finished making your edit, render it in uncompressed 32-bit .exr:  
![image](https://github.com/user-attachments/assets/f5b35a6f-cfd6-4be6-be07-139ec31d6428)  

- DJV (image sequence previewer, that supports exr): https://darbyjohnston.github.io/DJV/  


<details>
<summary> >>> Why render in 32-bit if youtube only supports 8-bit </summary>
<br>

If you render directly in 8-bit, you risk losing your bright colors, because during rendering after effects can sometimes temporarily switch your project from 32-bit to 8-bit, that breaks a lot of effects:  
![8bitbad](https://github.com/user-attachments/assets/0b48e828-f0f3-4db2-a6b9-2e7d2c87a9d3)  

But if you render in 32-bit first and then render the 32-bit result in 8-bit, all your colors visually will remain the same, because those effects no longer exist:  
![32bitgood](https://github.com/user-attachments/assets/558abbd9-405b-4a90-b879-ea8ee9c8d1dd)  

<br>
</details>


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
<summary> Combining upscales </summary>
<br>

For better upscale, switch scale interpolation to bicubic, like this:  
![image](https://github.com/user-attachments/assets/34f8aab8-2303-40fa-baf5-3c3196dcdebd)  

When you done combining upscales, render the edit via `UtVideo RGB VCM` codec  
![image](https://github.com/user-attachments/assets/6c262aeb-4aa5-4329-9ac4-d7cc1232d443)  

<br>
</details>



<details>
<summary> YouTube upload recommendations </summary>
<br>

https://support.google.com/youtube/answer/1722171  

### YouTube codecs
Full HD videos get AVC1 codec (worst quality)  
2K+ videos get VP9 codec (good quality)  
8K videos get AV1 codec (best quality)  
Popular Full HD videos can get VP9/AV1 codec  

<details>
<summary> >>> Force AV1 codec </summary>
<br>

YouTube playback settings: https://www.youtube.com/account_playback  
![image](https://github.com/user-attachments/assets/a32ce426-a219-4234-8bd6-183993a4e295)  

<br>
</details>

### Resolution
8k (best quality)  
4k  
2k  
1k  
...  
144p (worst quality)  

### Colors
For accurate colors on youtube, you must render in YUV instead of RGB  
![image](https://github.com/user-attachments/assets/3adf6f26-a56a-4f7d-80d9-0c485819e3df)  

### FPS
48-60 fps videos get x1.5 more bitrate  
If you fake FPS for low framerate videos you will get better quality  

Original FPS -> Fake FPS  
15 -> 15 * 4 = 60  
16 -> 16 * 3 = 48  
20 -> 20 * 3 = 60  
24 -> 24 * 2 = 48  
30 -> 30 * 2 = 60  

<br>
</details>



<details>
<summary> Final render for YouTube </summary>
<br>

You can choose any format below, on YouTube they all will look almost the same  

MP4: 100k bitrate ~= 1 gigabyte per minute  
for edits you better use 240k bitrate  
for long videos such as tutorials you prolly want to use 50k bitrate  

### After Effects  

<details>
<summary> >>> Ut Video (lossless avi: extreme file size) </summary>
<br>

Ut Video Codec Suite: https://www.videohelp.com/software/Ut-Video-Codec-Suite  

Render settings  
![image](https://github.com/user-attachments/assets/fb011b0d-0921-437f-a8c9-f1c9f5666da1)  
![image](https://github.com/user-attachments/assets/c0a44d68-f339-402f-96c5-244fbbfbbb8f)  

<br>
</details>


<details>
<summary> >>> AfterCodecs (lossy mp4: small file size) </summary>
<br>

AfterCodecs: [Buy](https://www.autokroma.com/AfterCodecs)  

Render settings (the rendered file will be glitchy in after effects, but on youtube it will be fine)  
![image](https://github.com/user-attachments/assets/12bf0816-3ea7-4495-91de-56636fbc0fab)  
![image](https://github.com/user-attachments/assets/c0a44d68-f339-402f-96c5-244fbbfbbb8f)  

<br>
</details>


<details>
<summary> >>> Media Encoder (lossy mp4: small file size) </summary>
<br>

Media Encoder is buggy + it doesn't support a lot of framerates (I recommend you to use AfterCodecs instead)  
![Screenshot_153](https://github.com/user-attachments/assets/16f4303d-b096-44fe-86b6-28e018a7d982)  

Render settings  
![1](https://github.com/user-attachments/assets/0d787e2e-9f57-46aa-b7a7-12fa6378db31)  
![2](https://github.com/user-attachments/assets/4df5f885-65b2-4921-8be2-b3acb38c50c6)  

<br>
</details>

### Vegas Pro

<details>
<summary> >>> Ut Video (lossless avi: extreme file size) </summary>
<br>

Render settings
![image](https://github.com/user-attachments/assets/9af78f67-b545-46c2-916e-b9fbdc6f54a7)  
![image](https://github.com/user-attachments/assets/36b53871-7a26-4277-b72b-80ffd1ea7914)  

<br>
</details>


<details>
<summary> >>> MAGIX AVC/AAC MP4 (lossy mp4: small file size) </summary>
<br>

Render settings  
![image](https://github.com/user-attachments/assets/d68066f7-df7b-4c12-91c8-687bccaea2f7)  
![image](https://github.com/user-attachments/assets/8e574ad7-dd61-4519-b13a-0dc65bb3010a)  

<br>
</details>

<br>
</details>



<details>
<summary> Comparison </summary>
<br>

<details>
<summary> >>> Videos (open them in separate tabs to compare) </summary>
<br>

AVI YUV444 (accurate colors): https://www.youtube.com/watch?v=TXMr1R6Pbo8  
AVI RGB (wrong colors): https://www.youtube.com/watch?v=t0OLbfcgf68  
MP4 YUV444 (accurate colors): https://www.youtube.com/watch?v=0lkKu5ELTqM  

<br>
</details>


<details>
<summary> >>> Images (open them in separate tabs to compare) </summary>
<br>

Original:  
![original](https://github.com/user-attachments/assets/4a4703c3-05ef-4cdc-a0ee-ad175e5e568a)  

YUV444 (screenshot from youtube)  
![yuv](https://github.com/user-attachments/assets/2f3bdb0d-0a1b-46c5-a995-d8d15fed32c2)  

RGB (screenshot from youtube)  
![rgb](https://github.com/user-attachments/assets/2ef6fd6a-45d1-4bec-9fc9-851744026e8e)  

<br>
</details>


<br>
</details>
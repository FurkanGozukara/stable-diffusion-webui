<!-- SECOURSES:START -->
<div align="center">

# Automatic1111 Stable Diffusion Web UI for RTX 5000 and Older GPUs

**The SECourses version of Automatic1111 with Torch 2.8, CUDA 12.9 and xFormers, tested on an RTX 5090 and installed on Windows, RunPod or Massed Compute with one click.**

<a href="https://www.patreon.com/posts/86307255"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers"></a>
<a href="https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=AZg6vzWHOTA"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://www.patreon.com/posts/86307255)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)

Automatic1111 is the classic web interface for Stable Diffusion 1.5 and SDXL. This repository starts from the latest official version of the AUTOMATIC1111 project, and SECourses changed only what was needed to run it on current GPUs and libraries.

The Patreon installer sets up the Web UI together with ADetailer, ControlNet and Deforum. An optional downloader fetches the ControlNet models. If you want an interface that still gets new features, look at Forge NEO in the related posts.

## What you get

- Based on the latest official Automatic1111 with a minimal set of changes
- Runs on RTX 1000 to RTX 5000 series cards and on cloud GPUs such as H100, B200 and RTX PRO 6000
- ADetailer, ControlNet and Deforum are installed for you
- xFormers is on from the first start on Windows and Linux
- The app starts without downloading a model first
- The installer uses uv, so a fresh setup is much faster than before

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=AZg6vzWHOTA"><img src="https://img.youtube.com/vi/AZg6vzWHOTA/maxresdefault.jpg" width="100%" alt="Make AI Images on Your Own GPU: Stable Diffusion Automatic1111 Install to First Image (2022)"></a><br><a href="https://www.youtube.com/watch?v=AZg6vzWHOTA"><b>Make AI Images on Your Own GPU: Stable Diffusion Automatic1111 Install to First Image (2022)</b></a><br><a href="https://furkangozukara.com/videos/easiest-way-to-install-run-stable-diffusion-web-ui-on-pc-by-using/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=kvxX6NrPtEk"><img src="https://img.youtube.com/vi/kvxX6NrPtEk/maxresdefault.jpg" width="100%" alt="Almost Double Your Stable Diffusion Speed With TensorRT: The Full 2023 Automatic1111 Guide"></a><br><a href="https://www.youtube.com/watch?v=kvxX6NrPtEk"><b>Almost Double Your Stable Diffusion Speed With TensorRT: The Full 2023 Automatic1111 Guide</b></a><br><a href="https://furkangozukara.com/videos/almost-double-your-stable-diffusion-speed-with-tensorrt-the-full-2023/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=3E5fhFQUVLo"><img src="https://img.youtube.com/vi/3E5fhFQUVLo/maxresdefault.jpg" width="100%" alt="Scannable QR Code Art, Object Removal and Outpainting: Stable Diffusion ControlNet 1.1 Guide (2023)"></a><br><a href="https://www.youtube.com/watch?v=3E5fhFQUVLo"><b>Scannable QR Code Art, Object Removal and Outpainting: Stable Diffusion ControlNet 1.1 Guide (2023)</b></a><br><a href="https://furkangozukara.com/videos/scannable-qr-code-art-object-removal-and-outpainting-stable-diffusion/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=8Qf4x3-DFf4"><img src="https://img.youtube.com/vi/8Qf4x3-DFf4/maxresdefault.jpg" width="100%" alt="No GPU? Run Automatic1111 and Every ControlNet Model on a Cheap RunPod Cloud GPU (2024)"></a><br><a href="https://www.youtube.com/watch?v=8Qf4x3-DFf4"><b>No GPU? Run Automatic1111 and Every ControlNet Model on a Cheap RunPod Cloud GPU (2024)</b></a><br><a href="https://furkangozukara.com/videos/no-gpu-run-automatic1111-and-every-controlnet-model-on-a-cheap-runpod/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=mDW4zqh8R40"><img src="https://img.youtube.com/vi/mDW4zqh8R40/maxresdefault.jpg" width="100%" alt="Run SDXL Without Your Own GPU: Automatic1111 on a 29-Cent-per-Hour Cloud RTX 3090 (RunPod, 2023)"></a><br><a href="https://www.youtube.com/watch?v=mDW4zqh8R40"><b>Run SDXL Without Your Own GPU: Automatic1111 on a 29-Cent-per-Hour Cloud RTX 3090 (RunPod, 2023)</b></a><br><a href="https://furkangozukara.com/videos/run-sdxl-without-your-own-gpu-automatic1111-on-a-29-cent-per-hour/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=lMQ7DIPmrfI"><img src="https://img.youtube.com/vi/lMQ7DIPmrfI/maxresdefault.jpg" width="100%" alt="Better Hands and Details in Stable Diffusion With 1 Free Extension: PAG in Automatic1111 (2024)"></a><br><a href="https://www.youtube.com/watch?v=lMQ7DIPmrfI"><b>Better Hands and Details in Stable Diffusion With 1 Free Extension: PAG in Automatic1111 (2024)</b></a><br><a href="https://furkangozukara.com/videos/better-hands-and-details-in-stable-diffusion-with-1-free-extension/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/): Automatic1111 SD Web UI 1-click installer V13 for Windows, RunPod and Massed Compute with ADetailer, ControlNet, Deforum and xFormers, tested on an RTX 5090.
- [Stable Diffusion Tutorials, Automatic1111 Web UI & Google Colab Guides, DreamBooth, Textual Inversion / Embedding, LoRA, AI Upscaling, Video to Anime](https://furkangozukara.com/playlists/stable-diffusion-tutorials-automatic1111-web-ui-google-colab-guides/): Stable Diffusion Tutorials - Automatic1111 and Google Colab Guides - DreamBooth Training - Textual Inversion - Text Embedding - LoRA Training - AI Upscaling -.
- [Stable Diffusion XL (SDXL) Tutorials, Guides, Tips, Tricks, News and Information](https://furkangozukara.com/playlists/stable-diffusion-xl-sdxl-tutorials-guides-tips-tricks-news-and/): Stable Diffusion XL (SDXL) tutorials: install and run SDXL locally on Windows, in ComfyUI or Automatic1111, on Google Colab, Kaggle or RunPod.
- [How to Fix CUDA and C++ Build Errors for Python AI Apps on Windows](https://furkangozukara.com/guides/fix-cuda-cpp-build-errors-python-ai-windows/): Fix CUDA and C++ build errors in Python AI apps on Windows: set up Visual Studio, MSVC, CUDA 13.1 and 12.9.1, cuDNN, Python and PATH order the right way.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[Stable Diffusion WebUI Forge NEO: 1-Click Installer for Windows & Cloud](https://www.patreon.com/posts/138694680)**: Forge NEO is the up-to-date, maintained Forge Web UI; the installer sets it up with Torch 2.13.0, CUDA 13 and precompiled xFormers and Flash Attention. ([guide](https://furkangozukara.com/apps/stable-diffusion-webui-forge-neo-1-click-installer-for-windows-cloud/))
- **[Stable Diffusion WebUI Forge Classic: 1-Click Maintained Automatic1111](https://www.patreon.com/posts/138680643)**: Forge Classic is the up-to-date, maintained Automatic1111 Web UI; its smart launcher adds GPU-specific optimization flags automatically. ([guide](https://furkangozukara.com/apps/stable-diffusion-webui-forge-classic-1-click-maintained-automatic1111/))
- **[Automatic1111 SD Web UI Free Kaggle Notebook: SDXL & ControlNet](https://www.patreon.com/posts/88714330)**: Automatic1111 SD Web UI notebook that lets you run it on a free Kaggle account like on your own PC, with SDXL, ControlNet, Reactor and ADetailer support. ([guide](https://furkangozukara.com/apps/automatic1111-sd-web-ui-free-kaggle-notebook-sdxl-controlnet/))
- **[AI Requirements Installers: 1-Click Windows & Ubuntu PC Setup](https://www.patreon.com/posts/172290854)**: AI Requirements Installers make a Windows or Ubuntu PC ready for local AI apps: NVIDIA driver, Python 3.10 to 3.14, CUDA 13.2, cuDNN 9.20 and C++ tools. ([guide](https://furkangozukara.com/apps/ai-requirements-installers-1-click-windows-ubuntu-pc-setup/))

## ❓ Questions and answers

**Where do I download the Automatic1111 installer?**

The zip file is attached to the [Automatic1111 post on Patreon](https://www.patreon.com/posts/86307255). It has scripts for Windows, RunPod and Massed Compute.

**Does Automatic1111 work on RTX 5000 series GPUs?**

Yes, with this version. It runs on Torch 2.8 with CUDA 12.9 and xFormers, supports GPUs from the RTX 1000 to the RTX 5000 series, and was tested on an RTX 5090.

**Where do I put the models?**

Stable Diffusion models go into models/Stable-diffusion. ControlNet models go into extensions/sd-webui-controlnet/models.

**Is Automatic1111 still developed?**

SECourses calls it very old and keeps it for people who still use it. The recommended interface with ongoing updates is [Forge NEO](https://www.patreon.com/posts/138694680).

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

<!-- SECOURSES:END -->

# 1 Click Installer for Automatic1111 SD Web UI, SDXL, ControlNet, All ControlNet Models, Full xFormers and Latest Libraries Support for RTX 5000 Series GPUs and All Other GPUs With Torch 2.8 and CUDA 12.9

## https://www.patreon.com/posts/86307255

## This repo is only made for SECourses Patreon Members use Above Link to Install

[Patreon exclusive posts index](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/Patreon-Posts-Index.md) *to find our scripts easily,* [Patreon scripts updates history](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/Generative-AI-Updates-And-News.md) *to see which updates arrived to which scripts and amazing* [Patreon special generative scripts list](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/Amazing-Generative-AI-Scripts.md) *that you can use in any of your task.*

*Join discord to get help, chat, discuss and also tell me your discord username to get your special rank :* [SECourses Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388)

*Please also Star, Watch and Fork our* [Stable Diffusion & Generative AI](https://github.com/FurkanGozukara/Stable-Diffusion) *GitHub repository and join our* [Reddit subreddit](https://www.reddit.com/r/SECourses/) *and follow me on* [LinkedIn](https://www.linkedin.com/in/furkangozukara/) *(my real profile)*

**=======**

Latest installer zip file : https://www.patreon.com/posts/86307255

*   I have forked the official and latest version of Automatic1111 : [https://github.com/AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)
    *   ADetailer : [https://github.com/Bing-su/adetailer](https://github.com/Bing-su/adetailer)
    *   ControlNet : [https://github.com/lllyasviel/ControlNet](https://github.com/lllyasviel/ControlNet)
    *   Installation process is now way faster than before
*   Automatic1111 is very old but there is still people demanding and using it so here it is
    *   But I would recommend still up-to-date developed NEO
        *   Classic : [https://www.patreon.com/posts/138680643](https://www.patreon.com/posts/138680643)
        *   Forge Web UI NEO : [https://www.patreon.com/posts/138694680](https://www.patreon.com/posts/138694680)
*   Then modified all of them with minimal amount to make them work with latest GPUs and xFormers
    *   Now our installer and apps supports starting from RTX 1000 series to RTX 5000 series including cloud GPUs like H100, B200, RTX PRO 6000 etc
    *   Making them work with newest libraries were so hard but now we are using Torch 2.8, CUDA 12.9, xFormers 0.33
*   The installer will install ADetailer and ControlNet by default but you have to download ControlNet models manually or run Windows_Optional_Download_ControlNet_Models.bat file after install
*   Default Sampler set to UniPc and default steps count set to 40
*   Tested on RTX 5090 and works perfect and amazingly fast with xFormers
*   The app will start with xFormers by default both on Linux (MassedCompute and RunPod) and Windows
    *   On MassedCompute and RunPod it will also auto start with Gradio live share to access from your computer
*   Put Stable Diffusion models into stable-diffusion-webui\models\Stable-diffusion
*   ControlNet models into stable-diffusion-webui\extensions\sd-webui-controlnet\models
*   The app won't download any model like before when you first time start and you can start the app without loading any model - this was not possible before i fixed both

### **Windows Requirements**

*   Python 3.10, FFmpeg, CUDA 12.9, cuDNN 9.12 , C++ tools and Git
*   If it doesn't work make sure to below tutorial and install everything exactly as shown in this below tutorial
*   [https://youtu.be/DrhUHnYfwC0](https://youtu.be/DrhUHnYfwC0)

### 27 April 2026 V13

*   Since it has been requested I have added Deforum to be automatically installed with the installers
*   Both Windows and RunPod and Massed Compute (Linux users can use this) installers now auto install Deforum
*   --no-half-vae default added for both Windows and RunPod and Massed Compute
*   For Linux users --enable-insecure-extension-access auto activated (to install extensions from Gradio Live share)
*   Please use latest zip file and make a fresh install and move your older models since I regenerated GitHub repos for faster installation

### 28 March 2026 V12

*   Installers completey modernized
*   Now entire installation is made with uv installer on Windows, RunPod and Massed Compute (Linux users)
*   Thus it is like 100x faster now
*   Everything upgraded to Torch 2.8 and CUDA 12.9 with pre-compiled wheels
*   ControlNet model downloader issues fixed
*   Installation, ControlNet and Adetailer tested on Windows and RunPod and Massed Compute (Linux) and all working perfect
*   This is the original official latest version Automatic1111 without new features or changes
*   Make a fresh install
*   ControlNet downloader is downloading 53 different SD 1.5 and SDXL ControlNet models automatically for you
*   Installer automatically installs working ControlNet latest and Adetailer


### **How To Install and Use:**

### **Windows:**

*   Just run Windows_Install_or_Update.bat
*   Then run Windows_Start_Automatic1111_Web_UI.bat

### **Massed Compute (Recommend Cloud) :**

*   Please register via this link : [https://vm.massedcompute.com/signup?linkId=lp_034338&sourceId=secourses&tenantId=massed-compute](https://vm.massedcompute.com/signup?linkId=lp_034338&sourceId=secourses&tenantId=massed-compute)
    *   Use our coupon SECourses
    *   Our coupon works on all GPUs now
        *   RTX 6000 PRO has amazing price and speed but you can use like RTX A6000 ADA or L40S as well
        *   Full details here : [https://www.patreon.com/posts/26671823](https://www.patreon.com/posts/26671823)
    *   Then select our image SECourses from Creator dropdown
    *   Then follow Massed_Compute_Instructions_READ.txt
    *   Same as my any other Massed Compute installer script
    *   Example tutorial for learn how to install and use Massed Compute
        *   (Starts at 12:58) : [https://youtu.be/KW-MHmoNcqo?si=G1WbG-Qw4ujWvOtG&t=778](https://youtu.be/KW-MHmoNcqo?si=G1WbG-Qw4ujWvOtG&t=778)

### **RunPod (Cloud):**

*   Please register via this link : [https://get.runpod.io/955rkuppqv4h](https://get.runpod.io/955rkuppqv4h)
    *   Then follow Runpod_Instructions_READ.txt
    *   Same as my any other RunPod installer script
    *   Use the template written in Runpod_Instructions_READ.txt file
    *   Example tutorial for learn how to install and use RunPod
        *   (starts at 22:03) : [https://youtu.be/KW-MHmoNcqo?si=QN8X8Sjn13ZYu-EU&t=1323](https://youtu.be/KW-MHmoNcqo?si=QN8X8Sjn13ZYu-EU&t=1323)


<img width="3840" height="5043" alt="1" src="https://github.com/user-attachments/assets/f7af28af-fe2d-4c77-a7e9-3a08ff99a0f2" />
<img width="3842" height="4524" alt="2" src="https://github.com/user-attachments/assets/45b7f70f-005c-4e39-bced-3e79af25ba4d" />
<img width="1776" height="1048" alt="3" src="https://github.com/user-attachments/assets/287d6171-433c-4907-90b2-625b09cb4acf" />
<img width="2000" height="2064" alt="4" src="https://github.com/user-attachments/assets/f6e3fb32-99c4-4697-9cca-8a4b65fc6016" />
<img width="3842" height="2623" alt="5" src="https://github.com/user-attachments/assets/dd438534-e6fd-4c39-bc7b-172b02b05c41" />
<img width="3842" height="3961" alt="6" src="https://github.com/user-attachments/assets/35e8f728-31cc-49d6-8696-4d92516c6d4c" />
<img width="3842" height="2683" alt="7" src="https://github.com/user-attachments/assets/26a521ef-aa90-4f40-98f1-518cdfae5f9a" />
<img width="3842" height="1741" alt="8" src="https://github.com/user-attachments/assets/f5fa2bf0-1f91-44d7-b085-7003f5687730" />
<img width="3842" height="2506" alt="9" src="https://github.com/user-attachments/assets/efc16213-b312-4faf-aabd-15c74e2011d4" />
<img width="3842" height="3382" alt="10" src="https://github.com/user-attachments/assets/59ed0882-4f2c-4e9f-a88d-f1121efa1650" />



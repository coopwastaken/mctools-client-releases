# MCTools Client

A client for **Minecraft: Bedrock Edition on Windows**. It adds Java shader packs, zoom, waypoints, a Java-style F3 screen, better chat, hitboxes, a HUD editor and a set of mods inspired by Java favourites, all switched from one launcher.

This repository only hosts the downloads. The client is closed source.

## Download

**[Download MCTools Client (Windows installer)](https://github.com/coopwastaken/mctools-client-releases/releases/latest/download/MCTools-Client-Setup.exe)**

All versions and what changed: [Releases](https://github.com/coopwastaken/mctools-client-releases/releases)

- Website: https://client.mc-tools.net
- Discord (help, bug reports, news): https://discord.gg/YE8GB2KNc9

## What you need

- Windows 10 or Windows 11 (64-bit)
- Minecraft: Bedrock Edition for Windows, installed from the Microsoft Store or the Xbox app, and signed in
- Microsoft's Visual C++ runtime. Most PCs have it already; if yours doesn't, the launcher says so when you press Play, or get it from Microsoft: https://aka.ms/vs/17/release/vc_redist.x64.exe
- For shader packs: **Fancy** graphics in Minecraft's video settings. They don't run with Vibrant Visuals

MCTools Client does not include Minecraft and never downloads it. It runs **your own** installed copy of the game. It does not work on Xbox, PlayStation, Switch, phones or Java Edition.

## Install

1. Download `MCTools-Client-Setup.exe` with the link above.
2. Open it. Windows will probably show a blue **"Windows protected your PC"** box, because the installer isn't code-signed yet. Click **More info**, then **Run anyway**. If there is no **Run anyway** and Windows says **Smart App Control** blocked it, MCTools Client can't run on that PC yet: Smart App Control only lets signed programs through. Please don't switch it off just for us.
3. Follow the installer. It installs for your Windows user only, needs no admin rights, and adds a desktop and Start menu shortcut.
4. Open **MCTools Client**. The first time, the big button on Home says **Prepare**: it makes the client's own copy of your installed Minecraft, which takes a minute or two. Your normal game isn't changed. Then press **Play**.

To uninstall, use **Settings > Apps > Installed apps > MCTools Client > Uninstall**. It asks before deleting your settings. Your worlds, the game itself and your clips are never touched.

## Access

Open the launcher and sign in with the Microsoft account you play Minecraft with. You can look around the whole launcher right away. Playing and changing settings need **MCTools Plus** on that Xbox account.

MCTools Plus is early access: **$7.99 once**, plus tax where it applies, not a subscription. You buy it in the launcher and it unlocks by itself. Refund within 14 days if it doesn't work on your PC and we can't fix it: client@mc-tools.net. The client will be **free for everybody when it's released**, so you can also just wait. [Terms](https://client.mc-tools.net/terms.html), [Refunds](https://client.mc-tools.net/refund.html), [Privacy](https://client.mc-tools.net/privacy.html).

## Updates

The launcher updates itself. It checks when it opens and every few hours, and installs a new version while the game is closed. Every update is signed, and the launcher refuses anything that isn't. You can switch automatic installs off in **Settings > General**, or go back to the version before (same page, under **More**).

## If something goes wrong

Open the launcher and go to **Settings > Help and crashes**, then click **Copy report**. It puts a zip on your clipboard that you can paste straight into [Discord](https://discord.gg/YE8GB2KNc9). It holds the client's logs and crash info. Your Windows user name and PC name are blanked out, and your gamertag is the only personal detail in it.

## Fair play

The client changes what you see on your own screen. It doesn't fight or aim for you and gives no extra reach. Schematics (beta) can place blocks for you, but only in your own worlds. Some servers don't allow things like the map's radar or seeing caves you haven't been in. Those are off on servers until you switch them on. Servers and Realms have their own rules about clients, so check them before you play there.

## Credits

MCTools Client stands on a lot of other people's work. Thank you to everyone here. None of them made or endorsed this client.

- **Ideas and inspiration:** [Iris Shaders](https://irisshaders.dev), [OptiFine](https://optifine.net) by sp614x, [BetterF3](https://modrinth.com/mod/betterf3) by TreyRuffy, [Shulker Box Tooltip](https://modrinth.com/mod/shulkerboxtooltip) by MisterPeModder, MarkClient.
- **Java mods behind our mods:** [3D Skin Layers](https://modrinth.com/mod/3dskinlayers), [First-person Model](https://modrinth.com/mod/first-person-model), [Not Enough Animations](https://modrinth.com/mod/not-enough-animations) and [Wavey Capes](https://modrinth.com/mod/wavey-capes) by tr7zw; [Better Clouds](https://modrinth.com/mod/better-clouds) by Qendolin; [Sounds](https://modrinth.com/mod/sound) by IMB11; [Explosive Enhancement](https://modrinth.com/mod/explosive-enhancement) by Superkat32; [Jade](https://modrinth.com/mod/jade) by Snownee; [Camera Overhaul](https://modrinth.com/mod/cameraoverhaul) by Mirsario; [Chat Heads](https://modrinth.com/mod/chat-heads) by dzwdz; [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) by LambdAurora; [Eating Animation](https://modrinth.com/mod/eating-animation) by theoness1; [FastQuit](https://modrinth.com/mod/fastquit) by contaria; [AppleSkin](https://modrinth.com/mod/appleskin) by squeek502; [Show Me Your Skin!](https://modrinth.com/mod/show-me-your-skin) by enjarai; [ItemPhysic Lite](https://modrinth.com/mod/itemphysic-lite) by CreativeMD; [Mouse Tweaks](https://modrinth.com/mod/mouse-tweaks) by YaLTeR; [Music Notification](https://modrinth.com/mod/music-notification) by KosmoMoustache; [Particle Rain](https://modrinth.com/mod/particle-rain) by PigCart; [Shoulder Surfing Reloaded](https://modrinth.com/mod/shoulder-surfing-reloaded) by Exopandora; [Subtle Effects](https://modrinth.com/mod/subtle-effects) by MincraftEinstein; [Sound Controller](https://modrinth.com/mod/sound-controller) by BVengo; [Wakes](https://modrinth.com/mod/wakes) by Goby56; [Effective](https://modrinth.com/mod/effective) by Ladysnake.
- **Shader packs** are made by their authors and are never included. The launcher's Shaders page lists the packs that run and opens each pack's official page; drop the downloaded .zip on the launcher or click Install. Thank you to [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined) by EminGT, [Complementary Unbound](https://modrinth.com/shader/complementary-unbound) by EminGT, [BSL Shaders](https://modrinth.com/shader/bsl-shaders) by CaptTatsu, [MakeUp Ultra Fast](https://modrinth.com/shader/makeup-ultra-fast-shaders) by KDXavier, [Sildur's Vibrant](https://modrinth.com/shader/sildurs-vibrant-shaders) by Sildur, [Bliss](https://modrinth.com/shader/bliss-shader) by Xonk, [Photon](https://modrinth.com/shader/photon-shader) by SixthSurge, [Solas](https://modrinth.com/shader/solas-shader) by Septonious, [Nostalgia](https://modrinth.com/shader/nostalgia-shader) by RRe36, [Kappa](https://modrinth.com/shader/kappa-shader) by RRe36, [Mellow](https://modrinth.com/shader/mellow) by TheCMK, [Rethinking Voxels](https://modrinth.com/shader/rethinking-voxels) by gri573, [SEUS PTGI HRR 3](https://www.sonicether.com/seus/) by Sonic Ether, [Miniature](https://modrinth.com/shader/miniature-shader) by ukrech, [Pastel](https://modrinth.com/shader/pastel-shaders) by ElocinDev.
- **Open-source code, fonts and icons:** [Dear ImGui](https://github.com/ocornut/imgui), [MinHook](https://github.com/TsudaKageyu/minhook), [JSON for Modern C++](https://github.com/nlohmann/json), [Monocypher](https://monocypher.org), [glslang](https://github.com/KhronosGroup/glslang), [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross), [DirectX Shader Compiler](https://github.com/microsoft/DirectXShaderCompiler), [miniz](https://github.com/richgel999/miniz), [stb](https://github.com/nothings/stb), [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/), [Lucide icons](https://lucide.dev), [Instrument Sans](https://github.com/Instrument/instrument-sans), [Montserrat](https://github.com/JulietaUla/Montserrat), Mojangles pixel font by Pwnage_Block (CC BY-SA 3.0). The full license texts are in the launcher (**Settings > About > Licenses**) and in `THIRD-PARTY-NOTICES.txt` in the install folder.

---

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

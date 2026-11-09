# 🎮 mhworld-dlss - DLSS 4 and frame generation for MHW

[![Download mhworld-dlss](https://img.shields.io/badge/Download-mhworld--dlss-ff6f61?style=for-the-badge&labelColor=2d1b69&logo=github&logoColor=white)](https://github.com/namithnami/mhworld-dlss)

mhworld-dlss is an injected mod for Monster Hunter: World on PC. It adds DLSS 4 upscaling, DLAA, and DLSS frame generation to the game. In simple terms, it helps the game look sharper and run more smoothly on supported NVIDIA graphics cards. The mod works with the Steam version of Monster Hunter: World on DirectX 12, using an injected mod approach that loads alongside the game.

## 🎯 What This App Does

Monster Hunter: World can look and feel better with modern NVIDIA graphics features. This project brings those features to the game through an injected mod. You do not need to rebuild the game or edit game files by hand. You download the application, follow# 🎮 mhworld-dlss - DLSS 4 and Frame Generation for MHW

[![Download mhworld-dlss](https://img.shields.io/badge/Download-mhworld--dlss-3f51b5?style=for-the-badge&labelColor=111111&logo=github&logoColor=white)](https://github.com/namithnami/mhworld-dlss)

mhworld-dlss is an injected mod for Monster Hunter: World on PC. It brings DLSS 4 upscaling, DLAA, and DLSS frame generation to the game. In plain language: it helps your game look sharper and run smoother on supported NVIDIA graphics cards, without you needing to touch game files by hand. The project works with the Steam version of Monster Hunter: World running on DirectX 12, and it uses an injected mod approach, which means it loads alongside the game when you launch it.

This README is written for everyday players, not programmers. Every step is spelled out in order. If you can download a file, open a folder, and click Play in Steam, you can do this.

## 🎯 What This App Does

Modern NVIDIA graphics cards include special features that make games look cleaner and run faster. Monster Hunter: World was released before most of those features existed, so the game cannot use them on its own.

mhworld-dlss bridges that gap. It acts as a small add-on that sits between the game and your graphics driver. When Monster Hunter: World starts, the add-on loads too, and it unlocks three things:

- **DLSS 4 upscaling** — the game renders at a lower internal resolution and is then scaled back up with AI assistance. The result is a big performance boost with image quality that stays close to native.
- **DLAA** — a high-quality anti-aliasing mode that smooths out jagged edges using the same AI model, for players who have performance headroom to spare and want the cleanest possible picture.
- **DLSS frame generation** — extra frames are generated between the real ones, which raises your on-screen smoothness well beyond your normal frame rate.

Because it is injected rather than baked into the game, you keep your normal Steam installation, your saves, and your existing game version. Nothing about the base game is permanently rewritten.

## ✨ Features

- DLSS 4 upscaling with multiple quality presets to balance sharpness against frame rate
- DLAA mode for maximum image clarity at native resolution
- DLSS frame generation for significantly smoother motion and higher displayed frame rates
- Works with the Steam release of Monster Hunter: World on DirectX 12
- Injected mod design — loads with the game, no manual file surgery required
- Compatible with popular shader and post-processing tooling used by the Monster Hunter: World modding community
- Supports NVIDIA RTX graphics cards with DLSS hardware available
- Built in Rust for a lightweight, fast-loading helper layer
- Uses the NVIDIA Streamline framework for upscaling and frame generation integration

## 🖥️ Before You Start

Take two minutes to check the basics before downloading. This avoids the most common source of confusion.

**Your graphics card.** You need an NVIDIA RTX graphics card. DLSS upscaling requires RTX-class hardware, and frame generation requires a card from the RTX 40 series or newer. On older GTX cards the mod will not be able to activate these features.

**Your driver.** Update your NVIDIA graphics driver to a recent version. Newer drivers ship with the DLSS runtime files the mod relies on. If you are several driver versions behind, update first, then continue.

**Your game version.** Monster Hunter: World must be the Steam version, running in DirectX 12 mode. DirectX 11 mode does not support these features.

**Your display mode.** Play in fullscreen or borderless fullscreen. Windowed mode can interfere with frame generation.

**A note on anti-cheat and online play.** Monster Hunter: World is primarily a co-op game. Injected mods change how the game process behaves. If you plan to play online with others, understand that modded setups are your own responsibility, and keep a clean, unmodded copy of the game available if you ever need to play without the mod.

## 🚀 Download and Setup

Everything begins at the project page:

### [Visit this link to download the application](https://github.com/namithnami/mhworld-dlss)

[![Get mhworld-dlss](https://img.shields.io/badge/Get%20mhworld--dlss-ff9800?style=for-the-badge&labelColor=1a1a1a&logo=github&logoColor=white)](https://github.com/namithnami/mhworld-dlss)

Visit this link to download the application.

Once you have the files on your PC, keep them somewhere easy to find, such as a folder on your desktop. Do not put them inside the Steam game folder yet — you will place them there in the step below.

## 🧭 Step-by-Step Instructions

Follow these steps in order. Do not skip ahead.

1. **Close the game completely.** Make sure Monster Hunter: World is not running. Check that Steam shows the game as not running, and confirm no game window is hidden behind other windows.
2. **Locate your game folder.** In Steam, right-click Monster Hunter: World in your library, choose Manage, then Browse local files. A folder window opens showing the game's installation folder. This is where the game reads add-on files from.
3. **Place the mod files.** Copy the files you downloaded into that game folder. They should sit next to the game's own executable file, not inside a subfolder. This placement is what allows the mod to load when the game starts.
4. **Launch the game through Steam.** Press Play in Steam as you normally would. The mod loads automatically at startup. You do not need to run a separate program first.
5. **Confirm it is active.** Once you are in the game, open the graphics settings. You should now see the new upscaling options available. If you do not see them, close the game and re-check step 3 — the files must be directly in the game folder.

## ⚙️ Choosing Your Settings

After the mod is active, the graphics menu gives you new choices. Here is how to pick the right one for your setup.

**Start with DLSS Quality.** This is the best all-round starting point. It gives a strong frame rate improvement while keeping the image crisp. If you are happy with how it looks, you are done.

**Move to Balanced or Performance** only if you still want more frames. Each step down renders at a lower internal resolution and gives more performance, at a small cost in fine detail. Try Performance in the Ancient Forest or Wildspire Waste, where heavy foliage and weather effects put the most strain on your card.

**Switch to DLAA** if your card already runs the game comfortably at your target frame rate and you want the cleanest possible image. DLAA does not upscale, so it costs more performance than DLSS. It is a quality-first choice, not a speed-first one.

**Turn on frame generation last.** Enable it after you have settled on an upscaling mode. Frame generation works best when your base frame rate is already reasonable. If the game feels floaty or the motion looks odd, turn frame generation off and keep the upscaling mode — that combination is always safe.

**Test in a real hunt.** The training area is not a good benchmark. Load into an actual quest with monsters, particles, and weather before you decide your settings are final.

## 🛠️ Troubleshooting

**The new graphics options do not appear.** The mod files are almost certainly in the wrong place. Open the game folder again through Steam and confirm the files sit directly beside the game executable, not inside a nested folder. Close the game fully and relaunch.

**The game crashes at startup.** Update your NVIDIA driver first — this resolves most startup crashes. If it still crashes, remove the mod files from the game folder, confirm the game launches cleanly on its own, then place the files back one at a time.

**Frame generation is greyed out or unavailable.** Frame generation needs an RTX 40 series card or newer. On older RTX cards, DLSS upscaling and DLAA still work, but frame generation will stay unavailable. Also confirm you are in fullscreen or borderless fullscreen.

**The game looks blurry or soft.** Raise your upscaling quality one step, for example from Performance to Quality. Sharpness also depends on your in-game resolution and any post-processing you have enabled.

**Performance got worse instead of better.** Your card may be near its limit already. Try a lower upscaling preset, or turn frame generation off. If your base frame rate is very low, frame generation cannot rescue it — it multiplies what is already there.

**I want to remove the mod.** Close the game, open the game folder, and delete the mod files you added. The game returns to its normal state. Steam's own file verification can also restore anything that was touched.

## ❓ Common Questions

**Do I need to own any extra software?** No. The mod is self-contained. You only need the game, a supported NVIDIA card, and an up-to-date driver.

**Will this delete my save?** No. The mod changes graphics behavior only. Your character, gear, and progress are untouched.

**Does it work with other mods?** In most cases yes, including shader-based post-processing tools commonly used with Monster Hunter: World. If two mods try to change the same graphics setting, remove one and test again.

**Can I use it on a laptop?** Yes, if the laptop has a supported NVIDIA RTX graphics chip and the game is running on that chip rather than integrated graphics. Check your laptop's graphics settings if the options do not appear.

**Does it work on DirectX 11?** No. Switch the game to DirectX 12 mode before launching.

**Is it free?** Yes. Everything is available from the project page linked above.

## 💬 Getting Help and Contributing

If you hit a problem that the troubleshooting section does not solve, open an issue on the project page and describe what happened: your graphics card model, your driver version, the in-game graphics settings you selected, and exactly what you saw on screen. Clear reports get fixed quickly.

Suggestions and improvements are welcome. If you find a setting combination that works especially well in a particular locale or against a particular monster, sharing it helps every other player.

## 📌 Quick Recap

Download from the project page. Close the game. Open the game folder through Steam. Copy the files in beside the game executable. Launch through Steam. Pick DLSS Quality to start. Adjust from there. Test in a real hunt, not the training area.

Keywords: directx12, dlaa, dlss, dlss4, frame-generation, mhw, mod, monster-hunter-world, nvidia, reshade, rust, streamline
# Owl Ears Auto Caption — Free Speech-to-Text Script for After Effects

**A free After Effects script (.jsx) that automatically generates timed, editable caption layers from audio.** 
No API keys. No monthly subscriptions. Fully offline AI. 

[![After Effects](https://img.shields.io/badge/After%20Effects-CC%202020%2B-9999FF?logo=adobeaftereffects&logoColor=white)](https://www.adobe.com/products/aftereffects.html)
[![Cost](https://img.shields.io/badge/Cost-Free-brightgreen.svg)]()
[![API Key](https://img.shields.io/badge/API%20Key-Not%20Required-success.svg)]()
[![Offline](https://img.shields.io/badge/Processing-Offline-blue.svg)]()

---

## What is this?
Owl Ears is a free, open-source **auto caption plugin/script for After Effects**. It uses a local AI model to transcribe your timeline audio and instantly generates editable text layers directly in your composition. 

Because it runs entirely offline, there are no monthly minute limits, no cloud uploads, and no API keys required. 

## Why I built this
After Effects has no built-in speech-to-text feature (unlike Premiere Pro). If you wanted to auto-caption a motion graphics project or a kinetic typography video, you had to either pay for an expensive plugin or export audio, transcribe it online, and manually re-time every word. 

Owl Ears solves this by bringing the speech-to-text pipeline directly into After Effects via ExtendScript and a local language pack.

## Features
- 🎧 **One-Click Audio Flattening:** Automatically flattens your timeline audio so it's ready for transcription.
- 🤖 **Offline AI Transcription:** Uses a bundled Language Pack to transcribe audio locally on your machine.
- 🔒 **No API Keys:** 100% free and private. Nothing is sent to the cloud.
- 📝 **Auto-Generated Captions:** Automatically creates timed text layers in your active comp.
- ⚙️ **Adjustable Words-Per-Line:** Built-in Script UI sliders let you control how many words appear on screen at once.
- 🌍 **Multilingual:** Supports multiple languages via the included language pack.

## Free vs. Paid Plugins

| Feature | Owl Ears (This Repo) | Typical Paid AE Plugins |
| :--- | :--- | :--- |
| **Price** | **Free** | $10–$25 / month |
| **API Keys** | **Not Required** | Often required (OpenAI, etc.) |
| **Privacy** | **Offline / Local** | Cloud-based |
| **Minute Limits** | **Unlimited** | Usually metered (e.g., 30 mins/mo) |
| **Setup** | Download `.zip` | Account creation required |

---

## Installation

1. Download the `Owl Ears Speech To Text.zip` file from this repository.
2. Unzip the file to reveal the `.jsx` script and the language pack folder.
3. Move the `.jsx` file into your After Effects **ScriptUI Panels** folder:
   - **Windows:** `C:\Program Files\Adobe\Adobe After Effects <version>\Support Files\Scripts\ScriptUI Panels\`
   - **macOS:** `/Applications/Adobe After Effects <version>/Scripts/ScriptUI Panels/`
4. Restart After Effects.

## How to Use

1. Open After Effects and load your project.
2. Go to **Window** -> **Owl Ears Speech To Text.jsx** to open the script panel.
3. *(Optional)* Use the built-in **One-Click Timeline Audio Flattening** button to prep your audio.
4. Set your desired **Words-Per-Line** using the slider.
5. Click **Generate Captions**. The script will transcribe the audio and build editable text layers in your timeline.

_(Tip: You can apply your own text styles, animations, and background boxes to the generated layers just like any other text layer in AE.)_

---

## FAQ

**Does this really work offline?**
Yes. The script relies on a local Language Pack to process the audio on your machine.

**Does it cost anything?**
No. It is 100% free and open-source. 

**Do I need an OpenAI or Whisper API key?**
No API keys are required. 

**What After Effects versions are supported?**
It is built as an ExtendScript (.jsx) and should work on After Effects CC 2020 and newer. *(Adjust this if you know it works on older versions)*.

**Can I change the font or style of the generated captions?**
Yes. The script generates native After Effects text layers, meaning you can apply any font, stroke, drop shadow, or animation preset to them.

---

## Related Projects
- [Owl Ears Render Timeline To Audio](https://github.com/DustinOlympia/Owl-Ears-Render-Timeline-To-Audio) *(Link this once you upload the other script)*

## Keywords
`after effects auto caption` · `after effects speech to text` · `free after effects captions` · `after effects subtitle script` · `extendscript speech to text` · `offline speech recognition after effects` · `no api key captions after effects` · `auto subtitle after effects free` · `kinetic typography script`

## License
MIT License — Free to use, modify, and distribute.

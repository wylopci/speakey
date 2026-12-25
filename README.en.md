<div align="center">

[繁體中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# 🎙️ Speakey

**Hold, speak, release — your words are already typed.**

AI voice input for Mac — use your voice instead of a keyboard in any text field, in any app.
Automatically strips filler words ("um", "uh"), adds punctuation, and can even translate on the fly.

[![Download Latest](https://img.shields.io/badge/Download-Latest%20Release-16818F?style=for-the-badge)](https://github.com/wylopci/speakey/releases/latest)
![macOS](https://img.shields.io/badge/macOS-12%2B-black?style=for-the-badge&logo=apple)
![Notarized](https://img.shields.io/badge/Apple-Notarized-success?style=for-the-badge)

</div>

---

## ✨ Features

- **🎙 Hold to talk**: Hold Right Option and speak. 1–2 seconds after you release it, the text appears right at your cursor — LINE, Email, browser, Notes, anywhere. The trigger key can be changed to Left Option or Right Command in Settings
- **🇹🇼 Taiwanese Hokkien isn't an afterthought**: Almost no other voice input tool supports Taiwanese Hokkien. Speakey uses MediaTek's Breeze-ASR-26 model specifically to boost Taiwanese recognition accuracy — and can even translate your spoken Chinese into authentic Taiwanese Hokkien Han characters in real time
- **🧹 AI polish**: Not a raw transcript — it's what you *meant* to say. Filler words, stutters, and repetition are cleaned up automatically, with punctuation added, and the tone adapts automatically to whichever app you paste into
- **🌏 Auto-detects Chinese, English, Japanese, Korean**: Speak any of them and it types in that language — no manual switching
- **🔁 Live translation**: Speak Chinese, get English out — great for writing English emails or replying to overseas clients
- **🔒 Fully offline mode**: Speech recognition and AI polishing can both run on local models instead — from recording to typed text, nothing touches the network, for anyone who wants that extra peace of mind
- **🧠 Gets better with use**: Learns your vocabulary locally on your Mac and suggests frequent terms; a "misheard → correct" rule set permanently fixes stubborn mis-transcriptions
- **🕶 Privacy by design**: No account, no tracking, no company server — usage history lives only on your Mac, and you can turn it off or delete it anytime

## 📥 Download & Install

1. Go to **[Releases](https://github.com/wylopci/speakey/releases/latest)** and download the right build:

   | Your Mac (→ About This Mac) | Download |
   |---|---|
   | Chip: Apple M1 / M2 / M3 / M4 | `Speakey-AppleSilicon.dmg` |
   | Processor: Intel Core i5 / i7 / i9 | `Speakey-Intel.dmg` |

2. **Double-click the `.dmg`**, then drag the Speakey icon into "Applications"
3. Open "Applications" and **double-click to launch** (fully notarized by Apple — no warnings)
4. Follow the on-screen steps: paste in your free Groq API key (the app walks you through getting one) → grant permissions → start talking

Full step-by-step instructions are in the interactive *Install Guide* inside the DMG (available in Traditional Chinese/English/日本語/한국어, auto-switches to your system language).

## 🔑 Cost

**Speakey is completely free.** Speech recognition runs on your own free [Groq](https://console.groq.com) quota, which is more than enough for everyday use — your key, your data, your call.

## 🛡 Privacy & Security

**What goes through the cloud (required for the feature to work)**
- What you say and the recognized text are sent, encrypted, to Groq for speech recognition and AI polishing/translation
- The default models are OpenAI's openly released `whisper-large-v3` (speech recognition) and `gpt-oss-120b`
  (text polishing), both running on Groq's (a US company) servers — **by default, no AI model from any Chinese vendor is used**
- You can switch to other models from the menu (every option is labeled with its developer and country of origin, including selectable models from Chinese vendors); once you switch, your chosen model applies
- Groq's official policy states it does not retain this data or use it for training

**What stays 100% on your Mac and is never uploaded**
- Your Groq API key (stored in your own user directory)
- Usage history, learned frequent terms, custom glossary, correction rules
- Runtime logs

**On the developer's side**
- Speakey has no server of its own — there is no upload logic anywhere in the code
- Data only ever flows between "your Mac" and "the Groq account tied to your own API key" — the developer cannot see or collect any usage content
- The keyboard listener only checks "was the hotkey pressed" — it never records keystroke content; password fields are protected by macOS Secure Input, so voice input inherently cannot enter one by mistake

## 💻 Requirements

- macOS 12 (Monterey) or later; "Launch at login" requires macOS 13+
- Apple Silicon or Intel chip (download the matching build)
- Internet connection required (speech recognition runs in the cloud)

## 🧰 Also by the same developer

**🔋 [ClamCharge](https://github.com/wylopci/clamcharge/blob/main/README.en.md)**: Use your MacBook with the lid closed and an external display? ClamCharge automatically stops charging at 80% to reduce battery wear, then goes back to 100% when you unplug the display. Free. Requires Apple silicon and macOS 13 or later.

## 🗒 Changelog

### 3.6.9 (2026-12-25)
- **Fixed stray "惜惜" at the start of sentences, or whole sentences disappearing, when the recognition language is set to Chinese with on-device recognition**: The on-device Chinese/Taiwanese model (Breeze-ASR-26) is prone to errors when it receives your custom terms as a prompt, so Chinese mode no longer sends them to this model. Custom terms still apply during polishing. Taiwanese mode is unchanged.
- **Fixed the previous language's prompt being reused after switching recognition language**: For example, after switching from Taiwanese back to Auto, the old prompt could stay in use until the idle model was unloaded.
- **Fixed less consistent results after a short-phrase retry**: When a result is unusually short, Speakey retries once with a more random setting. That setting used to carry over to every later sentence; it is now reset for each recognition.

### 3.6.8 (2026-08-20)
- **Fixed paste silently doing nothing while the log reports success — most common with third-party Zhuyin/Bopomofo input methods like vChewing**: The paste flow used to send `keystroke "v" using command down` via AppleScript (System Events) as the primary method. That command sends a *character*, not a key — the system looks up, in real time, which key combination produces the character "v" under the currently active keyboard layout. Under a Zhuyin layout, pressing V alone doesn't produce "v" — Option+V does — so the actual keys sent ended up being ⌥⌘V instead of ⌘V. Most apps (including Electron-based ones) simply ignore ⌥⌘V, yet osascript reports no error at all, so the log showed "sent" while nothing actually happened, and restarting the app didn't help. Paste now goes through CGEvent first — sending a fixed physical key code for Cmd+V that bypasses this character lookup entirely and is unaffected by keyboard layout or input method — with the AppleScript method kept only as a fallback

### 3.6.7 (2026-08-14)
- **Fixed paste occasionally doing nothing at all, with restarting the app not helping.** macOS has a "secure keyboard input" mode that, whenever it's engaged — by Terminal, a password manager's quick-fill popover, or any focused password field in any app — silently blocks every simulated keystroke system-wide, no matter which program sends it, with no error reported anywhere. This has nothing to do with Speakey's own state, which is why restarting never fixed it. The paste flow didn't check for this condition before, so the log kept showing "sent successfully" even when the keystroke was guaranteed never to arrive, making it look like a Speakey bug. It now checks whether secure keyboard input is active before pasting, and if so, skips the simulated keystroke entirely and shows a clear message instead — "Secure keyboard input detected — copied to clipboard, paste manually" — keeping the clipboard content available for 15 seconds so the user can paste it themselves

### 3.6.6 (2026-08-14)
- **Fixed recordings coming out barely audible after connecting certain external monitors or Type-C hubs.** The microphone-selection logic used to prefer any input device whose name contained "usb" — but many external monitors and hubs register a phantom "USB Audio" input device the moment they're plugged in, one that picks up almost no sound at all. That phantom device was winning over the microphone the user had actually selected in System Settings, so even though System Settings showed the correct input device with a normal level, Speakey was silently recording from the near-silent phantom device instead. It now trusts the system's default input device first (the one the user actually chose in System Settings), only falling back to keyword matching if that lookup fails, and the overly broad "usb" keyword has been dropped in favor of specific microphone brand names only (Yeti/Blue/Rode/Focusrite/Scarlett)

### 3.6.5 (2026-08-03)
- **Fixed cloud speech recognition failing permanently once the custom vocabulary grew large enough.** Groq's Whisper API caps the vocabulary hint at 896 UTF-8 *bytes*, not characters — since each Chinese character takes 3 bytes, that's really only about 260 Chinese characters of headroom. The custom vocabulary keeps growing with no cap as the "self-evolution" feature adds terms, and once it crossed that threshold, cloud recognition (Chinese/Taiwanese) started getting rejected by the server on every single request (shown as "Groq API 無回應 Error code 400"), and the built-in retry couldn't help since it resent the same oversized prompt. Local and Apple-engine recognition were unaffected. The prompt is now trimmed to fit the byte budget automatically, keeping the most recently added terms, so it can no longer grow past the limit

### 3.6.4 (2026-07-29)
- **Full Cantonese support.** Cantonese is now available as both a recognition and output language. Cloud and local Whisper use its dedicated language code, transcripts use Hong Kong Traditional Chinese, and AI polishing preserves Cantonese wording and grammar instead of rewriting it into Mandarin or Taiwanese Mandarin
- Macs configured for Hong Kong automatically default to Cantonese. Apple's built-in engine checks whether `zh-HK` is actually supported on that Mac before enabling it

### 3.6.3 (2026-07-27)
- **Fixed a crash when a local model file is missing.** If the local speech recognition model had been deleted by hand, left incomplete by an interrupted download, or removed by a disk cleaner, pressing the trigger key made Speakey vanish without a word (the underlying engine ran transcription on a null pointer). It now says "Local model file is missing — re-download it in Advanced Settings" instead of crashing

### 3.6.2 (2026-07-27)
- **You can now choose your own trigger key.** Advanced Settings gains a "Trigger Key" option — alongside the original Right Option, you can switch to Left Option or Right Command. Takes effect immediately, no restart needed
- **Keyboard shortcuts no longer trigger it by accident.** If you press another key while holding the trigger key, you're using a shortcut (like Cmd+C) rather than dictating, so the recording is aborted and discarded instead of dropping unexpected text into your document. You don't press other keys while actually speaking, so normal use is unaffected

### 3.6.1 (2026-07-26)
- **Recognition Language now defaults to your system language.** It used to default to "Auto-detect", but Apple's built-in engine requires an explicit locale, so a fresh install sitting on Auto-detect left that engine unselectable. Speakey now picks Chinese / English / Japanese / Korean based on your current macOS language (other system languages stay on Auto-detect). Existing users who never changed this setting are switched over too; a language you picked yourself is never overwritten
- Dropped the "Experimental" label from Taiwanese Han character output

### 3.6.0 (2026-07-26)
- **Added Apple's built-in speech recognition engine** (requires macOS 26+ on Apple Silicon): fully offline with no model download at all, and dramatically faster — a 35-second recording transcribes in 0.5s in our testing, 3–5× faster than local Whisper, with better handling of mixed Chinese/English technical terms
- Supports Chinese, English, Japanese and Korean. **Taiwanese Hokkien still uses Breeze-ASR-26** — Speakey switches automatically when you select it, and Taiwanese Han character output is unaffected
- Apple's engine requires an explicit locale (it cannot auto-detect the language), so it isn't available while Recognition Language is set to "Auto-detect" — the menu will prompt you to pick a language first

### 3.5.1 (2026-07-25)
- Clarified the API key screens: signing up for Groq is completely free with no credit card required, and the free tier covers thousands of voice inputs per day — so first-time users don't have to worry about cost

### 3.5.0 (2026-07-25)
- General optimizations

### 3.4.1 (2026-07-25)
- **Update checks now run on a recurring timer**: previously the check only ran once at app launch, so anyone who leaves their Mac on with Speakey running could go days without being checked. It now runs every 24 hours (for both app updates and local model updates), so you get new-version notifications even without restarting

### 3.4.0 (2026-07-25)
- **Much faster local recognition for long recordings**: past 30 seconds, whisper.cpp splits audio into multiple windows, which was triggering its built-in temperature-fallback retry loop — a 39-second recording took 120 seconds, ran the machine hot, and the retries actually produced *worse* output (unrelated hallucinated text). Disabling that fallback brings the same recording down from 121s to 2.9s (42× faster) and fixes the hallucination and dropped opening words at the same time. Recordings under 30 seconds are completely unchanged
- **Fixed polishing swapping personal pronouns**: under specific conditions (condense level "mild" + pasting into a technical tool), "you do it my way" was being rewritten as "do it your way" — the opposite meaning. Changing pronouns is now explicitly forbidden in the polishing rules
- **Reduced hallucinations at the start of transcripts**: leading silence/breath is now trimmed before recognition, reducing the chance the model invents unrelated words for that non-speech audio (0.2s of lead-in is kept so the first word is never clipped)
- "Launch at Login" moved into Advanced Settings; "Local Model Management" moved below "Check for Updates Automatically" for a tidier main menu

### 3.3.1 (2026-07-24)
- Added a clarifying note to the "Polish / Translation Model" menu: Taiwanese Hokkien (Han character) output uses a separate model (SARC-Taigi-LLM) and is unaffected by this menu — this avoids the confusion of switching output to Taiwanese Hokkien and then seeing no change in this menu's selection, making it look like nothing happened

### 3.3.0 (2026-07-24)
- **Context-aware paragraph breaks during polishing** — when pasting into Email or note-taking apps, if the content covers multiple points or shifts topic, polishing now automatically breaks it into paragraphs following the logical structure of what was said, instead of leaving it as one run-on block. Only paragraph breaks are adjusted — nothing is ever added that wasn't spoken (chat apps and other contexts are unaffected)
- Fixed a false positive in the polishing safety check — synonym substitution (e.g., the model rewriting "this week" as a different but equivalent phrase) could trip the "off-topic" detector and discard a perfectly good polished result; the detection threshold has been adjusted to fix this

### 3.2.1 (2026-07-24)
- **Fixed an issue where text would occasionally fail to auto-paste** — added active detection of macOS's "Automation" permission (needed to control System Events for sending Cmd+V, a separate permission from Accessibility), guiding you to System Settings if it's denied. Also, if pasting fails, the clipboard is no longer immediately restored — the result stays on the clipboard longer with an on-screen prompt to paste manually with Cmd+V, so the recognized text is never simply lost

### 3.2.0 (2026-07-23)
- **Added "Taiwanese Hokkien (Han Characters, Experimental)" output language** — polished Chinese text can now be further translated into Taiwanese Hokkien written in Han characters, using the local SARC-Taigi-LLM model (based on Google Gemma-3, fine-tuned and released by NYCU's Speech AI Research Center), running fully offline. Apple Silicon only. Quality has been consistently good across repeated testing but is still marked experimental — use with care
- Numbered lists (1. 2. 3.) now keep their numbering correctly when translated into Taiwanese Hokkien, instead of being mistranslated into Chinese numerals
- **Reorganized local model management** — "Remove Local Speech Model," "Remove Local TAIDE Model," "Remove Taiwanese Translation Model," "Show Model Storage Location," and "Check for Model Updates" are now grouped into a single "Local Model Management" submenu instead of cluttering Advanced Settings
- Selecting "Taiwanese Hokkien" as the recognition language while using online (Groq) recognition now requires downloading/switching to the offline model on Apple Silicon before the switch completes (offline accuracy is noticeably better); Intel Macs, which have no offline model available, still show a reminder but aren't blocked
- Fixed an issue where local speech recognition would occasionally hallucinate on short utterances (producing one or two unrelated characters); added a retry mechanism

### 3.1.1 (2026-07-23)
- **Fixed a selection bug in the first-time setup wizard**: the "Speech Recognition" and "Polishing" engine option groups shared the same container, so picking an option in one group would silently clear the selection in the other. They're now fully independent

### 3.1.0 (2026-07-23)
- **Added a first-time setup wizard** — brand-new installs are now guided through three choices: online (Groq) vs. offline vs. both for speech recognition and polishing (with download size disclosed upfront); your default recognition language (choosing Taiwanese Hokkien shows a tip that online accuracy is lower, with an option to also download the offline model); and setting up your Groq API key. Everything chosen here can still be changed anytime afterward in Advanced Settings
- Existing users who already have an API key configured are unaffected — the wizard won't interrupt an upgrade

### 3.0.0 (2026-07-23)
- **Dual-model local speech recognition**: Chinese/Taiwanese now automatically uses MediaTek's Breeze-ASR-26, which tested significantly more accurate than the general model; English/Japanese/Korean and auto-detect continue using whisper-large-v3-turbo. The app switches between them automatically based on detected language — no manual selection needed
- Dropped "(Experimental)" from the Taiwanese Hokkien mode label — real-world testing after the dual-model upgrade shows it's ready for regular use
- **Added local model update checking**: TAIDE / Breeze-ASR-26 / general Whisper are now periodically checked against their source repositories; when an update is found, you'll get a prompt and can re-download with one click, and the menu item itself shows an "(update available)" note
- Added "Show Model Storage Location" in Advanced Settings — opens the model folder directly in Finder
- Fixed: removing a local model that fails (permission issues, file in use, etc.) previously showed nothing on screen; it now displays a "Removal failed" message
- The EULA now discloses licensing for local models: publisher and license terms for TAIDE, Breeze-ASR-26, and Whisper

### 2.9.3 (2026-07-22)
- **Local speech recognition now uses your custom glossary**: previously only Groq cloud recognition benefited from the terms you set in "Add Custom Terms" for better accuracy; local (offline) Whisper now applies the same glossary too, improving recognition of proper nouns and specific spellings
- **TAIDE download dialog now discloses licensing**: clearly states the model is released by Taiwan's NSTC TAIDE project and is governed by its own license terms, separate from the Speakey software license

### 2.9.2 (2026-07-22)
- **Fix**: after removing a local model (TAIDE / speech recognition), the checkmark in the "Polish/Translate Model" and "Speech Recognition Model" menus stayed on the local model instead of jumping back to the actual Groq default in use. The state is now re-checked every time these menus are opened

### 2.9.1 (2026-07-22)
- **Numbered list formatting added**: when you explicitly enumerate points while dictating (e.g. "first / second / next"), AI polishing now automatically formats them as a "1. 2. 3." numbered list; if the numbering skips or repeats due to a slip of the tongue, it's automatically renumbered in speaking order. The actual content of each point is always kept exactly as spoken — the AI never reconciles contradictions or guesses the "correct" count for you
- **Fix**: after removing a local model (TAIDE / speech recognition), the corresponding "Remove Local Model" menu item didn't disappear until the app was restarted. It's now refreshed every time "Advanced" is opened

### 2.9.0 (2026-07-21)
- **Local speech recognition added**: a built-in whisper.cpp engine (no Groq required), model file about 550MB, one-time download. Combined with the local TAIDE polish engine, you can run the entire "record → recognize → polish" pipeline fully offline — no internet connection needed at all
- **Apple Silicon only** (M-series chips); the option doesn't appear on Intel Macs, for the same reason as local TAIDE polishing — CPU-only inference is too slow to be practical
- Fix: with recognition language set to "Auto Detect," short utterances (1-2 seconds) could be misidentified as needing translation, turning the whole result into English. Now the language is detected first and confirmed before transcribing, so short utterances are recognized correctly in their original language
- Added a "Remove Local Speech Model" management option (frees about 550MB)
- EULA updated to disclose the local speech recognition model's origin (OpenAI's open-weight Whisper, as distributed by ggerganov/whisper.cpp)

### 2.8.2 (2026-07-21)
- **Strengthened fix**: the 2.8.1 fix could still be unreliable in some cases. Now uses a more fundamental detection method — checking the "word-pair overlap" between the polished result and the original transcript. If the AI replaces the content with an unrelated answer (regardless of specific keywords or list formatting), it's now detected and automatically reverted to the raw transcript. Verified against the real case that triggered this

### 2.8.1 (2026-07-21)
- **Important fix**: dictated speech phrased as a rhetorical/self-directed question (e.g. "how should we make sure...", without addressing "you") could be mistaken by the AI polish step for a real question, causing it to generate an unrelated answer instead of transcribing the words. Fixed, with a new safety fuse that falls back to the raw transcript if this happens again

### 2.8.0 (2026-07-21)
- **TAIDE local model rebuilt**: now runs on a built-in inference engine, downloading the model file directly from Hugging Face — Ollama is no longer required. One less app to install, and no more background service lingering in memory or causing heat
- Added a proper in-app download flow (background download with progress) and a "Remove Local Model" option to free up 4.9GB
- **TAIDE local model is now Apple Silicon only** (M-series chips); the option no longer appears on Intel Macs — CPU-only inference of an 8B model is too slow to be practical, so it's not offered there
- Removed gpt-oss-20b and llama-3.1-8b-instant from the polish model list: testing showed no meaningful speed difference versus the flagship models, so the menu is simplified

### 2.7.0 (2026-07-21)
- **Auto-update added**: Speakey periodically checks GitHub for new versions. When one is found, click "Update Now" to automatically download, verify the signature (notarization + developer identity double-check), install, and relaunch — no more manual DMG downloads. Auto-checking can be turned off in Advanced settings, and you can always trigger "Check for Updates" manually
- Privacy disclosure updated to describe that the update check sends only a version query, no personal data or usage content

### 2.6.1 (2026-07-20)
- Important fix: when dictating imperative sentences ("look this up for me…", "help me compare…"), the AI polish step could mistake the content for instructions addressed to itself and answer instead (e.g., outputting "Sorry, I can't help with that"). Dictation is now always transcribed faithfully, with a new safety fuse that falls back to the raw transcript if the polish output ever looks like an AI reply — strongly recommended for anyone dictating into ChatGPT/Claude or other AI tools

### 2.6.0 (2026-07-20)
- **New "Self-Evolution"**: automatically analyzes your usage history, spots words that keep getting misheard, and proposes correction rules — approve once and they're fixed automatically forever. The more you use it, the more accurate it gets
- **New TAIDE local polishing option**: supports Taiwan NSTC's TAIDE model (runs locally on your Mac via Ollama, so polished text never leaves your computer); full setup guidance included. Speech recognition and translation still use Groq
- Local model resource optimization: capped context length and 3-minute idle auto-unload, preventing memory bloat and heat
- Fix: error when the spoken content was pure digits (e.g., "123")
- Fix: digit-heavy Chinese sentences being misdetected as foreign language and translated into English

### 2.5.1 (2026-07-19)
- Fix: Cmd+V paste (and Cmd+C/X/A/Z) not working in dialog text fields such as the API Key box — right-click was previously the only way

### 2.5.0 (2026-07-19)
- New "Taiwanese Hokkien (Experimental)" recognition mode — speak Taiwanese, and with output language set, get Chinese/English/Japanese/Korean text
- Selectable speech-recognition and polish/translate models, each labeled with developer and country of origin (defaults unchanged)
- New "Condensing Strength" with three levels: Off (fillers only) / Conservative (merge obvious repeats) / Aggressive (boil down to the point)
- Interface language now includes 日本語 and 한국어 (full EULA included), following the system or set manually
- Menu reorganized: API Key, models, condensing, and history grouped under "Advanced" for a cleaner main menu
- Active hint when recording volume is too low, instead of silently skipping

### 2.4.0 (2026-07-18)
- First public release: Apple-signed & notarized DMG for Apple Silicon and Intel (macOS 12+)
- Interactive install guide in four languages (繁體中文/English/日本語/한국어, auto-switching by system language)
- License terms built into the app's "About Speakey" dialog
- More precise privacy disclosure: clear separation of "must go through the cloud" vs. "100% local" data

## 📄 License

Free to use and share as-is; modification-and-redistribution, renaming/reselling, and reverse engineering are prohibited.
Full terms are available in the app's menu bar → "About Speakey" → "License Terms".

© 2026 wppppwpp. All rights reserved.

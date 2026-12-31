# Homeword

**Your words stay home. Turn audio and video into text and subtitles, right on your PC.**

> **MediaScribe is now Homeword.** Same app, new name. If you have MediaScribe, it updates itself to Homeword and keeps your settings, recent jobs and downloaded models.

Drop in a recording (a meeting, an interview, a lecture, a video) and Homeword gives you back the text, the subtitles and, if you like, a translation into other languages. It also recognises who is speaking.

It runs on Windows, with no account and no subscription. Your files are never uploaded anywhere: all the work happens on your computer.

👉 **[Get it from the Microsoft Store](https://apps.microsoft.com/detail/9PH4PXP30PCT)** (recommended: installed and updated by Windows, no warnings)

👉 or **[download the installer](https://github.com/homewordapp/Homeword-Releases/releases/latest)**: on the page that opens, under **Assets**, click `Homeword-Setup-<version>.exe`.

🌐 Website: **[homewordapp.github.io](https://homewordapp.github.io)**

---

## What's new in 0.34.0

Easier to fix who speaks, and long recordings that show how far they are.

- **One person too many in "Who speaks"?** Sometimes Homeword hears one voice as two people. Type the right person's name in the extra one's field and click **Merge with …** (for example **Merge with Julia**): their phrases go to that person in the text and in the transcript's files. **Undo**, right after, puts them back. It works in transcriptions with three or more people.
- **Long recordings show how far they are**: while Homeword works out who speaks, the progress says "part 3 of 24", and the time left counts down instead of jumping up at each new part.
- **Times that research tools read**: in texts and documents with times, past the first hour the time has two-digit hours ("[01:02:03]"), so research tools such as QualCoder link each time to the recording.
- **Fixed**: on long recordings the progress bar keeps moving while Homeword works out who speaks (before, it could stand still for more than a minute and looked stuck), and on a PC without an NVIDIA card that step uses up to about 1 GB less memory.
- **Fixed**: at start, Homeword only finishes its own recordings left unfinished by a crash; other programs' raw audio files (.pcm) in the output folder are left as they are.

## What was new in 0.33.0

Easier on small screens, with large text and with the keyboard, and clearer when something goes wrong.

- **Follows Windows' text size** (Settings → Accessibility → Text size), up to 150%: if you enlarged the text in Windows, it is larger in Homeword too, transcript included.
- **Small laptop screens**: the window fits above the taskbar (on a small screen it opens maximised), pages scroll instead of hiding their buttons, and windows such as Settings are never taller than the screen.
- **Keyboard only**: press Tab and every button, list and tab shows clearly where you are; screen readers say what each drop-down in Settings is for.
- **Clearer messages**: "the file can't be found any more", "this video has no audio" or "no one can be heard speaking", instead of a generic error or an empty transcript. A folder where Homeword can't save is reported before transcribing, not after.
- **Opens faster**: the window appears first and the transcription engine loads right after.

## What you can do

- **Transcribe** audio and video files, several at once or a whole folder.
- **Record** a meeting or a call straight from the app: your voice and what the PC plays (Teams, Zoom, Meet, videos), with the **text appearing live**. Press Stop and the full transcription starts on its own. When you are in a call, Homeword offers to record it.
- **Get subtitles** (`.srt`, plus `.vtt` from the settings), already split into readable, well-timed lines.
- **Make a video with the subtitles in the picture**, ready for social networks: classic, large in the middle, or on a dark band.
- **Copy every transcription to your notes** (an Obsidian vault, a OneDrive folder…) as Markdown, kept up to date.
- **Get the text** (`.txt`) in paragraphs, with the time at the start of each paragraph if you want it (research tools such as QualCoder link it to the recording), a **Word document** (`.docx`), a **PDF** or **Markdown**, and turn a finished transcription into another of these later, from **Export**.
- **Correct the result** right on the page: double-click a phrase to fix it or change who is speaking, find and replace a word everywhere, listen from any minute, slower if you need (0.5× to 1.5×). The table with every phrase (join, split, listen to each one) is under **⋯**. Saving updates every file.
- **Know who is speaking**: in recordings with several voices the text marks "Speaker 1", "Speaker 2"… automatically. At the end you can type their real names ("Mark", "Julia") and the app puts them in every file. With three or more people, if one came out as two, type the right name in the extra one's field and click **Merge with …**.
- **Translate** the result into one or more languages (42 available), also on your PC; even later, from the transcription's page. A more precise translation model is available in Settings.
- **Get a summary**, on your PC, shaped for the recording: decisions and things to do for a meeting, questions and answers for an interview, key ideas for a lecture; or just the **key points**, formal **minutes** with date, attendees and action items, or a **recap email** ready to send. Add your own instructions if you like, and choose the language it's written in. **Copy** puts it on the clipboard, ready to paste into an email or a chat; translations include the summary too. The first time, Homeword asks before downloading the summary model (about 3 GB); on PCs with 16 GB of memory or more it also suggests a more accurate one (about 7.5 GB).
- **Share** the text, the summary or the files: WhatsApp, Telegram, email, or Windows' Share window for Outlook, Teams and Nearby sharing. Or copy the transcript for ChatGPT or another assistant, with a ready-made request.
- **Ask questions** about a recording, or about all of them at once, and get short answers with the recording and the minute where it was said, on your PC.
- **Search** every transcription you made for a word or a name, from the library.
- **Watch a folder**: drop audio or video files in it and they are transcribed by themselves.
- **Find every transcription again** in the library on the left, grouped by day: open one to read it, listen to it, rename people, make the summary or translate again, even after closing the app.
- **Help the recognition** of names and special terms by typing them in "Words to recognise".
- **Never lose your work**: during long transcriptions the PC doesn't go to sleep and the part already done is saved every minute. If the job is interrupted, next time it picks up where it left off.

Files you can open: MP3, WAV, M4A, FLAC, AAC, OGG, OPUS, WMA, MP4, MKV, AVI, MOV, WEBM, M4V.
The interface is available in English and Italian, with a light or dark theme.

---

## Requirements

| | Minimum | Recommended |
|---|---|---|
| System | Windows 10 (version 1809) or 11, 64-bit | Windows 11 |
| Processor | 4 cores | 6 cores or more |
| Memory (RAM) | 4 GB: transcription and translation | 8 GB for summaries and questions; 16 GB for the more precise summaries |
| Disk space | about 3 GB | about 5 GB with summaries; up to 15 GB with every larger model |
| Graphics card | not needed | NVIDIA GTX 10 series or newer with at least 4 GB: transcription becomes many times faster ([see how much](https://homewordapp.github.io/#speed)) |
| Internet | only the first time you use each feature, to download its model | |

If you have a suitable NVIDIA card, Homeword notices and uses it on its own: there is nothing to install. On a PC below the minimum Homeword may be very slow or not work; you can still install it, at your own risk.

---

## Installation

**From the Microsoft Store (recommended).** Open **[Homeword in the Microsoft Store](https://apps.microsoft.com/detail/9PH4PXP30PCT)** and click **Get**. Windows installs it and keeps it up to date.

**With the installer from this page.**

1. **[Download](https://github.com/homewordapp/Homeword-Releases/releases/latest)** `Homeword-Setup-<version>.exe`.
2. Open it and follow the steps. No administrator rights are needed: the app is installed for your user only.
3. When it's done, you'll find Homeword in the Start menu.

**Windows says "Windows protected your PC"?** That's normal for programs that aren't widely known yet. Click **More info**, then **Run anyway**. If you want to be sure the file is exactly the one published here, see [Check the downloaded file](#check-the-downloaded-file).

---

## How to use it

1. **Drag** one or more files anywhere onto the window (or click **New transcription**, then **Choose files**).
2. Choose **what you need**: text, subtitles or both.
3. If you like, click **Change** to pick the quality, the spoken language or the languages to translate into.
4. Click **Transcribe**. You'll see the progress, the time left and the text as it arrives; meanwhile you can open your other transcriptions.
5. When it's done, the transcription opens on the page: read it, listen to it, correct it. **Copy**, **Share** and **Export** (open the files, or save them as Word, PDF, Markdown or subtitles) are at the top, and your files are also in the folder you chose.
6. Later, find it again in the library on the left.

**Which quality should I pick?** Under **Change**, **Quality** decides how carefully Homeword listens: **Balanced** suits most recordings, **Best** is for difficult audio and takes longer, **Fast** is for quick tries in any language. Homeword picks the model behind each level for your PC: on the processor Balanced is Parakeet, very quick in European languages; on a suitable NVIDIA card the larger Whisper models. If you prefer to choose the model yourself, the seven models are under **Advanced**:

| Model | Download | When to use it |
|---|---|---|
| Tiny, Base | 75-145 MB | less powerful PCs, quick tries |
| Small | 485 MB | a good balance on almost any PC |
| Medium | 1.5 GB | more accuracy, PCs with 8 GB of memory |
| Turbo | 1.6 GB | as accurate as Medium and faster: great for meetings |
| Large | 3.1 GB | the highest accuracy, NVIDIA card only |
| Parakeet | 672 MB | very quick and accurate on the processor, in English, Italian and 23 other European languages (for the others it uses Small) |

Each model is downloaded only once, the first time you use it. The same goes for the translator (about 500 MB) and summaries and answers (about 3 GB; the optional, more accurate summary model is about 8 GB). Speaker recognition is already included in the installer. In **Settings → Space and speed** you can see how much each one takes and delete the ones you don't use.

---

## Recording

Click **Record** in the library on the left, choose your voice (microphone), the PC's audio (calls, videos) or both, and start. The recording is saved as it goes; **Stop and transcribe** turns it into text right away. When you record both, the transcript calls you **You** (or by your name, if you type it on the recording screen) and tells the other people apart. Tick **Make a summary at the end too** to get the summary right after the transcript. While you record, the **live text** shows what is being said a few seconds later (on PCs without a suitable NVIDIA card it needs a processor with at least 6 threads).

Please tell people when you record them: the recording screen has a ready sentence you can say or paste in the call's chat (**Copy the notice**). Use headphones: with speakers the microphone picks up the others a second time.

If the app is open while you are in a call (Teams, Zoom, Webex, WhatsApp, or a call in the browser), it offers to record it. It only looks at which program is using the microphone, the same thing Windows shows with its microphone icon; nothing is listened to until you press **Record**.

---

## Privacy

*Privacy policy of Homeword (called MediaScribe until version 0.22), the app published on this page and in the Microsoft Store. Last updated: 1 December 2026.*

**In short: Homeword collects no personal data.** There is no account, no advertising, no analytics and no tracking. Your recordings, files, transcripts, translations and summaries stay on your PC: they are never sent to us or to anyone else.

**What stays on your PC**

- The audio and video you open or record, and everything Homeword makes from them: transcription, speaker recognition, translation, summaries and the answers to your questions all run on your computer. Searching your transcriptions and the watched folder work on your computer too.
- Your settings, the list of recent jobs and the downloaded models, in the `.homeword` folder of your Windows user profile (`.mediascribe` in versions before 0.23).

**When Homeword uses the internet**

- To download the models the first time they are needed, from Hugging Face, and, on PCs with a suitable NVIDIA card, NVIDIA's official library from the Python Package Index (PyPI).
- In the version downloaded from this page: to check whether a new version is out and, when you click **Update now**, to download it from GitHub. The Microsoft Store version is updated by the Store.
- Only if you choose **Google Translate** in the settings (it's off by default): the text to translate is sent to Google, under Google's privacy policy.

These requests carry none of your files or texts (except the text sent to Google, if you choose it). Like any download, the services involved see your IP address.

**When you share**

Homeword sends nothing by itself. When you use **Share**, the text or the files go to the app or web page you pick (WhatsApp, Telegram, your email, Windows' Share window…), under that service's privacy policy. **Copy for ChatGPT or another assistant** only puts the text on your clipboard: it leaves your PC when you paste it into an assistant, under that assistant's policy. For confidential recordings use Homeword's own Summary, which stays on your PC.

**Microphone and recording**

Homeword uses the microphone and the PC's audio only while you record, after you press **Record**. To offer to record a call, it checks which program is using the microphone (the same information Windows shows with its microphone icon); it doesn't listen to anything. Please tell people when you record them.

**Children**

Homeword is not aimed at children and collects no data from anyone.

**Removing your data**

Your transcripts are ordinary files: delete them as you like. The uninstaller offers to remove your settings and the downloaded models; **Settings → Space and speed** removes models at any time. Uninstalling the Microsoft Store version doesn't remove the `.homeword` folder in your user profile: delete it by hand if you want.

**Contact**

Questions about privacy: homeword.app@outlook.com. Any change to this policy will appear in this section, with a new date.

---

## Updates

When a new version comes out, Homeword tells you with a notice at the top. Click **Update now**: the app downloads the new version, checks that it's intact, updates itself and reopens. Your settings and the models already downloaded are kept.

---

## Uninstalling

From **Windows Settings → Apps → Homeword → Uninstall**.
While uninstalling you can choose whether to keep your settings and the downloaded models (handy if you plan to reinstall). Your audio and video files and the texts you created are never deleted.

---

## Check the downloaded file

Next to the installer, every version has a `SHA256SUMS.txt` file with the installer's "fingerprint". To check that the file you downloaded is identical to the one published:

1. Open **PowerShell** in the folder where you downloaded the installer.
2. Type: `Get-FileHash .\Homeword-Setup-<version>.exe`
3. The value shown must match the one in `SHA256SUMS.txt` (upper or lower case doesn't matter).

Automatic updates do this check on their own.

---

## Frequently asked questions

**It's slow.** On a PC without an NVIDIA card choose **Balanced** under **Change**: in European languages it is the quickest. In other languages choose **Fast**. With a suitable NVIDIA card, transcription is much faster.

**Speaker recognition got it wrong.** It works well when voices are different and people speak one at a time; with very similar voices, background noise or people talking over each other it can get confused. If one person came out as two, type the right person's name in the extra one's field under **Who speaks** and click **Merge with …** (with three or more people; **Undo**, right after, puts it back). If you know how many people are speaking, set it under **Change → How many people are speaking?** and transcribe again. With a single voice it writes no names.

**I closed the app halfway through a long file.** Open it again and transcribe the same file with the same quality: it picks up where it left off. The part already done is saved anyway as `<name>_partial`.

**How good are the summaries?** They are made by a small AI model on your PC: good at the main points, but they can get a detail wrong. Check important details in the transcript; the summary file reminds you.

**The text is too small or too large.** Homeword follows Windows' text size: Settings → Accessibility → Text size.

**The recording is noisy.** Background noise such as a fan or air conditioning costs little accuracy; other people talking loudly nearby costs more. A microphone close to whoever is speaking helps far more than any filter.

**Where are my files?** Next to the original files, or in the folder you chose under "Save to". On a transcription's page, **Export → Show in folder** opens it.

---

## Built with

Homeword is built on open-source components, including: [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and the [Whisper](https://github.com/openai/whisper) models (MIT) and NVIDIA's [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) model (CC BY 4.0, converted to ONNX by the sherpa-onnx project) for transcription, [M2M100](https://huggingface.co/facebook/m2m100_418M) (MIT) for translation, [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache-2.0) with the pyannote (MIT) and 3D-Speaker (Apache-2.0) models for speaker recognition, [Llama 3.2](https://www.llama.com/llama3_2/license/) 3B Instruct (Llama 3.2 Community License) for summaries and answers, and optionally [Llama 3.1](https://www.llama.com/llama3_1/license/) 8B Instruct (Llama 3.1 Community License), [FFmpeg](https://ffmpeg.org) (GPL) to read video files, and [Qt for Python](https://www.qt.io/qt-for-python) (LGPL) for the interface.

**Built with Llama.** Llama 3.2 is licensed under the Llama 3.2 Community License, and Llama 3.1 under the Llama 3.1 Community License, Copyright © Meta Platforms, Inc. All Rights Reserved.

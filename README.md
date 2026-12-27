# FeelSpector by Cook'N-IT

*Feel the hit. Inspect the parts.*

FeelSpector listens to your remixes and mashups, gives each a **Hit Potential** score, and tells you in plain words what to fix. Then it helps you fix it, and builds
your mixtape.

**[Download the newest version](https://github.com/cookn-it/feelspector-releases/releases/latest)** - free, for Windows 10 and 11 (64-bit).

## What it does
- **Scores your mix** next to the hits YOU choose, with pointers: loudness, vocal level, keys that clash, timing slips, energy, arrangement.
- **Critiques a take**: what to keep, what to fix, and a suggested take beside yours. Your own take never changes.
- **Mix desk**: every stem on its own lane, with cutting, fades, effects and automation.
- **Will they mash?** Checks an acapella and an instrumental before you build it: key, tempo and chords.
- **Chords and lead sheets**: the vocal melody, the chords, the words and the bass line as sheet music (MusicXML) or MIDI.
- **Mixtapes**: picks the order, blends the songs beat on beat, and makes one WAV or MP3.

Everything runs on your own PC. Your music is never uploaded.

## Install it
1. Open the [newest version](https://github.com/cookn-it/feelspector-releases/releases/latest) and download the file that ends in `-setup.exe`.
2. Double-click it. Windows may say **"Windows protected your PC"**, because the file isn't signed. Click **More info**, then **Run anyway**.
3. Start **FeelSpector** from the Start menu. Press **F1** for help on any page.

Rather not install? Download the `-portable.zip`, unzip it, and start `FeelSpector.exe` in it.

## The AI Pack (optional)
The stems, the lyrics and "Feels like" need the AI Pack. It's a separate download because it's big: about 4 to 5.5 GB. It needs the internet once. After that it all runs on your PC.
1. Install **Python 3.12** from [python.org](https://www.python.org/downloads/). Tick **Add python.exe to PATH**.
2. Download `FeelSpector-AIPack-maker.zip` and **unzip it**.
3. Double-click `build-AIPack.bat` in the unzipped folder, and give it time.
4. Start FeelSpector again. **Settings > AI Pack** says "AI Pack found".

No AI Pack? The score, the chords, the mash check and the mixtapes still work. The Mix desk, the critique and lead sheets need stems.

## Good to know
- Add **3 or more hits** to the Hit Library first. Then the score is about your taste. Until then it uses a general starting point, and says so.
- It reads WAV, FLAC, MP3, OGG and AIFF. Not M4A.
- A score is a measurement, not a promise. The final call is yours.

## Something wrong, or an idea?
Open an [issue](https://github.com/cookn-it/feelspector-releases/issues). Say which version you have (it's on the About page) and what you did just before.

## License
Free to use. You may not sell it or change it. The music you make with it is yours. See [LICENSE.txt](LICENSE.txt).
The parts made by others have their own licenses: they're in the program, under **Help > What it's made with**.

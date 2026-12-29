# Roodad (روداد)

A meeting note-taker for the Mac menu bar. It transcribes Urdu mixed with English, works out who spoke and writes the minutes,
on your own Mac.

This page is only for downloads.

## Install

You need an Apple silicon Mac (M1 or later) with macOS 13 or newer. Recording the other side of online calls needs macOS 14.6.

Roodad isn't registered with Apple, so macOS blocks it until you allow it: once for the downloaded file and once for the app.
The warning says that Apple could not check it, not that something was found.

1. Download the `.dmg` file from the [latest release](https://github.com/artalat/roodad-releases/releases/latest) and open it.
2. macOS says it was **Not Opened**. Click **Done**, not Move to Bin.
3. Open **System Settings → Privacy & Security** and scroll down to **Security**. Next to the message about Roodad, click
   **Open Anyway** and confirm with your password or Touch ID.
4. Drag Roodad to **Applications**.
5. Open Roodad from Applications. The same warning appears for the app: click **Done** and repeat step 3.
6. Follow the setup, and allow the microphone when macOS asks. It downloads about 950 MB of speech and voice models.

### If there is no Open Anyway button

It only shows for about an hour after macOS blocked something. Open the file or the app again, click **Done** and look again.

If that doesn't help, these commands remove the "downloaded from the internet" mark, so that macOS opens Roodad normally.
Only do this for apps whose source you trust.

For the downloaded file (change the version number to yours):

```bash
xattr -d com.apple.quarantine ~/Downloads/Roodad_0.1.0.dmg
```

For the app, once it is in Applications:

```bash
xattr -dr com.apple.quarantine /Applications/Roodad.app
```

## Set up the minutes

Minutes are written by an AI model. To run it on your own Mac, install [Ollama](https://ollama.com/download) (free), open it and
download the model. It is about 8 GB and suits Macs with 16 GB of memory or more:

```bash
ollama pull gemma3:12b
```

With less memory, use the smaller model, and enter `gemma3:4b` in Roodad under Settings → Minutes and questions → Model:

```bash
ollama pull gemma3:4b
```

Or choose Claude, Gemini or OpenAI in Roodad's Settings.

## Updates

Roodad looks for new versions by itself and installs them.

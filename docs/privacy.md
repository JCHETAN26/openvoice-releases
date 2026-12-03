# Privacy

[← Back to downloads](../README.md)

**OpenVoice runs entirely on your computer.** There is no OpenVoice server, no account
and no analytics.

## What stays on your computer

- **Your voice.** Audio is processed in memory and never saved or sent anywhere. The
  microphone is open only while you hold a key, or the whole time hands-free mode
  ("Nova") is on. Your system shows its microphone indicator whenever it's open.
- **Your text.** Speech recognition and the AI that cleans up your text both run
  locally. What you dictate goes only into the app you're typing in.
- **Your screen.** For commands like "click Sign in", OpenVoice reads the names of the
  buttons and fields in the front window through your system's accessibility features
  (the same ones screen readers use). This is done on your computer, only when you give
  a command.
- **Your clipboard.** To type quickly, OpenVoice pastes your text, then puts back
  whatever you had copied. Its own text is marked so clipboard managers skip it.
- **Your personal dictionary** (names and words it learns) is a plain text file on your
  computer.

## What uses the internet

1. **The first launch** downloads the speech model from GitHub and the AI model from
   Hugging Face (about 1 GB, once).
2. **Update checks**: once a day it reads this repository's latest release, to tell you
   when there's a new version. The request contains nothing about you.

That's all. You can verify it with any network monitor.

## Safety rules

- It never types into password fields.
- It refuses to act on passwords said out loud, and on mass deletes.
- It asks for a spoken "yes" before Send, Delete, Pay, Buy, Log out and similar actions.
- It only clicks or fills things that are actually on screen.

## Recordings for testing

The menu has an option, **Keep Recordings for Testing**, that saves your dictations to
a folder on your computer so you can review them. It's **off** by default, and the files
never leave your computer.

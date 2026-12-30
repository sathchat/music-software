# Music Software

Software that drafts editable Ableton sets from a description or a sample, learning how songs are built from DJs' rekordbox libraries. By [Sathvik Chatta](https://sathchat.github.io/).

- **About the project:** https://sathchat.github.io/music-software/
- **Library report for DJs:** https://sathchat.github.io/music-software/djs/

The report works now. The bot isn't built yet.

## What's here
- `index.html`: the project page
- `djs/index.html`: the library report. A DJ adds a rekordbox XML export and, if they want, the USBANLZ analysis folder. Everything is read in the browser.
- `assets/rekordbox.js`: reads the XML and the .DAT, .EXT, .2EX and .3EX files (also runs in Node)
- `assets/mix.js`: library stats and mixing rules (also runs in Node)
- `assets/djs.js`: draws the report
- `assets/store.js`: saves a library when the box is ticked, and deletes it with a private link
- `backend/setup.sql`: the database, who can read what, and what each saved byte means

## Running it
There's no build step. Run `python -m http.server 8000` and open http://localhost:8000/. Colors, fonts and the header art load from the [website repo](https://github.com/sathchat/sathchat.github.io), so every project shares one daily palette.

## Data
Only the public Supabase key belongs in this repo. Never commit the secret key, or anyone's library.

Not affiliated with Ableton or rekordbox. Built with help from Claude and ChatGPT.

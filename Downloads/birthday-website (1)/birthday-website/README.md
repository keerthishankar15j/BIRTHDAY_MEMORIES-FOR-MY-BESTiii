# Birthday Surprise Website

- `index.html` – the complete website (HTML, CSS and JavaScript in one file). This is the exact page running on claude.ai.
- `media/photos/` – the 10 gallery photos (resized copies of your own photos).
- `media/audio/` – your song: `song.mp3` (audio only) and `song-audio.mp4` (audio-only AAC, the copy the live site uses).
- `settings.json` – clues, captions and which file goes where. The password is NOT included.

## Important
The live site keeps its password hash, clues, photo list and music in the claude.ai artifact's
cloud storage (the `db` and `assets` features). `index.html` therefore works only inside that
environment. Opened from your computer, it shows the page but cannot unlock or load photos.

To host it elsewhere (Netlify, Vercel, GitHub Pages) it needs a small conversion: replace the
`claude.use("db")` / `claude.use("assets")` calls with static files (`settings.json` + `media/`)
and a password check. Ask Claude to do this conversion if you want it.

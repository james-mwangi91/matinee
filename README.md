# Matinee

A simple, modern movie-streaming web app for **free and legal** films: public-domain classics and Creative Commons open movies from the [Internet Archive](https://archive.org).

## Features
- Featured film hero, plus shelves for **Just added**, **Most watched**, **Newest releases**, **Open movies** and every genre
- Genre filters: Action, Adventure, Comedy, Romance, Drama, Horror, Sci‑Fi, Thriller, Crime & Noir, Western, Animation, Family, Silent era, Documentary
- Search by title, actor, director or keyword, with sorting (most watched, recently added, newest, oldest, A–Z)
- Player with a **quality picker** (1080p / 720p / 480p / 360p / 240p, whichever the Archive has, with file sizes). Switching keeps your place. Phones default to 480p and slow connections to 360p, and the app remembers your choice
- **Continue watching** with progress bars and resume, saved in your browser
- Falls back to the next quality if a stream fails. Deep links: `#action`, `#film-<archive-id>`

## Run it
It's one static file with no build step and no API key.

- **Locally:** `python3 -m http.server 8000` in this folder, then open http://localhost:8000
- **Free hosting:** push this folder to a GitHub repo and turn on *Settings → Pages* (or drag the folder onto Netlify Drop / Cloudflare Pages).

## Sources
All data and video come from the public Internet Archive APIs (`advancedsearch.php`, `/metadata/`, `/download/`, `/services/img/`). Every title links to its archive.org page with its licence. Please consider [donating to the Archive](https://archive.org/donate).

# Bardboard
A private, manually controlled campaign soundtrack library, built with HTML, CSS and vanilla JavaScript. No dependencies or server-side secrets.

## Start
1. Extract this ZIP.
2. Open a terminal in the `bardboard` folder.
3. Run `python -m http.server 8000` (Windows: `py -m http.server 8000` also works).
4. Visit `http://127.0.0.1:8000/index.html` in a browser. Keep the terminal running.

The original demo audio works immediately. Create playlists, add soundtracks, edit a cue's campaign display name, add phases and assign each its own track. Click a row's play icon and then the phase buttons on the right. Space toggles playback; Alt+1 through Alt+9 select phases. Repeat is enabled by default. Uploaded audio is stored in the browser's IndexedDB, and playlist data in localStorage. Browser data clearing removes this data. Audio files are not uploaded to a server.

## Spotify (optional)
This app uses Spotify's Web API with Authorization Code + PKCE. Spotify tracks play on a Spotify Connect device (desktop/phone/web player), not through the HTML audio element. The dashboard manually selects tracks, repeats, pauses and seeks. It does not download, mix or synchronize Spotify audio with game software or video. Use only for personal listening and only if your use is permitted by Spotify's developer policy. Spotify prohibits game integrations and certain synchronization use cases; review https://developer.spotify.com/policy before using or distributing this app for a tabletop campaign. If your use is not permitted, use local audio you have rights to play instead.

1. Create an app at https://developer.spotify.com/dashboard, select Web API, and register exactly `http://127.0.0.1:8000/index.html` as its redirect URI. Do not use localhost. Developer mode currently requires the app owner to have Premium and has account/quota restrictions. Playback requires Premium. Add your Spotify account to the app's permitted users if needed.
2. Open Bardboard's Settings. Paste the app's Client ID (NOT Client Secret), then Connect Spotify and approve the permissions.
3. Start Spotify on your computer or phone and play something briefly so a device is available. Find music in Bardboard and search for tracks or paste a Spotify track link. Choose a track for each phase.
4. Play your cue. The app uses the active device, or the first available unrestricted one. Some devices may not support volume or repeat controls. The Spotify account may retain the repeat setting when you leave. Disconnect in Settings when finished.

Live Spotify authentication and playback require your account and device, and have not been end-to-end tested. Search limits follow current development-mode rules (10 tracks per request). All sample names are fictional original demo sounds; no commercial songs are bundled. The Wolf campaign is preloaded as editable example data.

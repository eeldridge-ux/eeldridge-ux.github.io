# Moodwave

> A web app that turns a color into a playlist. Pick a color for your mood, add a public Spotify profile if you want, and get 50 songs that blend your mood with your taste.

type ...................... Team project
product ................... Web app
team ...................... Team project
my role ................... Product spec, build, testing
built with ................ Claude, React, Spotify API
when ...................... April 2026
human page ................ #moodwave

## ── TRY IT: COLOR IN, MOOD OUT ──

Audio feature targets
Genres it leans toward
Generated playlist

### Happy mix
50 songs · showing 12
This demo runs the mood side of Moodwave in your browser with a simplified version of the mapping. The full app also pulls your public Spotify playlists and searches Spotify for real tracks, which needs API keys that can't go on a public page.

## ── DECISIONS: THE SPEC ──


### Warm colors mean energy, cool colors mean calm
Hue sets the kind of mood, saturation sets how intense it is, and lightness sets how positive it feels. Together they become targets for valence, energy, tempo, danceability, and acousticness.

### Ground the mapping in real data
I picked the Moodify dataset from Kaggle, about 278,000 songs labeled happy, energetic, calm, or sad. A color that sits between moods gets a blend of their targets instead of snapping to one.

### Public playlists only, and say so
Users paste a public Spotify profile link. No login is needed, and the app tells users that only public playlists can be read. People with no playlists get recommendations from mood alone.

### Export a list instead of writing to Spotify
The playlist lives in the app as a list of 50 songs that users can rate and export as CSV, JSON, Spotify links, or an M3U file.
Why: Writing playlists across Spotify, Apple Music, and YouTube runs into their terms of service. A list works anywhere.

## ── MY PART: HOW IT WAS BUILT ──

My team helped shape the decisions. The build was me and Claude: I turned our idea into a full spec, Claude wrote the code, and I set up the Spotify developer app, ran it, and tested it.
The first working version returned "Spotify unavailable." Spotify had shut down the recommendations endpoint for most developer apps, so we switched to a search-based approach: run several mood-matched searches, fetch each track's audio features, and rank tracks by how closely they match the mood. A small server keeps the API keys out of the browser.

/* EOF */
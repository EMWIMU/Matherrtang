# Pronunciation recordings

The app shows a speaker button next to a word only when a recording for it exists.

1. Ask a native speaker to record each word in `recording-list.csv` (one short MP3 per word, a phone voice memo is fine).
2. Save each file under the name in the "save as" column, e.g. `audio/kikuyu/wimwega.mp3`.
3. Add the key (without `audio/` and `.mp3`) to `index.json`, e.g. `["kikuyu/wimwega","dholuo/misawa"]`.
4. Upload to GitHub. The button appears on the next load.

Only use recordings the speaker has agreed can be published in the app.

## Your own celebration song

The stamp party plays an original drum-and-shaker tune made in the browser. To use a real recording instead, add `audio/celebrate.mp3` and put `"celebrate"` in `index.json`. Only use music you have permission to publish.

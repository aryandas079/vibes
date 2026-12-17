# Privacy Policy

This Privacy Policy describes how the **Vibes** Android application (`com.aistudio.musica.lyrics`) handles your information, based directly on the current source code in this repository.

## 1. Permissions Used

The app declares the following permissions in `app/src/main/AndroidManifest.xml`:

* **Microphone (`RECORD_AUDIO`)**: Requested when you use Voice Search, Hum-to-Search, or Ambient Music Recognition.
* **Audio Files (`READ_MEDIA_AUDIO` on Android 13+, `READ_EXTERNAL_STORAGE` on Android 12 and below)**: Requested only when you tap **Sync Device Storage** in your library to read audio files stored on your device via Android `MediaStore`.
* **Notifications (`POST_NOTIFICATIONS`)**: Requested on Android 13+ at startup to show media playback controls in the notification shade.
* **Display Over Other Apps (`SYSTEM_ALERT_WINDOW`)**: Requested via Android Settings at startup so the floating mini-player pill can appear while audio is playing in the background.
* **Internet & Network State (`INTERNET`, `ACCESS_NETWORK_STATE`)**: Used to query music metadata, stream 30-second audio previews, load artwork and lyrics, call optional Gemini AI features, and sync optional cloud data.
* **Foreground Service & Wake Lock (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK`)**: Keeps audio playback running when the screen is off or the app is in the background.
* **Vibration (`VIBRATE`)**: Provides haptic feedback on player controls.

## 2. Microphone & Audio Data

Vibes uses the microphone only when you actively open one of three search/recognition sheets:

* **Hum-to-Search**: Records up to 6 seconds of 16-bit mono PCM audio into memory using Android `AudioRecord`, and calculates volume amplitude, average vocal pitch (Hz), and pitch variance on your device. **Raw microphone audio is never saved to disk and is never uploaded to any server.** If a Gemini API key is built into the app, only a text prompt containing those computed numbers (average pitch in Hz and pitch variance) and up to 25 track titles/artists/genres from the in-app catalog is sent to Google Gemini; otherwise, matching runs offline on your device. The resulting song title and artist are then queried on Deezer and/or iTunes to load track metadata and a preview clip.
* **Ambient Music Recognition**: Records up to 5 seconds of 16-bit mono PCM audio into memory via `AudioRecord` to compute an average volume level locally. **Neither raw microphone audio nor an acoustic/spectral fingerprint is saved to disk or sent off your device.** If a Gemini API key is built into the app, only a text prompt containing that average volume value and up to 30 catalog track titles/artists is sent to Google Gemini; otherwise, a local catalog matcher selects a candidate, and the app fetches track metadata and lyrics as usual.
* **Voice Search**: Uses Android's built-in `SpeechRecognizer` (`RecognizerIntent.ACTION_RECOGNIZE_SPEECH`), which delegates microphone capture and speech-to-text transcription to your device's system speech recognition provider (typically Google Speech Services). Vibes does not record or store raw voice audio; it receives only the transcribed text query, strips leading voice command phrases locally, saves the search term to your local search history, and searches Deezer, iTunes, and the local track cache.

## 3. Data Sent to Google Gemini (Optional AI Features)

Requests to the Google Gemini API (`generativelanguage.googleapis.com`) are sent over HTTPS **only** when a non-placeholder `GEMINI_API_KEY` is provided at build time (by default `.env.example` uses a dummy key, and the app falls back to offline/algorithmic logic instead). When enabled, Vibes sends:

* **AI Song Discovery**: Up to 8 recent search queries, your top 4 played artists with play counts, and up to 6 recently played tracks (title, artist, genre) — or up to 6 favorited tracks if your listening history is empty.
* **AI Mood & Activity Playlists**: Your chosen mood, activity, optional custom prompt text, and up to 5 song titles/artists from your listening history or favorites.
* **AI Lyrics Lookup, Translation & Explanations**: Song title and artist name (when Lyrics.ovh and LRCLIB do not return full lyrics), lyric lines and target language (for translation), and song title, artist, and a selected stanza or up to 1,000 characters of lyrics (for meaning explanations).
* **Hum-to-Search & Ambient Recognition**: Computed pitch/volume summary values and in-app catalog track lists as noted in Section 2 (never raw audio).

Whether Google uses Gemini API prompts for model improvement or only abuse-monitoring retention depends on whether the distributed build's API key uses a paid or unpaid Gemini API project (**TO CONFIRM** for distributed releases).

## 4. Other Network Services & Data Shared

When you browse, search, play previews, or sign in, Vibes contacts these services:

* **Apple iTunes Search API & Media CDNs (`itunes.apple.com`, `mzstatic.com`, `audio-ssl.itunes.apple.com`)**: Receives your search queries, artist/album names, and chart requests; serves album artwork and 30-second audio previews.
* **Deezer Public API & Media CDNs (`api.deezer.com`, `dzcdn.net`)**: Receives your search queries, artist names, and chart requests; serves album/artist images and 30-second MP3 previews.
* **LRCLIB (`lrclib.net`) & Lyrics.ovh (`api.lyrics.ovh`)**: Receive song titles, artist names, and lyrics search queries to return synced or plain lyrics. *(The codebase also defines an unused `lyrist.vercel.app` interface that is not called.)*
* **Unsplash (`images.unsplash.com`)**: Used only to load static fallback cover images when track artwork is missing.
* **Google Sign-In, Firebase Authentication & Cloud Firestore (Optional)**: Signing in is optional. If you sign in with Google via Android Credential Manager and Firebase Auth, Vibes receives and stores your Firebase user ID (`uid`), email address, display name, and profile photo URL, and syncs your profile (`uid`, email, display name, photo URL, auth provider, `lastActiveAt`), favorited songs, and listening history (up to 20 recent tracks during sync plus newly played tracks) to Google Cloud Firestore (`users/{uid}`). *(Note: `app/build.gradle.kts` also declares `firebase-ai`, `firebase-appcheck-recaptcha`, and `firebase-appcheck-debug` dependencies, though they are not called in the app source code; **TO CONFIRM** whether server-side Firebase App Check enforcement is enabled on the Firebase project.)*
* **External Streaming Apps & Links**: When you tap a streaming platform card or share button, Vibes checks whether supported streaming apps are installed (`PackageManager.getLaunchIntentForPackage`) and opens the external app or website with the selected song's title, artist, or track ID. Opening an external platform or tapping the GitHub link in the Developer dialog leaves Vibes and is governed by that destination's privacy policy. *(The in-app "Spotify Embed" sheet plays the iTunes/Deezer 30-second preview inside Vibes and does not load Spotify in a WebView.)*

## 5. What Stays on Your Device

Unless you sign in and sync with Cloud Firestore (or use optional Gemini / third-party lookup APIs), your library data stays locally on your device:

* **Room SQLite Database (`musica_db`)**: Favorite songs, listening history (logged after 7 seconds or 25% of playback), cached song search/chart metadata, cached lyrics and song credits, followed artists, and custom playlists.
* **SharedPreferences**:
  * `vibes_search_prefs`: Your last 5 search queries.
  * `musica_auth_prefs`: Cached Google/Firebase session fields (`uid`, email, name, photo URL, provider) while signed in.
  * `musica_daily_mix_prefs`: Cached Daily Mix track IDs and refresh timestamp.
* **Image Cache & Local Audio Scan**: Coil caches downloaded artwork on-device. When you tap **Sync Device Storage**, `DeviceAudioScanner` queries local audio metadata from Android `MediaStore` into memory for offline playback without uploading your files.
* **Android Backup**: `AndroidManifest.xml` currently sets `android:allowBackup="true"` with default template rules (`backup_rules.xml` and `data_extraction_rules.xml`), so Android's system backup may include local app data if enabled in your device settings.

## 6. Analytics, Crash Reporting, and Advertising

Based on `app/build.gradle.kts` and `gradle/libs.versions.toml`, Vibes does **not** include any analytics SDK (such as Firebase Analytics), crash reporting SDK (such as Crashlytics), or advertising SDK (such as AdMob). Standard HTTP status lines are logged locally to Android Logcat via OkHttp `HttpLoggingInterceptor` (`Level.BASIC`).

## 7. Third-Party Services & Privacy Policies

* **Google (Gemini API, Firebase Auth, Cloud Firestore, Google Sign-In, Android Speech Recognition)**: [Google Privacy Policy](https://policies.google.com/privacy) | [Firebase Privacy and Security](https://firebase.google.com/support/privacy) | [Gemini API Terms](https://ai.google.dev/gemini-api/terms)
* **Apple (iTunes Search API & Media CDNs)**: [Apple Privacy Policy](https://www.apple.com/legal/privacy/)
* **Deezer (Public API & Media CDNs)**: [Deezer Privacy Policy](https://www.deezer.com/legal/privacy)
* **LRCLIB**: [LRCLIB Privacy Policy](https://lrclib.net/privacy)
* **Lyrics.ovh**: [lyrics.ovh](https://lyrics.ovh/) — Privacy Policy URL: **TO CONFIRM** (no standalone privacy policy page is published on `lyrics.ovh`)
* **Unsplash**: [Unsplash Privacy Policy](https://unsplash.com/privacy)
* **External Streaming Platforms (only if opened via deep link)**: [Spotify](https://www.spotify.com/legal/privacy-policy/), [Apple Music](https://www.apple.com/legal/privacy/), [YouTube Music](https://policies.google.com/privacy), [Amazon Music](https://www.amazon.com/privacy), [Deezer](https://www.deezer.com/legal/privacy), [SoundCloud](https://soundcloud.com/pages/privacy), [TIDAL](https://tidal.com/privacy)

## 8. How You Can Stop Collection & Clear Data

* **Revoke Permissions**: Open Android **Settings > Apps > Vibes > Permissions** (and **Display over other apps**) to revoke Microphone, Music and audio / Storage, Notifications, or Overlay access at any time.
* **Clear In-App Data**: You can remove search history items or clear search history, delete playlists, unfollow artists, remove favorites, and clear listening history in the app. Note that clearing listening history in-app deletes only local Room database rows; removing a favorite also removes it from Cloud Firestore if signed in.
* **Wipe All Local Data**: Open Android **Settings > Apps > Vibes > Storage & cache > Clear storage**, or uninstall the app, to delete the Room database, `SharedPreferences`, and image cache.
* **Stop Cloud Sync**: Tap **Sign Out** in the Account sheet to disconnect your session and clear `musica_auth_prefs`.
* **Delete Cloud Firestore Data**: Vibes does not currently provide an in-app button to delete your `users/{uid}` document or synced `history` subcollection from Cloud Firestore. **TO CONFIRM** how long Firestore data is retained and how users can request deletion of remotely synced records.

## 9. Contact

* **Maintainer**: Aryan Das ([GitHub](https://github.com/aryandas079))
* **Contact Email**: **TO CONFIRM** (no contact email is currently listed in `README.md`)

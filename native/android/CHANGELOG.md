# Changelog

## 0.18.16

- El salvapantallas se queda fuera con cualquier video en pantalla: series, películas, Anime, TV en vivo, grabaciones y la vista previa de la guía. Si el video se pausa o se detiene, el salvapantallas puede volver.

## 0.18.15

- Mientras se reproduce un capítulo o un canal, el Stick deja de tratarlo como inactividad. El salvapantallas ya no entra encima del video. Si pausas y no tocas el control, el salvapantallas puede volver.

## 0.18.14

- En Continuar viendo, si terminas un capítulo y hay otro después, la fila muestra ese siguiente aunque no lo hayas empezado. Vale en Series y en Anime.
- En la ficha de una película o una serie se ve el progreso: barra llena en lo ya visto y parcial donde te quedaste.
- Los favoritos se ordenan por lo que viste más reciente.
- En la ficha de una serie hay un botón para actualizar solo esa serie y traer temporadas o capítulos nuevos, sin sincronizar todo el catálogo.

## 0.18.13

- Series queda ordenada por la fecha de salida más reciente. 2026 va primero. Dentro de un mismo año, el estreno va antes que una serie vieja que llegó a ese año con capítulos nuevos. El indicador de nuevos episodios no adelanta una temporada de 2025 por encima de un estreno de 2026.
- Las filas de género en Series y la lista de series en Anime usan ese mismo orden.

## 0.18.12

- El carrusel de Anime llena varias páginas con los títulos más nuevos, películas y series. Derecha sigue pasando de dos en dos.
- Cada carta muestra el logo y si es película o serie. Si una serie ya abierta tiene capítulos más nuevos que su estreno, la carta también lo dice.
- En la ficha de una película o serie, si el título o la categoría dice de dónde viene (Netflix, Prime Video, Disney+ y otros), ese nombre aparece arriba a la derecha.

## 0.18.11

- Anime muestra el catálogo en cuanto entras, con lo que ya está guardado en categorías de anime. El resto de títulos se completa después, sin dejar la página en blanco.
- El carrusel enseña dos cartas y un recorte de la tercera. No repite el mismo título. Al pasar de una pareja a la siguiente, la página rebota; igual al volver.

## 0.18.10

- Al terminar un capítulo, en el último minuto aparece el botón de siguiente capítulo. Funciona en cualquier serie. OK salta al siguiente; no cambia solo.
- Los botones de reproducción quedan solo con icono, en el reproductor y en la ficha del título.
- El audio y los subtítulos que eliges en una serie se usan en los capítulos siguientes de esa misma serie.

## 0.18.9

- En el carrusel de Anime, izquierda y derecha recorren las recomendaciones. En la última, derecha sigue hacia abajo; en la primera, izquierda vuelve a la barra. Un clic abre la carta.

## 0.18.8

- El carrusel de Anime enseña la carta actual y un recorte de la siguiente. Un clic en la carta abre ese título. Las recomendaciones van en ese carrusel.
- Hay más espacio entre las secciones de Anime.
- Continuar viendo muestra una sola carta por serie o película: el capítulo o la copia que viste más reciente.

## 0.18.6

- El aviso de actualización ahora dice qué trae esa versión. El texto es la sección de esta lista, en español, y así queda en cada versión que se publique.
- Anime recorre todo el catálogo ya guardado (TV en vivo, películas y series) y lo abre por categoría, año y género. El buscador de esa página solo mira anime.
- El banner de recomendaciones cambia de imagen cada 10 segundos. El botón Anime se queda naranja, y la barra también mientras esa sección está abierta.

## 0.18.5

- **Anime catalogue.** The tab now reads every live channel, movie and series already stored whose category, title or genre says anime (including manga). The home shows a sample. Categories, years and genres open the rest, and the search box on that page only looks inside anime.
- **Banner.** Recommendations rotate every 10 seconds on the backdrop. The panel does not send a trailer file, so the banner does not start the real episode.
- **Orange rail.** The Anime button stays an orange pill. While that section is open, the side rail and the bottom bar turn orange. Live TV, Movies and Shows keep their own colours.

## 0.18.4

- **Anime shelf.** A new tab, marked with ア, lists featured movies, series and recommendations taken from categories and titles the provider already marks as anime. The page, the detail buttons and the player controls use an orange-on-black theme. Playback is the same player as Movies and Shows. On that player the controls are icon-only, and a series gets a next-episode button. Live TV is unchanged.

## 0.18.3

- **New episodes.** Opening a series reads the season and episode air dates the panel already sends. A 2025 show that added a season in 2026 gets a small “New episodes” banner, and the category files it with 2026. The premiere year stays on the detail page. A show you have not opened yet stays on its premiere year — reading every series would be one request per title.

## 0.18.2

- **Poster focus no longer shoves the row.** Cards keep a fixed size. The purple ring is drawn in a gutter that is always there, so moving between titles does not grow the card or shift its neighbours.
- **Back from a category returns to that row.** The grid remembers how far you had scrolled and puts focus back on the poster you opened, instead of the search bar at the top.
- **Languages on the detail page.** A film or show lists the languages stamped on its title (and on other copies of the same film) and any audio language the panel sends with the title info.
- **Continue watching is split.** Movies only lists films in progress. Shows only lists episodes, titled with the series name.

## 0.18.1

- **Movies and series open again.** 0.18.0's adaptive buffer left Media3's LoadControl defaults
  in place. Those throw as soon as ExoPlayer is created, so tapping play on a film or episode
  closed the app. The VOD control now implements the same callbacks DefaultLoadControl does.
  Live TV was already on DefaultLoadControl and is unchanged.

## 0.18.0

- **VOD/series preload (Netflix-XP).** On a series page, the episode that is in progress is warmed
  from its saved position; otherwise the first unfinished episode in season order (not "after the
  highest finished one", so out-of-order viewing still resumes the gap). A finished series is not
  warmed. Movies use the same in-progress vs new rule, with no next-episode step.
- **Next episode.** Crossing 70% of a chapter preloads the next target, after a ranged throughput
  probe against that file's own server. The probe is skipped when the link is slower than the
  bitrate with margin, and the download is cancelled if the active buffer falls under 8s.
- **Adaptive buffer.** Target length follows throughput ÷ bitrate, clamped to 15–50s. Live TV
  keeps the previous pool. A short rebuffer burst opens a circuit breaker and tries the next
  quality/server copy instead of restarting in a loop.
- **Local log.** `vod-session-log.txt` records title, episode, server (credentials stripped),
  throughput and rebuffer count. Overlay-installs over 0.16.1+.

## 0.17.1

- **Focus is purple.** The remote highlight was the same mint as a selected chip, so a focused
  button looked already chosen. Focus is now purple; mint stays for the item that is actually
  selected.
- **A category lists the newest titles first.** Series and movies in a category (Netflix, and the
  rest) sort by release year, then by when the panel added them. Titles with no year sink to the end.
- **Back from a series or movie lands on that poster**, not on the search box.
- **Movies and series stop less often.** 0.17.0 kept only ~18–28s ahead, so a bursty panel drained
  the queue and paused constantly. Playback still starts after ~3s, then holds ~40–50s (not the
  120s queue that drifted lipsync). Live TV is unchanged.

## 0.17.0

- **Movies no longer crash the Stick by also loading Shows.** Opening Películas fetches only
  movies; opening Series fetches only shows. Home shelves scan a bounded sample instead of the
  whole 40k-title table in RAM. Series lists stream in batches like movies.
- **Back returns to where you were.** Starring a title from a category or from Search, then
  pressing Back, restores that category / the search results — not the Live TV home rail.
- **VOD starts faster and stalls less.** 0.16.0–0.16.1 waited 5–8s then hoarded 50–120s as
  “preload”; that spinner-then-stall is gone. Films start at ~2.5s (same as Live) and keep
  ~18–28s ahead. Overlay-installs over 0.16.1+ (same keystore).

## 0.16.2

- **Lipsync on movies/series.** 0.16.0 gave VOD a 120s / 64 MiB queue so bursty panels stalled
  less; on Fire TV that queue lets audio and video drift. VOD now keeps ~30–50s ahead (start at
  5s) and turns HDMI tunneling off so ExoPlayer owns the clock. Live TV numbers are unchanged.
  Overlay-installs over 0.16.1 (same keystore).

## 0.16.1

- **Installs over itself again.** Every GitHub Action signed 0.12–0.16.0 with a *new* debug
  keystore, so Android treated 0.16.0 as a different app and Fire TV said it could not install.
  Releases now sign with `native/android/debug.keystore` in the repo. **If you already have
  0.16.0 or older, uninstall once**, then install 0.16.1; later updates overlay without
  deleting.

## 0.16.0

- **Movies and series stall less.** VOD used the live player's 2.5s start buffer (and a 15s
  minimum — below Media3's own 50s default), so a bursty panel looked like "it keeps pausing".
  Films now wait ~8s before the first frame, keep ~50–120s ahead, rebuild 15s after a hitch, and
  use a 120s HTTP read timeout so a full buffer sitting idle is not killed as a dead stream.
  Live TV is unchanged.

## 0.15.0

- **Fire Stick shows XTREAM, not OpenTV.** 0.12.0 hardcoded “OpenTV” in the nav rail and shipped
  only an adaptive XML icon (the OpenTV TV-set). Fire OS often ignores that XML and keeps the
  old tile. This cut paints a mint-X **PNG** launcher + TV banner, so *Mis apps* cannot keep
  looking like OpenTV after an in-place update.

## 0.14.0

- **In-place updates.** A new build installs over the current one — providers, favourites and
  watch history stay on the Stick. Do not uninstall. The in-app prompt (and Downloader code
  `8417717`) both upgrade in place. Releases are tagged `v0.14.0` so installs still on 0.12.0
  can see the update (the old checker ignored `android-v*` tags). Fire TV uses `ACTION_VIEW`
  to open the system installer.

## 0.13.0

- **XTREAM name and icon.** The launcher, TV banner, nav rail, About, exit dialog and onboarding
  now say XTREAM with a mint X mark. Remaining "OpenTV" in the UI was leftover copy from the
  upstream fork (GPL attribution stays in About and the licence).
- **Movie and series favourites.** Live TV already had a Favourites chip; Movies and Shows now have
  the same chip plus a **★ Favourites** row on the home shelf. Star a title on its detail page and
  it appears there. Catalogue refresh no longer wipes those stars.

## 0.11.8

- **Edit a saved provider.** Settings → Providers now has an **Edit** button on each provider, so you
  can fix a server address, password, MAC or name in place instead of removing and re-adding it —
  your favourites, hidden channels and per-provider settings are kept.
- **Stalker portals: fewer dropped sessions.** A portal that occasionally rejected a call
  mid-session (channels loading only "sometimes") now gets one automatic re-handshake and retry, so
  an intermittent refusal becomes a silent re-auth rather than an empty channel list or a channel
  that won't tune.
- **Player controls stay clear of the system bar off-TV.** On phones and tablets the bottom control
  bar (subtitles, audio, quality, aspect ratio) could be drawn under the navigation bar and cut off;
  it's now inset above it. No change on Android TV.

## 0.11.7

- **Stalker portals: closer to a real box.** Building on v0.11.6, OpenTV now sends the rest of the
  identity a real MAG set-top box presents at login — the auth token in the session cookie (not just
  the header), a hardware-version hash, a timestamp and the box's API signature — and it probes a
  couple more portal paths. Some Ministra/Stalker panels only return the channel list when they see
  all of this, so lines that connected but showed no channels have a better chance of loading. If a
  portal still comes up empty, please open an issue and say which panel software it runs.

## 0.11.6

- **Stalker portals: full set-top-box identity.** OpenTV now authenticates to Stalker/Ministra
  portals the way a real MAG box does — sending the device serial, `device_id`, a signature and a
  metrics blob derived from your MAC, instead of the MAC on its own. Many portals won't hand over
  the channel list or stream links to a box that only presents a MAC, which is why some lines that
  worked in other apps came up empty in OpenTV. This lets those portals authorise OpenTV. If a
  portal still fails, please open an issue and say which one — it helps a lot.

## 0.11.5

- **Add a provider from your phone or laptop.** The "Manage on phone or laptop" web page now has an
  **Add a provider** section — pick Xtream, M3U or Stalker portal, fill it in with a real keyboard,
  then Test and Add. Channels load straight onto the TV, so you never have to type a server address
  or a MAC on the remote again.
- **Fixed the "camera won't scan it?" web address.** The manage screen was printing that link without
  its access token, so typing it into a browser hit a dead "Not found". It now shows the full working
  URL, and the token is short enough to type.


## 0.11.4

The big DVR release. Recordings behave like Sky Q, you can record straight to a NAS, watch a
recording while it's still taping, and the whole interface now speaks 30 languages.

### Recording & DVR

- **Watch a recording while it's still recording.** Start playing something the moment it begins
  taping — OpenTV reads the growing file straight off disk, so it costs **zero extra connections**
  to your provider. On a single-stream account that's the difference between "wait until it's
  finished" and "watch now". Fast-forward and rewind work within whatever's been taped so far.
- **Record straight to a NAS.** Point recordings at a network share over SMB (Settings →
  Recordings → NAS, or set it up from the phone/laptop web manager) so a cheap box isn't boxed in
  by its own storage — and every OpenTV in the house can reach the same recordings.
- **Single-connection auto-switch.** On a one-stream provider, if a recording is due to start on
  another channel, OpenTV moves the screen onto that recording as it begins — with a **30-second
  warning** first and a *Keep watching* button if you'd rather not. No more "why did my live stream
  just cut out?" (Recordings → Recording behaviour → *Auto-switch when recording starts*.)
- **Clash handling with multi-provider fallback.** Book two overlapping recordings and, if more
  than one of your providers carries that channel, OpenTV records each from a **different provider**
  so neither is cut. On a single provider it flags the clash instead.
- **Recording padding.** Start each recording a minute early and run a few minutes past the listed
  end, so a late kick-off or an overrun isn't clipped. Adjustable per side.
- **Series links show the next episode.** A series link now tells you exactly when it next records.
- **Storage readout.** See how much space recordings use and how much is left.

### Live TV

- **Pause & rewind live TV** *(experimental, opt-in).* Holds the last couple of minutes so you can
  pause and jump back. Off by default — it uses more memory.

### Languages

- **30 languages.** The whole interface is translated into Spanish, French, German, Italian,
  Portuguese, Dutch, Polish, Russian, Turkish, Arabic, Simplified Chinese, Japanese, Korean, Hindi,
  Swedish, Danish, Finnish, Norwegian, Czech, Greek, Romanian, Hungarian, Ukrainian, Indonesian,
  Thai, Vietnamese, Bulgarian, Slovak, Croatian and Persian. Settings → Language (each listed in
  its own name), or leave it on *System* to follow your device.

### Fixes & polish

- Smoother watch-while-recording, especially from a NAS: playback now keeps a buffer behind the
  live edge so a network share doesn't stutter at the write head.
- Back never lands you on a stray live channel or drops you out by accident — coming back from a
  recording returns to your recordings, and Back on the home screen asks before it exits.
- Password fields are masked, with a show/hide toggle.
- Recording stability: NAS write timeouts and reconnect handling, so a quiet network doesn't
  silently freeze a capture.

### Notes

- Everything stays on your device — provider logins never leave the box.
- Free and open source (GPL-3.0): https://github.com/opentvproject/opentv


## 0.10.0

- **Movies & Shows, redesigned.** A Plex-style layout with big artwork, cast & director, "more with
  this cast" rows, and cleaned-up titles (no more "NF -" / "(KR)" junk). Optional: add your own free
  TMDB key in Settings → Metadata and OpenTV fills in any posters, backdrops, cast or synopses your
  provider left blank — the key stays on your device.
- **No more stuck "Loading movies & shows".** The movies/series catalogue is cached, so it loads
  instantly on later launches instead of re-downloading every time — and the live preview no longer
  stutters while it loads.
- **Record to a USB / external drive.** Settings → Recordings → USB, pick a folder on a plugged-in
  drive, and recordings write straight there (no storage permission needed) and play back in-app.
- **Recordings screen overhaul.** Scheduled recordings show *when* they'll record and sit in their
  own "Scheduled" section; failed ones have a **Retry**; each is tagged to a profile; and bookings
  re-arm on every launch so a force-stop or app update can't quietly drop them.

## 0.9.0

- **Manage your channels from a phone or laptop.** A new "Manage on phone or laptop" screen in
  Settings shows a QR code and a link — open it on any device on your wifi and you get a proper web
  page to browse, **rename**, hide, favourite and **reorder** channels with a real keyboard and
  mouse. Changes apply to the TV instantly. Local-only: the TV is the server, nothing touches a
  cloud.
- **Recording keeps going when you leave the app or the box sleeps.** OpenTV can now ask Android to
  exempt it from battery optimisation (Settings → Recording → "Recording in the background"), which
  is what keeps recordings running in standby and when you switch away — swiping OpenTV out of
  recents no longer stops a recording either.
- **Rename channels.** Give a channel your own name; it sticks and survives a guide refresh (from
  the web manager for now).
- **Tidier update notes.** The "update available" prompt shows a clean summary of what's new instead
  of build metadata.

## 0.8.0

- **No more endless "Loading channels".** If a provider fails to load or comes back empty (a wrong
  login, a dead server), the guide now shows a clear error with **Retry** and **Provider setup**
  buttons instead of spinning forever.
- **Set up on a phone without the QR dance.** Installing on a phone now shows the login form
  directly so you can type your details in; the QR code is only offered on a TV, where typing is the
  painful part.
- **Paste into the setup fields.** The URL, username and password fields — and the on-screen
  keyboard — now have a **Paste** button, so a copied Xtream line drops straight in.
- **MPEG-TS or HLS, your choice.** Each Xtream provider now has a **Stream format** toggle. If your
  panel only serves `.ts` and channels wouldn't play, switch to MPEG-TS and they will. Defaults to
  HLS, so nothing changes unless you need it.
- **Parental controls scrolls.** The hidden-categories list is reachable to the bottom now, however
  many categories your provider has.
- **A real Channel Manager.** Settings → Channels is now a browsable, two-pane manager: pick a
  category on the left, see its channels on the right, hide or favourite each one — including
  hidden channels so you can bring them back. With more than one provider, a **source filter** keeps
  them separate instead of merged into one list.

## 0.3.0

- **Profiles.** Add local profiles (just a name — no accounts) from the person icon in the top
  menu, and switch between them. Each profile keeps its own resume points and watched state, so
  your half-watched film doesn't show as watched on someone else's profile. Existing resume points
  become the default "Me" profile's — nothing is lost.
- **Continue Watching.** Movies and Shows now open with a "Continue watching" shelf for the active
  profile — pick up your last film or episode where you left off, with a progress bar on each.
- **Local sync (no servers).** Settings → Sync copies your continue-watching between two OpenTV
  devices over your own wifi: one device shares behind a six-digit code, the other receives. It's
  local-only — nothing leaves the house — the household answer to the cloud sync that died with
  Viewella.

- **Proper player controls.** A single control bar slides up from the bottom with play/pause,
  rewind/forward (where the stream allows it), and pickers for **subtitles, audio track, quality
  and aspect ratio**. It hides after a few seconds and any remote button brings it back —
  nothing is ever left painted permanently over the picture.
- **Captions that actually show.** Subtitles are now chosen from the real tracks in the stream
  (and can be turned off), instead of a blind on/off that often left the renderer enabled but
  nothing on screen. Audio-track switching works the same way for multi-language streams.
- **Page through the guide.** Earlier / Now / Later buttons above the guide move the timeline
  forward and back, so you can see what's on later this evening with a remote.
- **Live preview in the guide.** The highlighted channel now plays, muted, inside the preview
  pane. It uses a single player that stops the instant you go full-screen or leave the guide —
  no second decoder — and it can be turned off in Display & playback for older boxes.
- **Channel manager.** Settings → Channels: search for a channel and hide it from the guide (or
  favourite it). Hidden channels drop out of Live TV and search but stay here, greyed, so you can
  bring them back. Hiding covers every quality variant of a channel at once.
- **Parental controls.** Set a 4-digit PIN and mark categories as hidden — they drop out of the
  guide, All channels and search until you unlock them (and with a PIN set, the parental screen
  itself is locked). In Settings → Parental controls.
- **Unified search with an on-screen keyboard.** Search now has its own screen with a d-pad
  keyboard (no more "type on your phone") and covers **channels, movies and shows** together, with
  live results as you type. Reachable from the top menu.
- **Loading indicators for Movies and Shows.** Both now show a spinner while the catalogue is
  syncing instead of a premature "nothing here".
- **Settings and Search in the top menu.** Both now live top-right, next to Live TV / Movies /
  Shows, instead of being buried behind the guide's icons.
- **A single Settings screen.** One Settings hub — Providers (add / remove / re-test sources), TV
  guide, Display & playback, Parental controls, and About (version, a manual update check,
  licence and links).
- **Dark / light / follow-system.** A new appearance setting. TV still defaults to dark; pick
  Dark or Light to force it on any device.
- **Quality picker only when there's a choice.** No more "Quality: Standard" on single-quality
  channels; the picker appears only when a channel actually has multiple qualities.
- New **Display & playback** settings screen (the sliders icon in the guide).

## 0.2.0

- **Guide detail pane** — highlighting a channel now shows its logo, what's on now with
  start/end times and a live progress bar, a synopsis when the guide carries one, and what's
  on next. Press to watch full-screen.
- **Live progress fill** on the current programme in the guide grid, and a focus highlight on
  the highlighted channel.
- **Fix: never asks for your provider again.** A cold launch could briefly decide "first run"
  before your saved sources had loaded and drop you on the setup screen — it now waits for the
  sources to load before deciding what to show.
- **Fix: no second video decoder on the guide**, which was locking up low-end boxes (a
  Chromecast could freeze). The detail pane is logo + guide info; the one decoder lives
  full-screen.

## 0.1.0

First public release.

- Xtream Codes and M3U/M3U8 sources
- Streaming XMLTV guide parsing with incremental, non-destructive sync
- Live TV playback on Media3/ExoPlayer with IPTV-tuned retry behaviour
- Movies and series catalogue
- Favourites, categories, search
- In-app self-update for sideloaded installs
- Single APK for Android TV, Fire TV, phones and tablets

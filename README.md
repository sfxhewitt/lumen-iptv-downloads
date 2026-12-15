# lumen-iptv-downloads
Public downloads of LUMEN IPTV for Android TV and Fire TV. Test builds; no provider credentials included.

## Latest: LUMEN 1.0.361 beta (15 Dec 2026)

**Download:** https://raw.githubusercontent.com/sfxhewitt/lumen-iptv-downloads/main/LUMEN.apk

This link always gets the newest build, so it never needs changing. Install it over your current LUMEN and your channels, favourites and settings are kept.

- Package: com.portallive.tv, version 1.0.361
- SHA-256: `8fe1f7ba251e4244ec14e4689472e22f7179d100b3e9bd8ad0e0d27a3f3a7f18`
- Signed with the same key as the earlier betas, so it updates in place.

### Install with the Downloader app (Fire TV / Android TV)
1. Install **Downloader** by AFTVnews from your TV's app store.
2. Fire TV only: Settings › My Fire TV › Developer options › Install unknown apps, and turn it on for Downloader. If Developer options is missing, go to Settings › My Fire TV › About and press OK on the device name 7 times.
3. Open Downloader, type **is.gd/lumeniptv** in the box (a short link to the address above), then press Go.
4. Choose **Install** when it asks. You can delete the downloaded file afterwards.

### What's new since 1.0.354
- **No sport in Smart Now.** Smart Now now leaves sport out altogether, live or not, because sport has its own page. It picks films, new episodes, what you record and your favourites.
- **Live now is snooker, boxing, MMA and pool.** Sports › Live now shows only live snooker, boxing, MMA (UFC included) and pool. Pool is a sport of its own now, in Settings › Sports too.
- **Fast forward a recording still being made.** Open a programme in Recordings while it's still recording and you can fast forward and rewind through it, up to just behind where the recording has got to.
- **Watch from the start.** Tune to a channel whose programme LUMEN is recording, and a Watch from the start button shows for a few seconds. Press OK to watch the programme from the beginning.

### Also new since 1.0.338
- **Each snooker match with its own channel.** When two matches are on at once, LUMEN checks the latest TV listings for each snooker channel every 15 minutes, so LUMEN Home puts each match's score with the channel really showing it. If it can't tell, Home shows the score without a picture rather than guess. TNT Sports 1 also gets its own listings now.
- **Live pictures that keep going.** LUMEN Home's live picture and multiview pictures reconnect after a dropped connection instead of freezing, and a picture that stands still for 15 seconds starts again by itself.
- **Close apps from Recent apps on Fire TV.** The X under each app in LUMEN Home's recent apps (press Home twice) now really closes it.
- **Spotify on LUMEN Home.** The left panel shows what's playing on the TV's Spotify, with the words in time with the song (LUMEN Home 1.0.167 or later; needs notification access, which Fire TV only allows over ADB).

### Also new since 1.0.318
- **Adverts cut out of copies to Plex.** If you copy recordings to your Plex server, the advert breaks LUMEN finds are now left out of the copy, so it plays straight through in Plex or any other player. Copies already on your server are cut there too, newest first. Settings › Recordings › Adverts › Off leaves them as they are.
- **Two live snooker matches on LUMEN Home.** When two matches are on at once, LUMEN Home 1.0.156 or later shows the second one's live picture and score in its top-right panel. Each match is matched to its channel from the guide, so the score always goes with the right picture. The second picture needs two free streams on your provider.

### Also new since 1.0.309
- **Skip the adverts in recordings.** When a recording finishes, LUMEN finds its advert breaks from the short silences UK channels like ITV, Channel 4 and Channel 5 put between adverts. In a break a Skip adverts button shows, and OK jumps you back to the programme. Settings › Recordings › Adverts can skip them for you instead, or turn it off. Recordings made before this update are checked the first time you play them.
- **Recordings copied to Plex as TV shows.** If you copy recordings to your Plex server, they now go into show and season folders, so a TV Shows library lists them as episodes. Copies made earlier are moved there for you.

### Also new since 1.0.303
- **An anonymous install count.** Once a day LUMEN sends its version and the TV's model with a random number made on the TV, so we can see how many TVs use LUMEN and whether they're up to date. Nothing about you, your provider, your channels or what you watch. Turn it off any time in Settings › About › Count this TV.
- **Search can't crash.** When a guide listed the same programme twice on one channel, searching for it could close LUMEN. Search now leaves out the duplicate.
- **Pictures for kids' channels.** With LUMEN Home's Kids mode on, each children's channel on now shows a picture of the programme that's on, with the channel's logo in the corner.

### Also new since 1.0.245
- **The guide opens at the current time.** The TV Guide always opens at now and keeps up with the clock until you move along it, so you never need to press Now first.
- **5.1 sound in Bluetooth headphones.** Channels with 5.1 sound used to be silent in Bluetooth headphones. While headphones are connected, LUMEN now mixes them down to stereo. HDMI still gets Dolby as before.
- **Steadier sound on live channels.** When a stream drops and reconnects, the sound carries on in one piece instead of blipping, and LUMEN gives a slow stream longer before reconnecting.
- **Live matches on LUMEN Home.** When snooker or a UFC fight is on, LUMEN Home can show the live score with a muted picture from the channel showing it. The picture needs two free streams on your provider.
- **Kids' picks for LUMEN Home.** With LUMEN Home's Kids mode on, LUMEN shares films and shows rated 12 or under and the children's channels on now. Adult, locked and hidden channels never show there.

### Also new since 1.0.239
- **Smart Now starts at the beginning.** Pressing Right from the menu lands on the top pick, and pressing Down goes to the first item of each row, never part-way along it.
- **Smart Now keeps your place.** When Smart Now refreshes its picks while you're browsing, the row you're in stays put, so the next press doesn't jump you back to the menu.

### Also new since 1.0.234
- **Updates in the app.** Install this build the usual way once, and after that you won't need Downloader again: each time you open LUMEN it checks this page, and when there's a newer build it downloads it straight away and your TV asks you to press **Install**. Your channels, favourites and settings are kept. If you're recording, LUMEN asks first. You can also check in Settings › About › Updates.
  - The first time, your TV may ask you to let LUMEN install apps. On Fire TV that's Settings › My Fire TV › Developer options › Install unknown apps › LUMEN. On Android TV it's Settings › Apps › Security & restrictions › Unknown sources › LUMEN (or Settings › Apps › Special app access › Install unknown apps). LUMEN shows you the way and carries on when you come back.

### Also new since 1.0.195
- **Smart Now.** A new screen in the menu that picks what's on right now worth watching: live sport, films, new episodes and more. It learns from what you watch, and leaves out SD channels.
- **Add-ons.** Settings › Add-ons takes any add-on that uses the open Stremio add-on format. Their films and series show in the new Streamio screen. LUMEN comes with none, so only add ones you trust.
- **Torrent streams, off by default.** If an add-on offers torrents, you can switch them on in Settings › Add-ons. LUMEN explains what that means first (your connection shares the file with others while it plays), and it stops sharing and deletes the files when you close the player.
- **Snooker on TV.** The Snooker page and Home's "Snooker on TV" row show one best channel for each showing, never +1 or SD.
- **Smoother menus.** Pressing Right from the menu goes straight into the screen, and Home and Smart Now reopen at the top.

### Also new since 1.0.119
- **Choose your Plex libraries.** Settings › Plex › Plex tab lists all your film and TV libraries. Pick which ones show on the Plex tab, and in what order.
- **New film and series pages.** Titles in On Demand open a Netflix-style page with the trailer playing across the top.
- **Tidier TV guide.** One row per channel, even when your provider lists it several times (HD, FHD or old names).
- **Smoother live TV.** Streams ride out provider drop-outs and reconnect without jumping back and replaying what you've already seen.
- **Safer connection.** If your provider supports HTTPS, LUMEN switches to it by itself. Settings › Providers then shows "Uses HTTPS".
- **Catch-up days.** The guide, search and the OK menu show how many days of catch-up a channel has.
- **Synopsis on OK.** Pressing OK while you watch shows a short description of the programme.
- **Voice search.** Press Speak in Search and say a channel, programme or film.
- **UK channels first.** When a programme is on several channels, LUMEN suggests the UK one.
- **Adult channels hidden.** They no longer show anywhere until they're unlocked with a remote shortcut and your PIN.
- **Snooker keeps working.** When snooker.org is down, results, draws and the calendar come from Wikipedia.
- **SHIELD extras (optional).** Turn on "LUMEN remote buttons" in the TV's Accessibility settings and the Netflix button opens LUMEN. Ask Claude lets you ask questions with the mic button; it needs your own Claude API key (Settings › Ask Claude).

## LUMEN Home
LUMEN's companion home screen (a launcher for Android TV and Fire TV): **https://raw.githubusercontent.com/sfxhewitt/lumen-iptv-downloads/main/LUMEN-Home.apk**

It updates itself the same way as LUMEN: when Home comes to the front it checks `home-version.json` here (at most every 15 minutes), downloads a newer build quietly, and your TV asks you to press **Install**. Allow it once in Install unknown apps, as for LUMEN. Home's Settings › Updates turns automatic updates off, or checks straight away with Check now.

## Older builds
See [Releases](https://github.com/sfxhewitt/lumen-iptv-downloads/releases) for 1.0.119 and 1.0.88.

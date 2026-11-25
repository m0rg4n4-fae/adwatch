# Changelog

## Unreleased (since 0.1.0)

Everything below has been added since the first GitHub release (`c248923`, "adwatch 0.1.0", Oct 8 2026).

### Tidy-ups from the code review (Nov 25)
- **One alert check per look, not two, on the iPhone** (the second check on the same look could never find more than the first).
- **A regular near-miss tap now records its spot too**, so a spot where a picture was tapped twice without ever closing an ad is judged useless sooner; a close right after it is credited to that spot.
- **The "bar moving" log line now says what it counts:** the time since a progress bar first moved ("first moved over 120 s ago"). Behaviour unchanged.

### "Reward in N seconds" pills hold off close taps; a RESUME picture for Google's box on the A16 (Nov 19)
- **New kind of picture: `hold_*.png`.** While one is on screen (Google's "Reward in N seconds" pill, text only: the digits change) adwatch taps no close button (like a running progress bar), for at most 90 s (`pill_max_seconds`; the match bar is `hold_threshold`, 0.95). Before, the pill's own X was tapped during the countdown and opened "Close Ad? You will lose your reward" again and again (Idle Soap on the A16, Nov 19, RAID: Shadow Legends).
- **The "lose your reward" box now has a RESUME picture that matches on a 1080x2340 phone** (`resume_2.png`): the saved one was cut on another screen and scored 0.49 there (0.93 only at twice the size, a scale adwatch doesn't try), so the box stayed up while adwatch kept tapping the X behind it.

### The X-shaped-mark last try skips a spot a close picture already tapped (Nov 19)
- **The last-try shape finder no longer taps an X that a saved close picture has already tapped in this ad** (Idle Soap 20:29: `close_7` had tapped an X that ignored it six times, then the shape finder tapped the same X a seventh time). It is for X's no picture can match.

### The X-shaped-mark last try also covers big bold X's and runs on every phone (Nov 16)
- **The last-try finder for a light X in a top corner (`faint_x`) now tries sizes from 16 up to 88 px**, so a big bold white X on an ad's black bar (an Amazon ad drawn smaller than the screen, Pixel Flow 21:21: the thin-X finder scored 0.52) is found too (0.92), and it runs once **before the first BACK on phones that have one**, not only on the iPhone. On 95 other saved screens the bigger sizes found nothing new.

### A small light X in a top corner gets one last try (iPhone, Nov 16)
- **When nothing else is left (no BACK key), adwatch now taps a small, thick-stroked light "x" in a top corner once** (`faint_x`, off with `"faint_x": false`). It is the ad SDK's translucent close disc (about 50 px, top-left), seen on at least five ads on Nov 16 (Tasty Travels playables, AHEALTH, Perfit, Survey Spin): no saved picture can match it because the scene behind it changes, so those ads were given up on after 1-3 minutes with the X in plain view. The finder skips the status bar and found only real X's on 95 saved screens. Whether tapping it closes those ads is not yet known.

### The countdown ring cap counts all the time the ring ticked (Nov 16)
- **The 60 s cap on a "countdown ring" (`ring_max_seconds`) restarted every time the ring flickered off for one look.** A survey ad's round badge did that (Tile Match 17:10), so adwatch waited 180 s "until the countdown finishes" with the ad's X in plain view. The cap now counts the ring's total ticking time, flickers included.

### A tap just made gets 12 s before ad_max_seconds gives the ad up (Nov 16)
- **An ad with no progress bar was given up on at `ad_max_seconds` counted from its start, even a few seconds after its X first appeared and was tapped.** Tile Match 16:47: a 60 s video ad showed its X at 56 s, the first tap was ignored (the X wasn't active yet) and the ad was given up on 6 s later. A tap made in the last `tap_grace_seconds` (12) now holds that cap off.

### A progress bar that keeps moving for over 2 minutes stops holding the ad (Nov 16)
- **A bar that has been "moving" for longer than `bar_max_seconds` (120 s) is no longer treated as a video's progress.** A video's bar fills within a minute or two; a playable ad's own score bars (Tasty Travels on Tile Match, 16:20) keep changing for as long as the ad runs, so adwatch waited "until it finishes" for 150 s with the ad's small X in plain view. After 120 s it now says so and looks for a close button, the same way the countdown ring is already capped at 60 s.

### The game is restarted when reopening it doesn't take us out of an ad's page (Nov 16)
- **When the ad takes the phone out of the game (a browser page, the App Store) and bringing the game to the front doesn't help, the same place showing again within 15 s now restarts the game at once.** Before, adwatch reopened the game five times (a minute in all on Tile Match, Nov 16 15:20, an ad's in-app browser that sits inside the game) before giving up. Only the iPhone-style "away" pictures are involved.

### The last try on a near-miss close button looks at the spot, not only the picture (Nov 16)
- **A close picture whose near-misses had never closed an ad (tapped 6 times elsewhere, no close) was ruled out for the one last try before giving up, everywhere.** An ad's yellow X that it scored 0.84 on came up four times on Nov 16 and was given up on each time. The last try now asks about that spot: a spot the picture was never tapped in still gets one try; a spot where it was tapped twice without closing does not. The track record is kept per picture and per spot (`decoys.json`, `near`).

### An iOS alert over an ad is dismissed before giving up, even if nothing was tapped yet (Nov 16)
- **On the iPhone, when adwatch is about to give up and an iOS alert ("Update Apple Watch") is covering the ad, it now presses that alert's Dismiss first** and looks again. Before, Dismiss was only pressed after an X had been tapped twice with no effect (Nov 15), so an alert that appeared on an ad with nothing to tap yet got the ad given up on. Only Dismiss is ever pressed.

### A store-prone skip also waits the first 12 s of an ad (Nov 16)
- **The hold on skip buttons that mostly open the store (added Nov 14) only worked once a look had seen the picture move**, so in the first seconds of an ad (before two looks) such a skip was still tapped (Word Search 08:15: `skip_9`, 26 store trips for 1 close, tapped at 9 s). It now also holds for the first 12 s.

### A close button a hair under the bar gets one last try (no BACK key) (Nov 16)
- **On a phone without a BACK key (iPhone), when nothing else is left, adwatch now taps the best close-looking button that scored just under the bar once, before giving up.** Twice on Nov 16 a real X or Close scored 0.83-0.84 (need 0.85) and was seen only twice, one look short of the "same spot 3 looks in a row" rule, so the ad was given up on with its button in plain view. Pictures that never closed an ad are still skipped.

### A picture is saved when adwatch has waited 100 s on a bar or ring (Nov 16)
- **After 100 s of "ad still playing - holding off until it finishes" adwatch now saves one screen** (`long_hold_snapshot` seconds), so an ad whose progress bar never finishes (iPhone, a bar stuck at 9% for 3 minutes) can be looked at afterwards. Nothing else changes.

### The last try before giving up covers skip buttons too (Nov 16)
- **A skip button held back because its look matches one that opened the store is now tried once, as a last resort, when nothing else is left on the ad** (until now only close buttons got that one try). A grey "Next" pill was the only way out of a 123 s app ad and was refused the whole time.

### Taps eaten by a system alert don't count against an ad's X (Nov 15)
- **On the iPhone, when an iOS alert (e.g. "Update Apple Watch") lay over an ad, the taps meant for its X went to the alert and still counted as "the X did nothing".** After adwatch presses Dismiss on such an alert, the X now gets a fresh try before any swipe or give-up.

### A skip button that often opens the store waits until the ad has ended (Nov 14)
- **A skip picture with a record of opening the store more often than closing the ad (4 or more trips beyond its closes) is no longer tapped while the video is still playing.** Short ads end by themselves, and each tap meant a store trip for nothing (five in a row on one game, 3-5 s each). It is tried again 12 s after the picture last moved, or after 45 s (`store_prone_skip_after`) for long ads where it is the only way out (one still look is not enough: a slow screenshot can catch a pause).

### Each look prepares the screen once, not once per picture search (Nov 13, from a code review)
- **adwatch now shrinks the screen and builds its edge and sum images once per look**, not again for each of the 6-10 picture searches a look makes (about 8 ms each). Same scores; looks are a little quicker on every phone.

### A tap that timed out is no longer sent a second time (Nov 13, from a code review)
- **When the phone's fast input shell doesn't answer in time, adwatch no longer repeats the tap through plain adb.** The first tap may well have gone through on a slow phone, so a repeat was a double tap, perhaps on the game after the ad had closed. Two timeouts in a row switch the fast shell off (taps then go through plain adb); a shell that is gone is replaced as before. A fast shell that fails to start no longer leaves its adb process behind.

### Safer when the phone doesn't say which app is in front (Nov 13, from a code review)
- **On a phone that can tell which app is in front (Android), a look where it gave no answer taps nothing**, up to 3 looks in a row, then carries on as before. The ad may have just opened the Play Store or a sign-in page, which a tap meant for the ad would land on. iPhones are unaffected (they can never tell).
- **Samsung's Galaxy Store counts as a store**, like Google Play, not as "another app showing an ad for the game".
- Smaller fixes from the same review: `adb devices` has a 10-second timeout (a hung adb no longer hangs a program that imports adwatch); the screenshot fallback no longer reads an old or another phone's picture; profiles and the starter copy are written whole; an unreadable template is skipped instead of stopping the ad.

### A skip button is never tapped on an ad known to have no way out (Nov 13)
- **When a saved no-way-out picture matches the ad, adwatch no longer taps a skip button on it.** A native ad's round play-and-bar icon looks like a skip button but opens the App Store (an iPhone ad, Frankenmuth; the Packz video's yellow icon is the same). Those ads are now recognised and given up on, not tapped.

### classify(): one look at an ad screen without a phone; no-way-out pictures for phones without BACK (Nov 13)
- **New `classify(screenshot)`**: says what adwatch's saved pictures make of one ad screen (tap here, no way out, the phone's own screen, or wait), for programs that drive their own phone, such as an iPhone bot without adb.
- **New `nobackdead_*.png` pictures: ads with no way out only on a phone without a BACK key.** On Android BACK often closes them (SurveyPop's survey card), so they aren't `deadend_` pictures; on an iPhone nothing does.

### A close button that ignores early taps is retried sooner, and its screens are kept (Nov 13)
- **On a phone with a BACK key, a close button set aside after taps that did nothing gets its next go after 10 seconds instead of 20** (`same_tap_pause` still sets it). Some ads (Facebook's Audience Network, for one) show their X long before it works; a heart ad was closed by the same X 30 seconds after it was set aside.
- **adwatch now saves the screen when it sets such an X aside (`x-ignored-...`) and again when it retries it (`x-retry-...`)**, in `debug/`, so the two looks can be compared: an X that isn't active yet may look slightly different.
- **Fixed: with an X set aside, adwatch's ad loop could take the next look's "nothing to tap" as the ad being gone** and stop while the ad was still up.

### A skip button is tried again even where it often opened the store; fewer slow UI-tree reads (Nov 13)
- **A skip picture in a spot remembered as a store-opener is tried again whenever the screen there looks different from before, however lopsided its record.** Yesterday's rule refused such a spot whatever it looked like; for skip buttons that was too strict: Google's round "skip to end" button was never pressed and an 80-second ad was waited out in full. A wrong skip tap only costs a trip to the store and BACK (and that spot isn't used again on that ad). Close buttons keep the stricter rule.
- **The UI-tree read (a list of the buttons on screen, ~3 s on some phones) backs off on an ad where it keeps finding nothing**: every 6, then 12, 24 and 48 seconds, instead of on nearly every look. Each look is quicker, so adwatch reacts sooner when a button does appear.

### A playing video no longer counts as "nothing happening" for give_up_seconds (Nov 13)
- **`give_up_seconds` now counts from the ad's last movement, including a video that keeps playing without a progress bar.** Before, only a progress bar or countdown counted as movement, so a full-screen video was given up on after `give_up_seconds` while it was still playing (seen at 27 s, with the whole picture changing on every look). `ad_max_seconds` still limits ads that keep moving forever.

### No store-badge trick on a phone without a BACK key (Nov 13)
- **On a phone with no BACK key (an iPhone), adwatch no longer presses an ad's store badge on purpose.** On Android that trick (go to the store, come back with BACK to a finished ad) often frees a stuck ad; without BACK it only leaves for the App Store, whose page may not close. A program can still turn it on with `"max_stuck_taps"`.

### adwatch waits while the phone's picture is out of date (Nov 13)
- **A phone connection may offer `stale()`**: while it says the picture is out of date (an iPhone's screen stream that stopped sending anything), adwatch taps nothing and waits, and the waiting doesn't count towards giving up. Before, a frozen picture made working taps look ignored, and an ad (or the game behind it) could be given up on while the stream was down.

### An iPhone keeps its own list of store-opening spots (Nov 13)
- **Spots where a button opened the store are now remembered separately for iPhones** (keys starting with `ios:` in `decoys.json`). Google's round "skip to end" button had opened the Play Store 7 times on an Android phone, so adwatch refused it everywhere, and on an iPhone several ads whose only way forward was that button were given up on. The iPhone now tries such spots itself and learns its own; Android's list is unchanged.

### iPhone: a close button that didn't respond gets one more go before giving up (Nov 13)
- **On a phone with no BACK key, a close button set aside after taps that did nothing is tried once more before adwatch gives up on the ad.** Some ads (Google's, on the iPhone) ignore their X for the first several seconds; adwatch set it aside after three early taps and gave up before its later retry came round. Seen three times in one morning; twice, the same X closed the ad a few seconds later.

### Always one more look before giving up (Nov 13)
- **Before giving up on an ad, adwatch now always takes one more look, once per ad** (before: only if the screen had changed since the last look). A small X that appears last, like the one on an App Store page that finished loading, hardly changes the whole screen, so the change check missed it and adwatch gave up with the X in plain sight.

### iPhone: the phone's own screens are never tapped (Nov 13)
- **adwatch now recognises the iPhone's own screens (Notification Center, its search) and taps nothing on them**; it brings the game back to the front instead (at most 3 times, then gives up on the ad). Notification Center's round "Clear" button looks like an ad's close button, and adwatch had tapped it once. A picture of the search screen ships in the starter set (`system_*.png`); others, like Notification Center (whose picture shows the phone's own wallpaper), are saved the same way on your phone.

### iPhone: a swipe down closes a sheet over the ad (Nov 13)
- **On a phone with no BACK key, when a close button has been tapped twice without effect, adwatch now swipes down once before giving up.** Apple's App Store page can open as a sheet over an ad, and its X ignores the taps adwatch sends; iOS sheets close with a swipe down. The finger goes down a third of the way down the screen, below the sheet's buttons (like "Get"), so none is pressed.
- **Fixed the same day: the first version swiped from the top edge of the screen on every give-up**, which on an iPhone opens Notification Center; adwatch then tapped its "Clear" button once, taking it for a close button. The swipe now never starts at the top edge, and only follows close-button taps that did nothing.
- **A phone connection may offer `dismiss_alert()`**: adwatch calls it before that swipe, to close a system alert lying over the ad (an iPhone's "Update Apple Watch" box, say).

### Spots that almost always open the store are refused whatever they look like (Nov 12)
- **A remembered store-opening spot that has opened the store at least 4 times more than it has closed an ad is now refused there even when the screen looks different from before.** Some decoys change their look from ad to ad (Google's round skip-to-end disc is drawn dark or light over each ad's own video), so a saved picture of the spot only matched now and then and the decoy kept being tapped. Spots with a mixed record still go by their look.

### Surveys nobody can answer are skipped sooner (Nov 12)
- **When a survey ad's X brings up "Are you sure you want to skip the survey?" and none of the saved answer pictures fits its questions, adwatch now taps Skip (a saved `giveup_*` picture) once the X has been tapped twice**, instead of tapping the X again until the ad is given up on. Before, Skip was only used after an answer picture had been tapped twice. The reward is lost either way; this way the ad ends cleanly instead of with a restart of the game.

### One more look before giving up when the screen has just changed (Nov 12)
- **Before giving up on an ad, adwatch now checks whether the screen changed since its last look, and if so takes one more look (once per ad).** The decision to give up was based on a screenshot that can be several seconds old; a Google Play sheet closing over an ad, or an end card fading in, could reveal a plain X just before adwatch gave up and left it there.

### A last-try tap that opened the store is no longer credited when the ad ends right after (Nov 12)
- **The one last-try tap adwatch gives a remembered store-opening spot is no longer counted as "it closed the ad" when it opened the store again and the ad happened to end on the way back.** Since the Nov 11 change, the mark for that tap was kept after a store trip (so that each ad gets only one last try), and an ad that ended within 15 seconds then credited the spot that had just opened the store. One last try per ad still holds.

### An ad's end card no longer ends the ad early on an iPhone (Nov 12)
- **On a phone that can't say which app is in front (an iPhone), when the program tells adwatch what its game looks like (`in_game`), adwatch no longer guesses that an ad is gone just because nothing is left to tap after its close button.** A video's X often opens an end card (Unity's: black, a white X in a dark box top right) that fades in a moment later; adwatch used to stop on that in-between look and hand the end card back to the program. It now keeps looking until the program's own check says the game is back, and taps the end card's X too. Android phones and programs without `in_game` work as before.

### Programs that use adwatch now learn from closed ads too (Nov 12)
- **When a program hands its ads to adwatch (with the game's screens, `home=`), a closed ad now counts for what adwatch learns.** Such an ad ends as "closed" (or "gone"), and three lessons only counted a plain success: forgiving a remembered store-opening spot whose last-try tap closed the ad, counting a close against an ad picture learned as "no way out" (so ads that sometimes close aren't given up on too soon), and remembering near-miss taps that worked. The plain `adwatch` ad loop already learned them.

### Store-opening buttons remembered by how they look (Nov 11)
- **Still only one last-try tap per ad on remembered store-opening spots** (a first version of the change below let every such spot have its own last try in the same ad, each one a trip to the store).
- **A spot where a saved button once opened the store is now refused only while it looks the same.** adwatch remembers buttons that send you to the store instead of closing the ad. Until now it remembered just *which picture* matched and *roughly where* (a corner), so after AppLovin's "Google Play >>" pill had fooled a skip picture twice, that skip picture was never tapped in that corner again on any ad, not even a real skip button there. adwatch now also keeps a small picture of the spot, and refuses it only while the screen there still looks like that. Spots remembered before this update have no picture yet: skip buttons there are tried once more (and, if they open the store again, remembered with their look from then on); close buttons there stay refused and get their picture the next time their last-try tap opens the store.

### A skip button half hidden by a black band (Nov 10)
- **A grey ">>" circle at the top right whose upper half sinks into the black band above a video** is now in the starter set. The existing ">>" pictures scored just under the bar on it (0.85), so two video ads in a row were waited out for two minutes each and given up on.

### Saved screens: 40 per phone (Nov 5)
- **With several phones, `debug/` now keeps the newest 40 screens per phone (and 120 in all)** instead of 40 overall. A busy phone used to push out another phone's few, rarer screens within hours, before anyone could look at them.

### Give up sooner when there's a quicker way out (Nov 5)
- **New setting `give_up_seconds`** (off by default). When it's set, an ad that sits still with nothing to tap for that many seconds (after the earliest close time) is treated like a finished ad with no way out: BACK, then give up, or straight away on a phone with no BACK key. Before, an ad that didn't look finished waited for `ad_max_seconds`. For scripts that can get out faster another way, like restarting the game.

### A "Close" button for "Close | Open" sheets (Nov 5)
- **The white "Close" pill of the sheet some iPhone ads end on** ("Close" on the left, a blue "Open" on the right) is now a close picture in the starter set. It only ever matches "Close". Before, adwatch had nothing to tap there and gave up.

### One more skip button (Nov 5)
- **A white circle with ">|" (skip to the next part) at the top right of an ad's end card** is now in the starter set. Seen on an iPhone ad with no X: adwatch waited 29 s and gave up.

### Ads on iPhones (Nov 4)
- **adwatch can now handle ads on a phone that can't say which app is in front and has no BACK key**, like an iPhone driven through a script's own connection (`watch_ad(..., device=my_phone)`). A script can pass its own "is this my game?" check (`in_game=`), and adwatch stops the moment it says yes; without one it uses the game's pictures, or stops right after a tap that changes the screen, so it never taps around inside the game. A tap that opens a web page is noticed from a picture of the browser (new picture type: `away_*.png`), blamed like a store-opening tap on Android, and the game is brought back with the connection's `activate()`. If the game was closed by the ad it's opened again. Where Android would press BACK, the ad is given up on straight away. Android phones work exactly as before.

### More skip buttons in the starter set (Nov 4)
- **Six skip buttons added to the pictures that ship with adwatch**, so a fresh install taps them too: a white ">>" on black, two ">>|" fast-forward buttons, a "▶| Next" pill (a "Get paid to play" ad that had no X), and a grey ">>" circle at the top right, which is also found when half of it is cut off by the top of the screen. Before, an installed adwatch sat on those ads until it gave up. Existing users get them automatically on the next start (only new pictures are added; ones you deleted stay deleted).

### Hand adwatch your own connection to the phone (Nov 3)
- **Scripts that import adwatch can lend it their own phone connection:** `watch_ad(..., device=my_phone)` for one ad, or `use_device(my_phone)` for everything. adwatch then takes screenshots, taps, presses keys and opens or closes the game through that object instead of adb. It needs `screenshot()`, `tap()` and `swipe()`; `key()`, `foreground_activity()`, `start_app()`, `stop_app()`, `shell()`, `size` and `serial` are used when there. Without it, nothing changes: adb as before. This is the first step towards iPhones (no adb there): adwatch can already tap an iPhone ad's close button through such a connection and knows the iPhone has no BACK key, but can't yet tell when the game is back.

### "Which app is in front" no longer fooled by a frozen app's old window list (Oct 24)
- **adwatch could believe the Play Store was in front for hours when it wasn't.** Android's window report starts with a saved copy of the windows from the last time an app froze. On a Galaxy Note 9 that copy still showed an invisible Play Store screen, and adwatch read it first: every ad "left the game for the store", BACK did nothing, and it gave up after 5 trips, every 2 minutes for over an hour, while the game was in front all along. adwatch now reads only the live displays (`dumpsys window displays`) and, with several displays, the one whose window has the focus. Phones without that report still use the old one.

### Ads that open another installed app (Oct 22)
- **When an ad opens another app that's installed on the phone, adwatch opens the game again instead of pressing BACK.** An ad for a game you already have opens that game instead of the Play Store. BACK then works inside that game (bringing up its "Do you want to quit?" box, for example) and never gets back to yours; adwatch pressed BACK 5 times per trip and gave up after 5 trips, ~100 s each time. Now, when the app in front is an ordinary app (not a store, a browser or the home screen), adwatch says "the ad opened another app", brings the game back by opening it, and gives up after 2 such trips (`max_app_trips`). Stores and web pages still get BACK as before.

### Watch mode on its own: restart the game when an ad is stuck (Oct 21)
- **`adwatch watch GAME --restart-stuck`** (or `"watch_restart_stuck": true` in a profile) is for leaving watch mode running unattended, e.g. overnight under `keepalive`. When an ad can't be closed, watch mode used to say "close it by hand" and wait, so one stuck ad stalled the game until someone came back. With this flag the game is force-stopped and reopened (like the ad loop does) and watching carries on, at most `max_restarts` (5) times in any hour; past that it leaves the ad for you as before. Off by default, because in watch mode you may be playing.

### Learning which ads have no way out (Oct 20)
- **adwatch now learns ads that can't be closed and gives up on them sooner.** Playables with no close button that ignore BACK (card flips, "Earn gift cards", "open this pack") kept adwatch busy for 60-160 s before it gave up, each time. When it gives up on an ad, adwatch now keeps a tiny picture of how it looked (`dead_looks.json`). Once the same look has been given up on twice, the next ad that looks like it gets one BACK after `no_exit_seconds` (20 s) with nothing to tap and is then given up on (about 40 s in all), saying "this ad looks like one that couldn't be closed on earlier ads". A close button that shows up meanwhile is still tapped, and an ad with that look that does close counts against it. Turn it off with `"learn_dead_ends": false`. A dead-end picture (`grab --deadend`) still gives up at once.

### Progress lines under a video in the middle of the screen (Oct 20)
- **A video's progress line no longer has to be at the top or bottom edge.** Some ads play a phone-sized video in a black frame with a thin coloured line just under the picture, in the middle of the screen. adwatch didn't see it, took the still-looking picture for an ad that had ended, pressed BACK 39 s into a ~50 s video and gave up, losing the reward (Idle Soap ASMR, Galaxy Note 9). It now also looks for such a line: thin, one strong colour from the left edge, a plain track after it and a plain edge beside it, and growing from one look to the next. While it grows, the ad counts as playing.

### Dead-end ads (Oct 19)
- **New picture type for ads with no way out: `grab GAME LABEL --deadend`** (saved as `templates/common/deadend_N.png`). Some playable ads (a "SurveyPop - answer 5 questions" card on Word Search Explorer) have no close button and ignore BACK; adwatch pressed BACK for ~110 s before giving up, every time. When a dead-end picture is seen on 2 looks in a row after the minimum wait, adwatch now says "this ad is a known dead end", saves the screen and gives up on it straight away (the ad loop, or a bot using adwatch, then restarts the game). Works in watch mode too.

### Remembered decoys get a second chance (Oct 19)
- **A close picture remembered as a decoy no longer blocks a real X there for good.** Once a close picture opened the store in a spot on 2 ads, adwatch never tapped it in that spot again, on any ad. That blocked real X's in the top corners, where most of them sit (Idle Soap ASMR: a plain X at the top left ignored, BACK pressed, 88 s). Now, when an ad shows nothing else to tap and adwatch is about to press BACK, it tries such a picture once ("a second chance"). If that closes the ad, the spot is forgiven (`close_ok` in `decoys.json`) and the picture can be tapped there again; if it opens the store, it stays blocked as before.

### Countdown rings that never end (Oct 19)
- **A "countdown ring" no longer holds an ad for minutes.** Something round in a corner that kept changing (not a real timer) was taken for a countdown and kept adwatch from looking for a close button for ~3 minutes (Idle Soap ASMR, Galaxy Note 9). Real countdowns last 5-30 s, so a ring still "ticking" after `ring_max_seconds` (60) is no longer trusted: adwatch says so once, saves the screen to `debug/` ("ring-held") and looks for a close button as usual.

### Ads that hide their picture from screenshots (Oct 19)
- **An ad whose picture is all black is no longer taken for one that has ended.** Some ad videos block screenshots, so adwatch sees a black screen while the ad is still playing on the phone; it took the still black picture for "the ad has ended and shows nothing to tap", pressed BACK and gave up after ~37 s, losing the reward (Idle Soap ASMR on a Galaxy Note 9, 2 of 141 ads). When at least 80% of the screen is black (`hidden_black_fraction`) and no progress bar has been seen moving, adwatch now says "the ad's picture is hidden from screenshots (black) - it may still be playing" and waits the full `ad_max_seconds` before BACK, while still tapping any close button that shows up.

### Several phones at once (Oct 18)
- **adwatch won't touch a phone another program is using.** `run` and `watch` claim their phone while they work, and stop with "the phone ... is in use by ..." if another program has claimed it (another adwatch, or your own bot: see README, "Phones in use by other programs"). Switching to the phone the game is open on skips claimed phones, and the menu marks them "in use" and won't pick one just because it was used last time. (This came from a watch started from the menu on the phone used last time, while another bot was running there.)
- **Runs on different phones no longer overwrite each other's files.** `stats.json`, `decoys.json` and `.adwatch_state.json` are locked while being rewritten, and decoys are merged: a spot one phone learned to avoid is kept (and picked up) by the run on the other phone instead of being wiped by its next save. Programs that import adwatch get the same protection.
- **A plain `control/stop` or `control/restart` now reaches every running adwatch**, not just whichever saw it first. Each run obeys it once, only if it was dropped after that run started, and it is cleared after 10 minutes. `stop-SERIAL` / `restart-SERIAL` still steer one phone. keepalive no longer throws away a plain stop meant for another phone when it starts.
- Screens saved to `debug/` carry the phone label too when several phones are connected.
- **adwatch uses the phone the game is open on.** With several phones connected, `run` and `watch` check that the chosen phone shows the game; if it doesn't but exactly one other phone does, adwatch switches to that one and says so.
- **Watch mode doesn't mistake another app's ad for the game's at start-up.** An ad from another app only counts when the game was in front shortly before.
- **Phone labels in the logs.** With more than one phone connected, each line in `logs/adwatch.log` and `logs/debug.log` starts with the end of that phone's serial (e.g. `[3F9A]`), so runs on different phones can be told apart. `adwatch.log` lines now carry the time as well as the date.
- **Stop or restart one phone's adwatch.** Drop `control/stop-SERIAL` or `control/restart-SERIAL` to steer only the adwatch running on that phone. A plain `control/stop` still works, but with two runs only one of them takes it.

### A phone that drops off adb for a moment (Oct 18)
- **A brief USB disconnect no longer stops adwatch.** When screenshots fail and the phone isn't in adb's device list, adwatch now says "the phone dropped off adb - waiting up to a minute for it", waits for it to come back and carries on. If it doesn't come back within a minute, it stops with the usual "screencap failed" message as before.

### Surveys that can't be answered (Oct 17)
- **A survey ad adwatch can't answer no longer loops for minutes.** Google's "Answer questions to earn a reward" surveys answer their X with "Are you sure you want to skip the survey? - Answer survey / Skip". adwatch tapped "Answer survey" (twice, as before), then kept tapping the X behind the box until it gave up. Once an answer picture has had its two taps on an ad, a **give-up picture** (`giveup_*.png` in `templates/common`, e.g. that box's "Skip") is now tapped: the ad ends without its reward, in seconds. It is logged as "close via giveup_N.png". Surveys adwatch *can* answer still get answered first.

### Ad buttons with cooldown timers (Oct 16)
- **The ad loop can wait for an ad button to be ready.** For games whose ad buttons stay on screen and show a timer while they cool down: save just the part that only shows when the ad is ready (like a "▶ Free" pill), and set `wait_until_ready` on the step (the menu asks "Does the button show a timer..."). The loop then keeps looking for a ready button for that long, saying so once (and every 5 minutes), instead of counting a few seconds without one as a failure and restarting the game.
- **Several ad buttons, whichever is ready.** Saving another ad button now asks whether it's another choice for the same step (`grab --then-ad --alt` on the command line). The step then taps whichever of its buttons is ready, instead of adding a second step that would need both in turn. Buttons that look the same need only one picture: it matches all of them.

### Teaching a game's own screens (Oct 15)
- **`adwatch screens GAME`** (and **Game screens** in the menu) teaches watch mode as many of the game's own screens as you like: put the game on a screen, press Enter, repeat. It also lists them and removes them by number; `--add` saves the current screen without asking. Before, it was one screen at a time with `watch --learn`, and watch mode had to be stopped first.
- **A running watch picks up newly taught screens straight away** (it notices the profile change), so you can teach a screen from a second terminal without stopping it.
- **The game's own screens aren't taken for ads in the first place.** A screen whose name belongs to the game itself (e.g. `com.some.game.ShopActivity`) and doesn't look like an ad (nothing like "Ad", "Reward", "Promo", "Video" in its name) is left alone and logged once, with a hint to save it. Ad networks' screens have their own names, so they aren't affected. Turn it off with `"own_screens_are_game": false`.

### Reward ads in watch mode, badge pressed once it settles (Oct 13)
- **Other ad networks' "you'll lose your reward" boxes are recognised.** A Mintegral reward ad answers its X with "Confirm to close? You will not be rewarded after closing the window - Close it / Continue"; adwatch didn't know that wording and kept tapping the X behind the box every 4 seconds for 4 minutes. It now taps Continue, and if the ad shows how long is left ("71s left to be rewarded") waits that long before trying the X again.
- **A place that has been tapped 3 times (by any saved close picture) with the ad still there is set aside** for that ad, so the other ways out (the screen tree, the badge, BACK) get a go. It gets another go after 20 seconds (`same_tap_pause`; some X's only start responding a while after they appear) and after a "lose your reward" box has been answered. Change the number with `same_tap_limit`.
- **A stuck screenshot is given up on after 10 seconds** (20 for PNG) instead of adb's usual 30. One raw screenshot hung for the full 30 s in the middle of an ad; normally they take under a second, even at 2960x1440.
- **Samsung's touch lock is noticed and taken off.** Game Booster's "Drag Lock icon to unlock" screen switched itself on twice during a run (on a Galaxy Note 9). It dims the screen and swallows every tap, so ads that had a perfectly good Skip button were given up on. adwatch now looks for it every 10 seconds during an ad, before pressing BACK or giving up, and once a minute in watch mode, and unlocks it with a slow drag of the lock icon (a quick drag doesn't count). Turn it off with `"unlock_touch_lock": false`. It seems to come on after about 3 minutes without a touch, which long ads give it, so adwatch also sends a harmless key (WAKEUP, which does nothing while the screen is on) once a minute without a touch, during an ad and in watch mode whenever the game is in front - also after an ad has been given up on, when the phone once sat untouched for hours and dozed off (`keep_touch_alive_seconds`, 0 to turn off). Nothing is sent while another app is in front.
- **Watch mode leaves a reward ad alone while its video plays.** Once a game has shown Google's "Close ad? You will lose your reward" box, its profile gets `"reward_ads": true`, and watch mode then holds off close taps while a progress bar is running (until it is 95% done, `reward_bar_close_fraction`), as the ad loop already did. A Power Spin Quest ad lost 30 seconds to the box this way. Games with ordinary pop-up ads still have them closed as early as possible.
- **Screen-tree positions are corrected after a resolution change.** With the phone switched to a different resolution, the screen tree can still be in the old size (a 2220x1080 tree on a 2960x1440 screen), so a "Close" found there was tapped a quarter of the screen short of the real X. Its positions are now scaled to the screenshot whenever the two differ by one factor.
- **A badge that opens up on the first touch is tapped while it's open.** The round "▶|" Google Play badge turns into the full "Google Play" pill when touched and shrinks back a few seconds later; adwatch used to look again only after 9 seconds, missing it. It now looks again about a second after pressing (for this badge or any other), waits for it to finish opening out, and taps what is showing.
- **The store badge is pressed once it has settled.** Right after the wake press, AppLovin's badge first shows as a round "▶|" icon that doesn't respond, then opens out into the "Google Play" pill, which does. The first press was wasted every time. adwatch now keeps looking (every `badge_settle_seconds`, 0.5, up to 4 times, across all badge pictures) until the same badge sits in the same place twice, and presses that.

### Faster from another program, steadier screenshots (Oct 13)
- **Programs that import adwatch can lend it a faster way to the phone.** `CAPTURE_HOOK` (returns a screenshot) and `INPUT_HOOK` (does a tap or swipe) are used first when set, with adb as the fallback. The Idle Miner bot lends its uiautomator2 connection: screenshots went from 1.3-2.9 s to about 0.26 s and taps from 1.2 s to 0.2 s, so an ad is noticed as finished several seconds sooner.
- **One unreadable raw screenshot no longer switches adwatch to PNG for good.** That shot is taken as PNG; only 3 unreadable ones in a row make the switch.
- **Raw screenshots are preferred** unless PNG is clearly faster at start-up. PNG's time depends on what is on screen (busy ad frames took up to 3 s on a Galaxy Note 9 that timed PNG at 0.8 s at start), raw's does not.
- **Surveys:** the screen is saved to `debug/` the first time an ad's answer button is tapped (to teach a better way out later), and the same answer picture is tapped at most twice per ad. A survey whose X opened a "leave?" box had adwatch tapping "Answer survey" and the X in a circle.

### Thin X on app-install cards (Oct 12)
- **Ads whose only way out is a thin white X drawn straight on the picture** are now closed. An app-install card ("MiniReels": a big picture, "Price FREE", "Install") got stuck three times in one evening: its X has no button behind it, sits over whatever the picture shows, and no saved close picture could match it. adwatch now looks for that X shape among the pure-white pixels in the top corners when no close picture matches. It found the X on every saved screen that had one (MiniReels, McDonald's, Chime, TikTok) and nothing on 191 others. If tapping it opens the store, that spot is remembered as a decoy like any close picture. Turn it off with `"thin_x": false` in a game's profile.

### Supervised run fixes (Oct 10)
- **No more waiting out the minimum after a video has visibly finished.** When an ad's progress bar runs to the end, its X is tapped after `bar_done_min_seconds` (8) instead of the game's full minimum (30 s for Power Spin Quest after a reward ad). A TikTok ad sat with its X showing for 19 seconds. If a reward ad still objects, its "lose your reward" box gets RESUME as before.
- **More pictures ship with adwatch** (`adwatch/starter/`): 11 more close buttons (plain X's and the blue "CLOSE"), 5 Google Play badges (including the faint grey pill and the round "▶|" one), Google's "Reward granted ✕" and a "▶▶|" skip button. They were picked by their record in real runs, and none have the ad's own background baked in.
- **Other phones:** a new test replays real ad screenshots resized to 720p (budget phones such as a Moto G or TCL) and 1440p, and checks adwatch finds the same buttons in the same places. Two stale tests were fixed too (they had stopped matching how adwatch reads the phone).
- **A progress bar that vanishes part-way** no longer lets the ad loop start tapping close buttons 4 seconds later: while the last bar seen was below `bar_close_fraction`, it holds off for up to `bar_stall_seconds` (15). A reward ad got a "Close ad? You will lose your reward" this way.
- **The way to the ad button can take several taps.** `open_templates` can list a route, such as a menu button and then an item in that menu. When the ad button isn't showing, adwatch taps the furthest step along that it can see, so a menu that's already open isn't closed again. `open_wait_seconds` gives a loading screen time to finish.
- **Ads the game shows by itself** (when it starts, between screens) while the ad loop is looking for the ad button are now dealt with first, instead of the button search failing.
- **No more BACK on the game's own screen when recovering.** In Power Spin Quest, BACK there brings up "Leave the game? Are you sure?". adwatch now goes straight to restarting the game instead.
- **A "close" picture that sits on the store badge** (the same play-and-bar symbol) now counts as a badge press when it opens the store: it's the way out, so it isn't marked as a decoy and the ad gets no breather.
- Progress bars along the **top** of the screen are now noticed too (Google's AdMob end screens show a yellow one there and only show their X when it fills). adwatch used to think those ads had ended and press BACK. Each edge is tracked on its own, so a still coloured strip at one edge can't hide a moving bar at the other.
- adwatch keeps a track record of "nearly matching" close pictures (in `decoys.json`). A picture whose near-matches have been tapped 6 times without the ad ever closing is no longer tapped on a near-match (a full match still counts). The ">>" arrow had been tapped 20 times for nothing. Change the number with `near_miss_tries`.
- The note that the wake press is being skipped on a kind of ad is shown once per run instead of on every ad.
- When a press on the store badge does nothing, the second try is a plain quick tap instead of a longer press (the MISTPLAY ad's "Google Play" pill ignored held presses but works with a finger tap). If that does nothing either, the screen is saved to `debug/`.
- The wake press is only tried 3 times on an ad where no badge has shown up (it used to be up to 15). On ads without a fading badge it was pressing the ad itself, which opened the store. Change it with `wake_tries_without_badge`.
- adwatch remembers how the wake press does on each kind of ad (by its screen name, in `decoys.json`). Where it has opened the store twice and never brought the badge up (Google's AdMob video ads, where any touch is a click on the ad), it isn't used at all.
- When a tap opens the store, the screen it was made on is saved to `debug/` with the spot circled, so the culprit can be found.

### Ads you leave through the Play Store (Oct 10)
- Pressing the store badge often opens the Play Store as a sheet *over* the ad, and Android still reports the ad as the screen in front. adwatch used to think the press hadn't worked and press again, inside the store sheet. It then took the store's own "Close sheet" for an ad button and called it a decoy. Now:
  - It waits up to 5 seconds for the store.
  - It checks the phone's screen tree for a store sheet and backs out of it with BACK, counting that as the badge's intended trip.
  - It only presses again if the badge is still showing and the ad is still in front.
- Buttons belonging to the Play Store (or Galaxy Store) are never taken for ad buttons.
- A store trip within 20 seconds of a badge press counts as the badge's trip, even if the store was slow to open. It isn't blamed on anything and gets no breather.
- After any other store trip (for example the wake press opening the store), a badge that's now showing is pressed straight away instead of after `stuck_seconds`. A trip caused by the wake press gets no breather.
- Near-miss counts start over after a store trip.

### "Close Ad? You will lose your reward" (Oct 10)
- When the ad's X is tapped too early, Google shows this box. adwatch now taps **Resume**, never Close, and leaves the ad alone for `reward_wait_seconds` (30). It also raises that game's earliest close time (`passive_min_seconds` in watch mode, `ad_min_seconds` in the ad loop) to 30 in its profile, so it doesn't happen again.
- The box is read from the phone's screen tree, or recognised by a picture of its Resume button, which ships in the starter set.
- A title like "Close Ad?" no longer counts as a close button (it used to get tapped, doing nothing). Neither does any label that is a question or a sentence.
- A near-miss that was tapped and didn't close the ad isn't tapped again in that spot.

### Keep the computer awake (Oct 10)
- `run`, `watch` and `keepalive` stop the computer from sleeping while they run: a `systemd-inhibit` lock (sleep and idle) on Linux, `caffeinate` on macOS, a power request on Windows. The screen can still turn off.
- On by default. Switch it off under **Settings → Keep this computer awake while running** (applies to all games), or per run with `--no-keep-awake`. `--keep-awake` turns it on for one run.
- The lock goes away by itself the moment adwatch exits, even after a crash or a kill. Under `keepalive` one lock covers the restarts and the wait for a fix.
- If the system refuses the lock, adwatch says why and runs anyway.

### Game pop-ups (Oct 9)
- **"Misc buttons"**: the game's own pop-ups (a level-up OK, a daily reward...) can be saved per game with what to do about each one: tap it, tap beside it, swipe it up/down/left/right, or press Back. Save them with **Teach it buttons → Game pop-up** or `grab GAME NAME --misc --action ...`, and remove them with **Forget a game pop-up**.
- They're dealt with before each ad, whenever one hides the ad button, when one shows up right after an ad (which also counts as the game being back), while recovering from a failed step, and every `misc_check_seconds` (5) in watch mode. At most `misc_max_per_minute` (8) a minute.
- A game with none saved takes no extra screenshots.

### Ad handling rework (Oct 9)
Worked out from 16 ads that beat adwatch on Oct 9 and logs from a bot that uses adwatch as a library.
- **Landscape ads are matched at the right size.** The screen used to be shrunk by its long side, so in landscape every saved picture was 2.2x too big to fit. Pictures saved from a landscape screen had the opposite problem: they were shrunk to a few pixels, which is why the dark ringed X's (`close_27`, `close_30`, `close_32`) "matched" random dark spots mid-video and opened the store.
- **Close buttons are looked for near the screen's edges, and at a few sizes.** A match away from the edges must score 0.96. When nothing matches at the saved size, the closest pictures are tried 0.8x to 1.25x.
- **Near-misses are tapped.** A picture that scores at least 0.80, in the same spot on 3 looks in a row, on a screen that isn't playing, is tapped. The puzzle ad's "Reward granted X" sat at 0.84 for over a minute. This also works for faded store badges.
- **Decoys are blamed by spot.** A picture that opens the store is skipped in that spot only, not everywhere. Spots that did it in two ads are remembered in `decoys.json` across runs.
- **Skip buttons** (`skip_*.png`): Skip, >> and "Reward granted X" buttons are tapped about 2 seconds in, even while the ad is still playing. They can be saved with `grab --skip`, `k` while paused, or **Teach it buttons → Skip button**. Your `close_34`, `close_40`, `close_42` and `close_43` were copied as `skip_1` to `skip_4`, and `tidy` removes the old copies.
- **One "is it still playing?" decision** replaces the overlapping checks:
  - It is playing while a progress bar grows or a countdown ring in a corner ticks. The countdown ring is newly detected.
  - It has ended when the bar stopped, when a video stopped changing, or when the picture never moved at all (playables, surveys, end cards).
  - Small animations (a pointing hand, a pulsing button) don't count as a video still playing.
  - Close buttons are no longer held back just because something on screen moves.
- **Faster give-up on ads with no way out.** An ad that has ended and shows nothing to tap gets Back after 20 seconds (`no_exit_seconds`) and is given up on after 2 Back presses. That takes about 60 seconds instead of about 105, and the ad loop then restarts the game.
- **The store badge is remembered.** It is watched for from the start. If it has faded by the time it's needed, its old spot is pressed, after the wake press when one is set.
- **The game counts as back when the screen matches the game's screen from before the ad**, even if none of its saved pictures show.
- **Android's "Reward granted" label** counts as a close button, and its X is pressed.
- **The "which screen is in front" check** goes through the open fast shell, about half the time of a new adb call.
- **Ad statistics**: ads watched (and given up) per game, per phone and in total, with today's count and time spent, in `stats.json`. See them with `adwatch stats` or **Ad stats** in the menu. A run ends with the game's all-time count. Ads watched by other scripts that use adwatch as a library are counted too.

### New
- **Unattended runs.** `adwatch keepalive run GAME ...` (or `keepalive watch ...`) restarts adwatch after a crash. If it stops because of repeated problems, it waits up to `--wait-hours` (default 4) for a fix: drop a file called `restart` in `control/` to start it again, or `stop` to end it.
  - Everything goes to `logs/adwatch.log`, including crash tracebacks.
  - The screen is saved to `debug/` whenever something goes wrong.
  - adwatch exits with code 2 when it stops on repeated failures.
- **Detailed debug log.** `logs/debug.log` is always written. It records screen-grab and matching times, every score, tap and key, and why each decision was made, starting with a session header for each run. It rotates at 5 MB. Add `-v` to print it live.
- **Video feed.** `--feed /dev/video9` reads the phone's screen from a scrcpy v4l2loopback virtual webcam in a few milliseconds instead of about half a second. If the feed can't be opened or stops, adwatch goes back to adb screenshots by itself.
- **Pop-ups over ads.** Teach it an ad pop-up (`grab --popup`, `p` while paused, or the menu), such as an "Install" bubble, and adwatch taps beside it whenever it shows up. `dismiss_tap` can fix that spot.
- **`adwatch tidy [--yes]`.** Removes duplicate pictures, template folders no game uses, and old debug screenshots. It asks before deleting.
- **Game restart when stuck.** When the ad loop gives up on an ad, or can't get back to the game, it force-stops the game, reopens it and carries on, up to `max_restarts` times per run.
- **Meta ads.** Facebook Audience Network ads run inside the Facebook app. They are now recognised as ads and closed in both modes.

### Smarter ad handling
- **Store-trip blame.** Every trip to the Play Store is blamed on the tap that caused it: a wake press, a labelled button, a close picture, a pop-up tap or a store badge. That tap isn't used again on that ad.
  - Close pictures that send you to the store, like Match Factory's fake "Skip Video", are remembered as decoys.
- **Back-off.** After each store trip the ad gets a breather: 10 seconds per trip so far, up to 40.
- **Giving up.** adwatch gives up on an ad after `max_store_trips` (5) trips or `ad_hard_max_seconds` (240) seconds, instead of looping forever.
- **Progress bars.** While a progress bar along the bottom of the ad is still moving, nothing risky is tried.
- **Wake presses register more reliably.**
  - Points too close to the top or bottom edge, which Android swallows, are moved inside the safe area.
  - The press is held for 120 ms (`press_ms`).
  - After a press, adwatch keeps checking for the store badge for 4 seconds.
  - Up to 15 wake presses per ad.
- **Store badges.**
  - They have their own match strictness, `stuck_threshold` (0.8, or `threshold` if that is lower).
  - If a press on "Open Store" or a similar badge doesn't register, it is pressed again.
- **Labelled buttons.** Android's own "Close"/"Skip" buttons are read from the UI tree at most every 6 seconds (`ui_check_seconds`), and the same one isn't tapped more than twice.

### Faster
- **Matching is about 10× faster.** Pictures are compared at a fixed working size, searched at half resolution first and then refined. Blank areas are skipped, and the most recently matched pictures are tried first.
- **Duplicates are skipped.** Identical template pictures are only matched once, and the starter set no longer copies in pictures you already have.
- **Raw screenshots.** `--screen raw|png|auto` picks the adb screenshot format. `auto`, the default, times both once and uses the faster one.
- **Fast taps.** Taps go through one long-lived adb shell (`cmd input` on Android 11+) instead of a new adb command each time. `--no-fast-taps` switches back.

### Fixed
- Plain black or flat areas of the screen no longer "match" a saved picture.
- A failed UI-tree read no longer reuses the previous screen's buttons.
- A failed screenshot while writing the log no longer stops the run.

### Settings for scripts that use adwatch as a library
Mostly for other programs that call `watch_ad` themselves. All of them except the chooser fix are off unless a profile turns them on:
- **"Open with" chooser.** When an ad's store link brings up Android's "Open with" sheet on a phone with more than one store, it now counts as leaving the game.
- **`bar_close_fraction`** (0.75). In the ad loop, close pictures and labelled buttons aren't tapped until a moving progress bar has passed this point.
- **`still_before_close`** (3 seconds). Now only used to decide that a video has ended. It no longer holds back close buttons, and `still_give_up_seconds` is no longer used.
- **`finished_min_seconds`** (off). An ad that is seen to have ended can be closed before `ad_min_seconds`.
- **`answer_templates`** and common pictures named `answer_*.png`**, with `max_answer_taps` (12). Survey-style ads get their answer and Done buttons tapped before any close button.
- **`skip_templates`.** Close pictures listed here are real skip buttons, usable while the ad is still playing.

### New settings
| Key | Default | Meaning |
|---|---|---|
| `max_store_trips` | 5 | give up on an ad after this many store trips |
| `ad_hard_max_seconds` | 240 | give up on an ad after this long |
| `restart_game_when_stuck` | true | ad loop: reopen the game after giving up on an ad |
| `max_restarts` | 5 | ad loop: most game restarts per run |
| `restart_wait_seconds` | 15 | how long the game gets to load after a restart |
| `stuck_threshold` | 0.8 or `threshold`, whichever is lower | match strictness for store badges |
| `press_ms` | 120 | how long a wake press is held |
| `ui_check_seconds` | 6 | how often the UI tree is read for labelled buttons |
| `popup_templates`, `dismiss_tap` | | ad pop-ups to tap away, and where to tap |
| `bar_close_fraction` | 0.75 | see above |
| `still_before_close` | 3 | seconds without video motion that mean an ad has ended |
| `no_exit_seconds` | 20 | an ad that has ended and shows nothing to tap gets Back after this long |
| `skip_after_seconds` | 2 | skip buttons are tapped from this many seconds in |
| `misc_buttons` | | the game's own pop-ups and what to do with each (set by `grab --misc`) |
| `misc_check_seconds`, `misc_max_per_minute` | 5, 8 | watch mode: how often to check for them; most dealt with a minute |
| `near_miss_looks` | 3 | looks in a row a near-miss must sit in the same spot before it is tapped |
| `finished_min_seconds` | | see above |
| `answer_templates`, `max_answer_taps` | , 12 | see above |
| `skip_templates` | | see above |

### New commands and flags
- Commands: `keepalive`, `tidy`, `stats`.
- Global flags: `-v`, `--feed DEVICE`, `--screen raw|png|auto`, `--no-fast-taps`, `--keep-awake` / `--no-keep-awake`.
- `grab --popup`, `grab --skip`, `grab --misc --action`, `tidy --yes`, `keepalive --wait-hours`.
- `.gitignore` now leaves out `logs/` and `control/`.

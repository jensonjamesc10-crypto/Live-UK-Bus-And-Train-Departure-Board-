Changelog

Here's everything new and fixed in UK Platform LED Departure Board across each update.

v1.17 (21 Dec 2026)

What's New
• Stations Added for Every Line: Added full station lists and live TfL stop codes for every single line in the picker—including Victoria, Central, Jubilee, Northern, District, Bakerloo, London Overground, DLR, Chiltern Railways, and the Metropolitan line's Amersham & Chalfont branches.
• Cleaner Arrival Progress Bar: Added a dark cutout behind APPROACH % and REWINDING so the progress text is crisp and never overlaps the green or red LED bars.
Fixes
• Proper Load Error & Retry Popups: Fixed a bug where failed station loads got skipped silently—now if a station fails to load, you get a clear error message with a one-click option to retry or pick a different station.
• London Overground & DLR Routing: Fixed TfL filtering for Overground and DLR stops, plus clean switching between Metropolitan line and Chiltern Railways at Amersham and Harrow-on-the-Hill.

v1.16 (20 Dec 2026)

What's New
• Live Arrival & Delay Rewind LED Bar: Added a dot-matrix progress bar right across the board that fills up in green as your train or bus gets closer to the platform (APPROACH % → ARRIVING AT PLATFORM).
• Visual Delay Rewind: If your train or bus gets pushed back by a delay, the progress bar turns red and physically animates backward (REWINDING -Xm DELAY) to show how much time was added before resuming its approach.

v1.15 (20 Dec 2026)

What's New
• Platform & Bus Stop Filter (🛤️ Plat): Added a button to the dock so you can filter departures down to just one platform (like Platform 1 or Platform 2) or a specific bus stop letter, instead of seeing every direction mixed together.
• Any UK Rail Station or Bus Stop: You can now type any 3-letter National Rail code (like PAD, EUS, or MAN) or any 5-digit TfL bus stop code straight into the station picker and save it to your favorites.
• Train Crowding & Disruption Chime: Shows how busy a train is when that info is available, and plays a 3-tone chime if a new delay or disruption pops up on your line.

v1.13 (19 Dec 2026)

What's New
• Full Calling Points Both Ways: Tube stations now call out every stop in both directions on the Metropolitan and Piccadilly lines (for example, Harrow-on-the-Hill to Aldgate, or Baker Street back to Uxbridge).
• Cleaner Station Lists: Swapped out generic "Terminates at" text so it always clearly says "Calling at:".
Fixes
• Fixed blank destinations on local or reversing Tube trains by falling back to TfL's towards info.
• Fixed the in-app updater so it hands off cleanly to Updater.exe and doesn't get confused by extra dots in version tags.

v1.12 (19 Dec 2026)

What's New
• Glowing Auto-Hide Dock: Added a floating control bar at the bottom with a glowing border that slides up when you move your mouse near it and tucks away when you don't need it.
• Live Countdowns & Train Lengths: Shows exact minutes until departure (In 4 min / Due) alongside carriage counts like 8-car on National Rail trains.
• Station Chimes & Mute Toggle: Pick between National Rail Two-Tone, TfL Bing-Bong, Elizabeth Line 3-Tone, or London Bus Bell, plus a quick Mute button (M key).
• "Leave Now" Commuter Alert: Set how many minutes it takes you to walk to the station or bus stop in Settings, and the board will flash and warn you right when it's time to head out.
• LED Themes & Night Mode: Switch between British Rail Amber, TfL White & Orange, and Signal Green, with automatic dimming between 10 PM and 6 AM.
• Instant Startup & Hotkeys: Option to skip the station popup on launch, plus keyboard shortcuts (Space to announce, R to refresh, M to mute, F11 for full-screen).
Fixes
• Fixed remote command polling so live control.json announcements and remote updates trigger properly.

v1.11 (19 Dec 2026)

What's New
• "Stand Back" Arrival Alert: Flashes *** STAND BACK - TRAIN APPROACHING *** in red and plays an arrival announcement when your train or bus hits Due.
• Saved Favorites (⭐ Favs): Save your go-to stations and bus stops and switch between them in one click.
• Delay & Cancellation Alerts: Flashes red and plays a British Rail apology announcement whenever a train gets delayed or cancelled.
• Full-Screen Mode (F11): Expands the LED board edge-to-edge on your screen (Esc to exit).

v1.10 (19 Dec 2026)

What's New
• Windows Installer & Auto-Updater: Added a proper Windows setup wizard (UK_Train_Board_Setup.exe), a Start Menu Check for Updates shortcut, and a one-click 🔄 Update button inside the app.
• Remote Announcements: Added control.json support so you can push live messages or update triggers from GitHub.

v1.00 (Initial Release)

What's New
• Built the 3-row dot-matrix LED departure board with scrolling calling points and a live digital clock.
• Added live departures for London Underground, the Elizabeth line, London Buses (Uxbridge & West Drayton), and UK National Rail.
• Added the live corridor radar map, customer update ticker, system tray mode, and British neural voice announcements.

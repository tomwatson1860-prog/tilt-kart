# Tommio Kart

Website: https://tomwatson1860-prog.github.io/tilt-kart/

A kart racing game where the computer is the screen and a phone is the steering wheel. It is an original,
home-made game and is not affiliated with Nintendo or Mario Kart.

The site asks for an access code. The game (its code and its race track) is stored in `index.html` and
`controller.html` in encrypted form (AES-256-GCM, with the key derived from the access code) and is decrypted
in the visitor's browser, so this repository holds no readable copy of it. Ask the owner for the code.

## Play

1. Open the website on a computer and enter the access code. A loading screen (the Neon Phantom in the showroom)
   covers the few seconds the game takes to build.
2. Scan the QR code with a phone and tap **Start** (allow motion access if asked). The QR
   link carries the access code, so the phone does not ask for it.
3. The Home screen comes first. Pick your kart (14 to choose from, including the Freedom Fastback, an American V8 sports car, and Tom's Tundra, a full-size crew-cab pickup built at its real proportions from the owner's own photos) and a track (Random, the default, for a different
   one every race, or Skyland Sprint, Inferno Keep, Aurora Glacier, Harvey Hectacre, Kremlin Crash, Baghdad Bazaar,
   Europa Eruption, Tokyo Midnight, Tokyo Sunset, Skyhive Prime, Cloudbreak Cove) on the phone's menu, or with the mouse or arrow keys on the computer. The track list shows four
   tracks at a time and scrolls to the rest. The kart you are choosing turns on a stand in
   the middle of the screen (and in the online room), with the chosen track behind it.
   Press START (Enter on the keyboard) to race. Your picks are remembered on that computer. SETTINGS (under the
   track list, key O) has music on/off, Realistic graphics on/off (on for computers, off for phones; tracks with a
   realistic look: Kremlin Crash, Baghdad Bazaar, Europa Eruption, Tokyo Midnight and Tokyo Sunset) and the keyboard keys. SHOWROOM (key G) shows the karts on a turntable in
   the Tommio Kart garage.
4. Hold the phone sideways. Tilt to steer, right thumb = **GAS**, left thumb = **DRIFT** (top) and **ITEM**
   (bottom). The big middle button starts a race, then pauses and resumes it (P on the keyboard does the same).
5. Two players: a second phone scans the same QR code and joins as Player 2, picking their own kart on the
   Home screen (Player 1 picks the track). The screen splits top / bottom,
   each half following one player's kart with its own items, place and lap (the four computer drivers still race).
   Either phone can start or pause. If a phone drops mid-race the race pauses; if Player 2's phone stays away
   for 15 seconds its kart goes back to a computer driver. The results show both players and who won the duel.
6. After a race: RACE AGAIN (the phone's middle button, Enter) runs the same track again (or a new one on
   Random); HOME (on the phone, or H) goes back to the Home screen.
7. Leaderboard: after a race, each player who finished is asked for a name (on their phone, or in the box on
   the computer; Skip is fine). The time goes on a shared online leaderboard for that track, and the results show
   the track's top 10 with your new time highlighted and your overall rank. The Home screen shows the top 5 for the
   chosen track. Each month the board is wiped: every track keeps only its fastest time, as a gold
   🏆 HALL OF FAME row with the name removed. Whoever beats it shows on top under their own name, but only
   until the next monthly reset, when their name is wiped too.

- Eleven tracks, chosen on the Home screen (or Random: a different one each race, never the same twice in a row):
  Skyland Sprint, Inferno Keep, Aurora Glacier, Harvey Hectacre, Kremlin Crash, Baghdad Bazaar, Europa Eruption,
  Tokyo Midnight, Tokyo Sunset, Skyhive Prime and Cloudbreak Cove. Scenery for the first three comes from each track's map file; the rest are built
  in the game's code. Each has
  its own road layout and landmark.
- Baghdad Bazaar: a lap past the city's landmarks (Tahrir Square, the covered souk, the golden domes, the Baghdad
  Tower, the crossed swords of the Victory Arch, two bridges over the Tigris). The race starts at sunset and ends in
  the dark. Once a race a sandstorm takes the view away. Handcarts cross the souk and crates spill. From lap two the
  second bridge's span lifts and the way over is a signed side road across three moored barges. Flying carpets appear
  at random and carry a kart over the next bend. A tanker leaves an oil slick each lap. Every 35 seconds fighter jets
  meet overhead; sometimes one comes down beside the road. Fireworks on the last lap.
- Europa Eruption: Jupiter's ice moon, with low gravity all the way round. Geysers in the road throw a kart high
  (you steer it down). The road dives through a long glass tunnel under the ice, dark at the bottom and lit by
  glowing plants and creatures, and a shaft fires you back out. A drifting ice raft bridges a fissure (a signed
  detour with boost strips goes round), the ice cracks into a ramp on lap two and a fissure on lap three, spires fall
  in ice quakes, meteors leave craters, an eclipse darkens a minute of the race, and something large leaps over the
  bridge.
- Kremlin Crash (shown in Cyrillic letters): a lap round a red-walled fortress on a river. Along the embankment, up
  onto a bridge, a corkscrew down beside a many-domed cathedral, in under a clock gate tower, across the cathedral
  square, out through a second gate, over another bridge and a steep dive back to the river. It is day or night to
  match the player's own clock (night from 7 pm to 6 am, with everything floodlit). A warship in the river fires its
  gun now and then; about one shot in three hits the east bridge, and the first hit of a race blows out a span. A
  striped ramp then boosts and launches karts over the gap, and roadworks bollards stand on the approach. Karts that
  land in the river are rescued. Three stretches of wet cobbles turn slippery at random.
- Harvey Hectacre: an industrial site laid out from satellite pictures of a real plant. The road runs out past the
  trailer rows, up and down the street, between the silos and the main building, down a racking aisle inside the long
  warehouse, round the truck court and the rail spur, round the field, and into the blending tower: an open atrium with
  a glass roof where a spiral ramp climbs three storeys round a giant kettle (smaller kettles on the floor and galleries,
  all being filled from overhead). The way out is a steep dive to the yard, fast and loose like the Glacier's descent.
  Buildings and walls are solid. Three stretches get an oil spill at random and turn slippery for a few seconds.
- Inferno Keep: everything off the road is lava. The road runs on rock causeways and bridges, so drive off it
  and the cloud fishes you out. The route runs straight through a walled castle (arched gates with drawbridges and
  a raised portcullis, round and square towers, battlements, banners, a great keep with lit windows and a great
  hall), then climbs and crosses back over the top of it. Three volcanoes smoke in the lava sea and erupt every
  few seconds: the road glows red where lava bombs will land, then they splash down and coat one half of that
  stretch for a few seconds. Lava also floods three other stretches at random.
- Aurora Glacier: starts low in the glacier valley inside a snowstorm (short visibility), runs through an ice cave,
  then spirals up a mountain to a glowing crystal summit where the storm clears and the northern lights fill the
  sky. The run back down is twice as steep as the climb and very fast, with camera shake, speed lines and a
  slightly loose feel (only there; the other tracks drive normally). Three stretches freeze over at random and
  turn slippery for several seconds.
- Karts: 12 original kart models (Sunburst Sprinter, Neon Phantom, Retro Rocket, Desert Drifter, Arctic Comet,
  Volcano Viper, Garden Glider, Midnight Mach, Candy Circuit, Titan Torque, Cobalt Streak, Jungle Jumper). Each is a
  sculpted, high-detail model built in the game: its own body shape (Grand Prix racer, wedge, 1920s tycoon's roadster, muscle
  car, dune buggy or armoured truck), clear-coat paint with metallic flake and its own paint design and race number,
  treaded tyres with sidewall lettering, its own rims with brake discs and callipers, and extras such as wings, roll
  cages, exhausts, glowing lights and underglow. A helmeted driver in a matching race suit sits at the wheel; the
  wheels spin and the front wheels steer. Each player picks their own kart on the
  Home screen; the computer drivers get a different mix of the others every race.
- Computer drivers: they race a tight line through the corners, hop and drift to charge sparks and boost out of
  the bends, pass karts in front of them, and close up when they fall behind, so they stay in the race. On each
  track they learn from real driving: the lines, speeds and drift spots of the people who race there (kept in that
  browser) and the five best recorded runs on the leaderboard. The results show how much they have studied.
- Tokyo Midnight and Tokyo Sunset: one map of Japan, at night under a full moon or at sunset. Shibuya's crossing,
  Sakura-dori under cherry blossom, a live fish market, Akihabara's neon street, a temple quarter and a climb over
  Mount Fuji with the Pacific on the horizon. The long Shibuya stretch is a maze of tight neon streets with four ways
  through of about the same length: the street weave, an underground neon tunnel, a curly ramp up to an elevated road,
  and a road beside the bullet-train line, where the train races you. Snow falls near Fuji's top. Tokyo Sunset is
  raced the other way round: same start and finish line, but it opens with the climb over Fuji.
- Skyhive Prime: an invented city-planet, always at night, raced on lanes of light in the sky
  instead of roads, among hover cars and spaceships. The Grand Skyway runs among the towers, the Ascent spirals up to the
  top of the city, a rooftop slalom passes the Hall of Worlds, and the Dive winds down round the mega tower. Then the
  lane drops down a shaft into the Underdeck: a moonlit under-city of storefronts, alleys and market stalls, where a
  narrow road runs beside sheer drops into an abyss of towers (go over the edge and you fall). The SKYBOLT launches you
  back up to the spaceport and the Spaceport Swoop dives and climbs to the line. Three sky routes split off, each about
  as fast as the main lane: the Spire Loop, the Hall Run round the Hall's glass orb, and the Traffic Lane.
- Cloudbreak Cove: a tropical island modelled in Blender and lit in Unreal Engine, with floating islands, waterfalls and
  a glass tunnel under the sea. The day runs with the race: afternoon, sunset, a storm on the sky bridges, then a night
  where the jungle glows under a ringed planet. A whale breaches and flies over the island, and its last splash sends a
  wave along the beach that you can ride. The mountain is a live volcano that throws rocks at the road (glowing rings
  show where). Low tide opens a sandbar shortcut and a drifting island opens a sky jump on the last lap. Meteor showers
  leave crystals that give a boost. The music changes with the time of day and goes muffled under water.
- Graphics: soft physically based materials lit by each track's own sky, real sun shadows, a glow on bright things
  (lava, flames, sparks, headlights, item boxes), smoother scenery, detailed ground, glossy items. On a slow computer
  the game lowers its own quality step by step (sharpness, then glow, then shadows, then resolution).
- Each track has its own original soundtrack, made live in the browser: a bright, bouncy tune for Skyland Sprint,
  a dark, driving one with a castle bell for Inferno Keep (a low rumble joins while lava flows), and for Aurora Glacier a
  different tune each time you race there, in turn: its own airy theme, then public-domain carols arranged as
  Christmas sleigh rides ("Jingle Bells", "Deck the Halls", "We Wish You a Merry Christmas"), with sleigh bells and
  a glockenspiel. The lobby shows which tune is up; the high bells ring brighter under the northern lights and
  the jingles speed up on the descent.
- Skyland Sprint: a figure-8 across the floating island with a high bridge over the lower straight, a giant pipe
  tunnel, a jump over the pond and a road that loops out over the clouds. Off the road is grass (slower). The road
  over the clouds has no side rails: drive off it, or off the island's edge, and a smiling cloud fishes you out
  with its rod and sets you back on the track (it takes 3 seconds and costs 2 coins).
- Hold DRIFT through a corner: blue sparks, then orange, then pink. Let go for a mini-turbo; the longer the
  drift, the bigger the boost. Tap DRIFT in the air off the jump for a trick and a boost when you land.
- Press GAS just as the countdown reaches 1 for a rocket start.
- Item boxes give Mario Kart-style items (original designs): banana, triple banana, green shell, triple green,
  red shell (homes in on the kart ahead), triple red, blue shell (hits the leader), rocket (drives you ahead),
  lightning (shrinks everyone else), ink (splats the screens of the karts ahead), turbo, triple turbo, star and
  repellant (the driver sprays the kart; for 10 seconds red and blue shells miss it, green shells still hit).
  The further back you are, the better the item. Triple bananas and shells also block one hit.
- Coins raise your top speed a little, up to 10; getting hit or falling off costs coins.
- Original race music (synthesised in the browser, no audio files) plays from GO, speeds up on the final lap and
  sparkles while you have a Star. Press M on the computer to turn it off or on. If there is no sound, click the
  game screen once.

No phone? Arrow keys steer, Up = gas, Down = brake, Shift = drift (and tricks), Space = item, hold Z = rear view
(the whole screen looks back until Z is released), P = pause, M = music.

## Play on a phone by itself

Open the website on a phone and tap **PLAY ON THIS PHONE**: the phone is the screen and the wheel, racing the computer
karts (one player). Hold it sideways and tilt it to steer; GAS is under the right thumb, DRIFT and ITEM under the left,
and the pause button (top right) has re-centre, flip tilt, music and quit. If a phone won't share its tilt sensor,
holding GAS and sliding that thumb sideways steers instead. A tablet can choose to be the big screen instead, with
phones as wheels as usual. Graphics start lighter on phones and step down further by themselves if needed.

## Home-screen icon

Add the site to a phone's home screen (iPhone: Safari, Share, Add to Home Screen) and it shows the Tommio Kart logo,
named "Tommio Kart", and opens full screen like an app. The icons are in `icons/`, the app details in
`manifest.webmanifest`, and the tags in `tools/head.html`; `build_site.js` puts them on the code screen and both game
pages and stops if an icon is the wrong size, see-through, or anything points to another server. If an older
home-screen link exists, delete it and add it again so the phone picks up the new icon.

## How the phone talks to the computer

The two pages find each other through the public PeerJS pairing service (`wss://0.peerjs.com`), then connect
to each other. To do that across different networks they use PeerJS's standard helpers: Google's address-lookup
server (`stun.l.google.com`) and, only when no direct link is possible, the PeerJS relay (`turn.peerjs.com`).
Steering is encrypted between the phone and the computer, so a relay cannot read it. These are the only
outside connections the site makes.

## Updating the site

The source is kept encrypted in `source.enc`. With the access code:

```
ACCESS_CODE=<code> node tools/unpack_source.js <a folder outside this repository>
ACCESS_CODE=<code> node tools/build_site.js <that folder>
ACCESS_CODE=<code> NODE_PATH=<folder with playwright, peer and ws> node tools/check_site.js --full
```

`build_site.js` applies the safety rules below, bundles the game code and race track into each page, encrypts
it with the code screen in `tools/gate.html` and checks its own output. `check_site.js` opens the result in a
headless browser and only passes when a wrong code is refused, the right code opens the game, a phone page
pairs and drives the kart, nothing loads from other servers, and altered copies of the fingerprinted files are
refused. The access code is never stored in this repository.

## Safety

- Everything the pages need is served from this site. The libraries (three.js 0.160.0, PeerJS 1.5.4 and
  qrcode-generator 1.4.4) are in `lib/`, with their licences. Each is fingerprinted (Subresource Integrity,
  SHA-384), so a browser refuses any copy that has been altered.
- The code screen sets a Content Security Policy that blocks loading anything from other servers, with one
  exception: the phone-pairing connection to `wss://0.peerjs.com`. The app manifest may load from this site only. The phone-to-computer link itself (WebRTC) and its
  helper servers are not covered by that policy. No referrer is sent.
- No cookies, analytics or forms that send data; the access code is checked in the visitor's browser and
  never leaves it.
- A short access code only keeps casual visitors out: the encrypted page can be saved and every code tried
  offline. Use a long random code if the game ever needs real protection.

## Ghosts and the leaderboard section

Every race is recorded as it is driven (the kart's place ten times a second). A run is kept, in a second table
called `ghosts`, when it is the fastest recorded race or holds the fastest recorded lap on its track. Recorded runs are never shown
during a race. The LEADERBOARD button on the
Home screen (key B) opens a section with the track's top ten and a replay of the fastest recorded time or lap; rows
that have a recording are marked and can be tapped. Times set before recording was added cannot be replayed.

A recording holds the whole race: every kart, the shells and bananas, the explosions and the item boxes and
coins picked up. The replay shows it from the game's normal camera behind the recorded driver; FULL VIEW hides
the list. Runs recorded before 21 Nov 2026 hold only the driver's own kart and replay as a lone kart.

## Leaderboard database

The leaderboard lives in a free Supabase project (Postgres). Only its address is in this repository (it is an
approved connection in `tools/libs.json` and the pages' Content Security Policy); the public "publishable" key is
added at build time from `LB_URL` / `LB_KEY` or the source's `config.json`, and ends up only inside the encrypted
page. The `scores` table accepts only sensible entries (a known track, a name of 1-16 characters without `<` or `>`,
a realistic time, kart 1-12) and the public key can only read and add rows: changing or deleting entries, or
back-dating them, is refused. To remove a name, delete its row in the Supabase dashboard (Table Editor, `scores`).
Free Supabase projects pause after a week with no activity; if the leaderboard stops loading after a quiet spell,
sign in to Supabase and restore the project (no scores are lost).

## Online rooms

RACE ONLINE on the Home screen: one person opens a room, and up to three others join with its 5-letter code or the
invite link (they need the access code too). Everyone picks their own kart in the room and votes
for a map; the most votes win, a tie is settled by chance, and the votes are cleared after each race. Everyone races on
their own screen and computer drivers fill the other spots. Track events (lava, ice, meteors, trains, tides) follow the
host's clock and a shared seed, or are announced by the host, so every screen shows the same ones. Each screen drives its own kart; the host's screen also runs the computer drivers, the
shells and bananas, and passes positions on. A player who drops out is driven by the computer until they are back; if
the host leaves, the room closes. Online race times do not go on the leaderboard. Fly mode (type FLY, or hold
back and tap X three times) works online too; landing puts the kart back where it took off.


# Krigla

Priča o 12 božićnih birtija. Web aplikacija za jednu božićnu noć po Zagrebu: 12 birtija s challengeima, kazne, krigla koja se puni, procjena promila i zajednička ruta za ekipu. Nema builda ni dependencyja.

Živa verzija s ekipom: https://claude.ai/artifact/MkSRPRjqBWBbWgvTbwTQTT

## Datoteke

- `index.html`: cijela aplikacija (HTML, CSS i JS). Dio između `<!-- app:start -->` i `<!-- app:end -->` je ono što se objavljuje na claude.ai; omotač oko njega služi samo za samostalni hosting (PWA meta, manifest).
- `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: instalacija na početni zaslon i rad bez interneta kad je stranica na vlastitom hostingu.
- `index(1).html`: stara verzija, samo za usporedbu. Može se obrisati.

## Pokretanje

Otvori `index.html` u pregledniku, ili u VS Codeu desni klik pa "Open with Live Server". Service worker i manifest rade samo preko `http(s)`, ne s `file://`.

Za mobitel: stavi mapu na bilo koji statički hosting (Netlify, GitHub Pages, Cloudflare Pages), otvori na mobitelu i "Dodaj na početni zaslon". Kad mijenjaš `index.html`, podigni `V` u `sw.js` da mobiteli povuku novu verziju.

## Kako je složeno (sve u `<script>` na dnu)

- Naslovna (`#intro`): 18+ provjera, prijava i registracija igrača (`ACC`, računi u `localStorage` pod `bb12-accts`, lozinke kao PBKDF2 sažetak sa soli; svaki igrač ima svoju noć pod `bb12-v1@<aid>`), Jingle Bells sintetiziran preko Web Audio (`SND`, kreće tek nakon tapa), izbor sobe ili igra bez sobe. Prikazuje se dok nisi u sobi.
- Pet ekrana (`#birtije`, `#ruta`, `#ekipa` = Soba, `#profil`, `#pravila`) iza donje trake. Hash u adresi bira ekran, pa se može poslati link ravno na `#ekipa`.
- `build()` jednom složi vratašca, kartice, točkice i vozni red. Nakon toga `refresh()` samo osvježava postojeće elemente (`paint*` funkcije), ništa se ne crta ispočetka, pa animacije i fokus ostaju glatki.
- `keyed()` drži liste (kazne, ekipa) po ključu: novi red uđe s animacijom, ostali se ne diraju, a ljestvica ekipe klizne kad se poredak promijeni.
- `goTo()` i `navLock`: kad se kartica mijenja programski, točkice i vratašca odmah skoče na cilj i ne trepću kroz kartice između.
- `sheet()`: donji list za kazne i potvrde (reset, napuštanje ekipe, predložena ruta). `toast()`: kratke poruke.
- Karta na ekranu Ruta: centar Zagreba nacrtan iz OpenStreetMap podataka kao SVG ugrađen u stranicu (claude.ai ne dopušta Google Maps iframe ni vanjske pločice karte). `MAPK` drži projekciju, `GEO` koordinate predloženih birtija po Google place ID-u, `FIX` lokaciju za Savu. Karta se povlači, zumira prstima, kotačićem, dvostrukim tapom ili gumbima (`MV` je stanje pogleda). Birtije kojima je zalijepljen puni Google Maps link ili koordinate crtaju se na svojoj lokaciji.

## Podaci

- `DR`: vrste pića i grami alkohola (velika, mala, joker, bezalkoholna)
- `BASE`: raspored pića po birtijama za punu rutu
- `SWAPS`: redoslijed kojim se ruta olakšava za lakše ljude
- `CEIL`, `BETA`: granica 1,4 ‰ i razgradnja 0,15 ‰ na sat
- `CH`: challenge za svaku od 12 birtija
- `KAZNE`: popis kazni koje se izvlače nasumično
- `PRESET`: zadana ruta, ime i Google place ID svake birtije

Napredak se sprema u `localStorage` (ključ `bb12-v1`), isti format kao prije, pa stara noć ostaje.

## Ekipa

Račun, ekipa, kodovi za ulaz i ljestvica rade samo na claude.ai, jer koriste `window.claude.use('db')` i `window.claude.use('user')`. Izvan claude.ai stranica to prepozna i napiše da ekipa radi samo tamo; sve ostalo radi solo.

U ekipi lokalna promjena rute ima prednost 2,5 sekunde (`HOLD`), da starija verzija sa servera ne vrati klizač ili ime unatrag dok uređuješ.

Za ekipu na vlastitom hostingu treba funkcije `connect`, `watchParty`, `acc` i writere (`wNight`, `wMem`, `wParty`) prebaciti na vlastiti backend, npr. Supabase.

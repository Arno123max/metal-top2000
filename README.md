# 🤘 Metal Top 666

Een publieke stemsite voor metal- en hardrocknummers: de 666 beste aller tijden. Live op https://metaltop666.nl

- Live ranglijst, voor iedereen hetzelfde (Firebase Firestore)
- Inloggen met Google, maximaal **15 stemmen per persoon** en 1 stem per nummer (de database dwingt dit af)
- Geen dubbele nummers: één vaste ID per artiest + titel
- Live zoeken in de complete Deezer-catalogus en direct afspelen met de Deezer-speler
- AVG-vriendelijk: geen e-mail, namen of IP-adressen in de ranglijst, geen tracking

Zolang `FIREBASE_CONFIG` in `index.html` op `null` staat, draait de site in **testmodus**. Stemmen worden dan alleen in je eigen browser bewaard.

## Online zetten (GitHub Pages)
Ga naar **Settings → Pages**, kies bij *Branch* `main` en map `/ (root)` en klik op **Save**. Na ongeveer een minuut staat de site op
`https://arno123max.github.io/metal-top2000/`.

## Publiek maken (Firebase, gratis)
1. Ga naar https://console.firebase.google.com → **Project toevoegen** (Google Analytics mag uit).
2. **Build → Authentication → Aan de slag → Google** inschakelen.
   Onder **Settings → Authorized domains** voeg je `arno123max.github.io` toe.
3. **Build → Firestore Database → Database maken** (locatie `eur3` / Europa, productiemodus).
   Open het tabblad **Regels**, plak de inhoud van `firestore.rules` en klik op **Publiceren**.
4. **Projectinstellingen (tandwiel) → Je apps → Web (</>)** → app registreren → kopieer het `firebaseConfig`-blok.
5. Zet die waarden in `index.html` bij `const FIREBASE_CONFIG = { ... };`.

Firestore maakt de eerste keer zelf een link aan voor een ontbrekende index als dat nodig is. Die staat dan in de console van de browser.

## Na de stemronde
Verwijder in Firestore de collecties `votes` en `users` (AVG). De collectie `songs` bevat de eindstand.

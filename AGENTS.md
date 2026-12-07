# Werkafspraken voor Antigravity (Main PC & Laptop)

Deze repository wordt gesynchroniseerd tussen **2 pc's** (main pc en laptop) via Git. Volg daarom altijd deze regels:

1. **Alleen relatieve paden:**
   - Gebruik in HTML, CSS, JS, Python of scripts **altijd relatieve paden** (bv. `./audio/podcast.m4a`, `../PXL_1TIN_Studieplanning_20op20.html`).
   - Schrijf **nooit** hardcoded paden zoals `C:\Users\12600843\...`, `C:\Users\roman\...` of `file:///C:/...` in bestanden die in Git komen.
2. **Alles in deze repo-map:**
   - Zet nieuwe studiegidsen, notities, scripts en audio-bestanden altijd binnen deze repository-map, nooit erbuiten (niet op Bureaublad/Downloads/Temp).
3. **Geen machine-specifieke bestanden committen:**
   - Commit geen `.lnk`-snelkoppelingen, OS-cache (`Thumbs.db`, `desktop.ini`) of persoonlijke browser-bookmarks.
4. **Git-workflow tussen 2 pc's:**
   - Bij het starten op een pc: eerst `git pull` uitvoeren zodat de laatste wijzigingen van de andere pc binnen zijn.
   - Na wijzigingen (voor wisselen naar de andere pc): `git status` checken, netjes `git add`, `git commit` en `git push` uitvoeren.

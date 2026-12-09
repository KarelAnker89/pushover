# Pushover (emulator in de browser)

Eén statische pagina: `index.html` bevat de emulator, de besturing en het spel zelf.
Er is geen build-stap en geen server nodig.

## Online zetten via GitHub en Netlify

1. Maak op GitHub een nieuwe repository en zet deze drie bestanden in de hoofdmap:
   `index.html`, `netlify.toml` en `README.md`.
2. Ga naar Netlify, kies **Add new site**, dan **Import an existing project** en kies GitHub.
3. Kies de repository. Laat de build command leeg en de publish directory op `.` staan
   (die staat al in `netlify.toml`).
4. Klik op **Deploy**. Elke commit naar de hoofdbranch zet de site automatisch opnieuw online.

## Gebruik

- Het spel start automatisch. Tik of klik één keer op het scherm om het geluid aan te zetten.
- Toetsenbord: pijltjes, spatie, Enter, Esc en P (pauze).
- Menu (☰): herstarten, pauze, geluid, muziek (AdLib of PC-speaker), snelheid,
  volledig scherm en eigen bestanden laden.
- De pagina schaalt mee met het scherm: portret en landscape, telefoon, tablet en laptop.
  Op een telefoon in landscape staat de besturing links en rechts van het beeld.

## Let op

- De pagina laadt JSZip (alleen voor het laden van zip-bestanden via het menu) van
  `cdnjs.cloudflare.com`. Het spel zelf werkt zonder die verbinding.
- Pushover is auteursrechtelijk beschermd (Ocean/Red Rat Software). Zet de site alleen
  online voor eigen gebruik, of als je daar toestemming voor hebt.

# AED.page — mockups

Front-end-only mockups (statische HTML/CSS/JS, geen echte backend, hardcoded voorbeelddata),
gestyled volgens het AED.online-designsysteem. Zie het brondocument (`AED.page - Brondocument.docx`,
niet in deze repo) voor de volledige productcontext en architectuurbeslissingen.

## Bestanden

| Bestand | Wat het is |
|---|---|
| `index.html` | Landingspagina die naar de andere mockups linkt |
| `organisatie.html` | **Primair.** Fleet-laag: Organisatie → Locaties → AEDs, met gebouw/voertuig/vaartuig/vliegtuig-locaties, RBAC (Beheerder/Locatiebeheerder), QR-scan |
| `dashboard.html` | **Primair.** "Mijn AEDs": compliance-dashboard voor een individuele beheerder |
| `check.html` | Secundair. Publieke serienummer-check, kentekencheck-stijl |
| `verkenning.html` | Gearchiveerd. Eerste publieke-lijst-verkenning, structureel verlaten |
| `_redirects` | Netlify SPA-fallback regels |

## Bekende beperking

`organisatie.html`, `dashboard.html` en `check.html` gebruiken allemaal client-side routing naar
`/id/{uuid}` (en `organisatie.html` ook naar `/locatie/{id}`), maar delen nog geen gemeenschappelijke
routing-namespace. Zolang je **binnen** één mockup navigeert (zoeken, klikken, terugknop) werkt dit
prima. Een directe refresh of gedeelde link op zo'n URL valt altijd terug op `organisatie.html`
(zie `_redirects`), niet per se op de mockup waar de link oorspronkelijk vandaan kwam. Dit lost
zichzelf op zodra deze verkenningen samenkomen in één echte applicatie met één routing-schema,
wat toch al het architectuurplan is (zie brondocument, sectie 3).

## Zo koppel je dit aan Netlify (zonder steeds handmatig te uploaden)

1. De repository bestaat al: [github.com/MartinDataDrivers/aedpage](https://github.com/MartinDataDrivers/aedpage) (nu nog leeg).
2. Zet de inhoud van deze map in die repository:
   ```
   git init
   git add .
   git commit -m "AED.page mockups"
   git branch -M main
   git remote add origin https://github.com/MartinDataDrivers/aedpage.git
   git push -u origin main
   ```
3. Ga in Netlify naar **Add new project → Import an existing project**, kies GitHub, en selecteer de
   repository. Er is geen build-commando nodig (het zijn statische bestanden), dus:
   - Build command: leeg laten
   - Publish directory: `.` (de repository-root)
4. Klik op deploy. Vanaf nu deployt Netlify automatisch bij elke `git push` naar `main`, dus geen
   drag-and-drop meer nodig.

Wil je liever iets aanpassen zonder git te gebruiken? Je kunt bestanden ook direct in de GitHub-website
bewerken (potlood-icoon op een bestand, wijzigen, committen); Netlify pikt dat net zo automatisch op.

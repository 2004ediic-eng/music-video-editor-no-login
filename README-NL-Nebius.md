# Music Video Editor — No Login

Een muziekvideo-editor die volledig in de webbrowser werkt. Geen login en
geen uploads: alle bestanden blijven op het apparaat van de gebruiker.

- **Live demo:** https://okeyfate.com/music-video/
- **Demovideo (Nederlandse ondertitels, 1:44):** https://youtu.be/q6UcZhvTPjg
- **Hackathon:** Nebius AI Builder Hackathon (Devpost)

## Wat het doet

1. Laad MP3/WAV-audio, een coverafbeelding en video- of beeldclips.
2. Plaats clips op de videotijdlijn; clips tussen andere clips invoegen
   verschuift de rechterclips automatisch.
3. Liedteksten worden automatisch geëxtraheerd in de taal van de zang
   (Koreaans, Engels, Nederlands of Japans), met de huidige regel gemarkeerd
   en gecentreerd tijdens het afspelen, zodat corrigeren eenvoudig is.
4. Voeg ondertitels, 50 equalizer-effecten en 30 schermovergangen toe.
5. Render en download MP4 in 16:9 (1920×1080) of 9:16 (1080×1920) met
   hetzelfde aantal pixels en dezelfde kwaliteit.

## Kenmerken

- **Privacy eerst:** bestanden worden nooit naar een server geüpload. Geen
  backend, geen database, geen API-sleutel nodig.
- **Lokaal renderen:** MP4-rendering direct in de browser, met geluid.
- **Handmatig opslaan:** maximaal 3 projecten lokaal in IndexedDB, alleen
  wanneer de gebruiker op "Werk opslaan" drukt.
- **AI in de browser:** Whisper-tekstextractie draait lokaal; de zangtaal
  wordt uit de audio zelf herkend, niet uit de interfacetaal.
- **Drie talen:** English, Nederlands en 한국어, gekozen op de hoofdpagina.
  Elke functie is in alle drie identiek.
- **Ongedaan maken/opnieuw, meerdere clips slepen, MP3↔WAV-conversie** en
  uitleg bij elk menu bij aanwijzen met de muis.

## Techniek

Statische HTML/CSS/JavaScript (Canvas, Web Audio API, IndexedDB). Geen
buildstap: host het als statische site en het werkt.

## Nebius

Ingediend voor de Nebius AI Builder Hackathon. De AI-tekstextractie draait
momenteel lokaal in de browser. Voor de hackathon wordt de optionele
AI-tekstcorrectie via de Nebius Token Factory API aangesloten, zodat de
hosted inference direct via Nebius loopt, zonder dat gebruikersbestanden
worden geüpload.

## Snel starten

1. Open de live demo — geen login nodig.
2. Kies "Nederlands".
3. Laad een MP3/WAV-bestand en enkele clips.
4. Plaats clips, corrigeer de automatisch geëxtraheerde tekst, voeg
   effecten toe.
5. Render en download de MP4.

## Licentie

MIT-licentie. Zie het bestand `LICENSE`. Copyright (c) 2026 Seung Won Yang.

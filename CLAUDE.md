# Ritbordet

Kontorets gemensamma formgivning (CSS-variabler, typsnitt och riktlinjer), se README.md. Repot är ingen publicerad app:
apparna i app-samling hämtar det som ett npm-paket från GitHub, låst till en viss commit.

# Ändringar

- Kör `npm test` efter ändringar i `ritbordet.css`.
- En ändring syns i en app först när appens beroende på `ritbordet` pekar på den nya committen.
- Skriv inte `[skip netlify]` i commitmeddelanden. Repot publiceras inte på Netlify.

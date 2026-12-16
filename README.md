# Skickat är inte överlämnat

Läsversion av Björn Arvidssons bok *Skickat är inte överlämnat – När vårdens delar fungerar men helheten brister*, publicerad med GitHub Pages:
https://slarvidsson23.github.io/skickat/

Sidan mäter läsningen anonymt, men bara för läsare som har sagt ja i samtyckesrutan. Händelser och enkätsvar skickas till en Supabase-databas där allmänheten bara kan skriva, inte läsa. Nyckeln i `index.html` är Supabase publika nyckel och är avsedd att synas.

- `index.html`: läsaren, samtycke, mätning och enkätfrågor
- `book.json`: bokens text i avsnitt, med referenslistan
- `img/`: bilderna i efterordet

Besök sidan med `?jag` för att dina egna besök ska märkas som test, och `?intejag` för att slå av det.

© Björn Arvidsson 2026. Texten får inte återanvändas utan tillstånd.

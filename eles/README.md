# Éles oldalak (ügyfél-domainek)

A szerver cronja (`/usr/local/bin/hz-sync.sh <mappa> <webgyökér>`, 5 percenként) a `<mappa>/files.txt`-ben
felsorolt fájlokat másolja a webgyökérbe. Csak ami a listán van; törlés nincs, az eredeti egyszer `.bak-orig`-ba mentődik.

- `csaklitkavehaz.hu/` → a Csáklit szerverén (Teoflora droplet, `ssh root@csaklitkavehaz.hu`); a webgyökeret a szkript az nginx-konfigból keresi ki. Telepítve: 2026-11-13 12:06, cron 5 percenként.
  - **Az éles oldal minden fájlja a mintából épül:** `python3 eles/build_csaklit.py` (a felső bemutató sáv és a noindex nélkül), ez írja a files.txt-t is.
  - 2026-12-22: az `assets/site.js` addig kimaradt a listából, ezért a 12-14-i ünnepi frissítés óta a szerveren régi site.js futott, és az asztalfoglalás napjai nem jelentek meg (`CK.hoursOn` hiányzott). Most már a site.js is a listán van; site.js-módosításkor a `?v=` jelet is át kell írni. Előtte ellenőrizve (2026-11-13): az éles oldalak bájtra egyeztek a minta „sáv és noindex nélküli” változatával.
  - Mikulás-program: 2026-11-13 13:28 óta nyilvános, menüpont minden oldalon (a felhasználó: „legyen egy menüpont zöld piros … mikulás színekkel”), sitemapben is.
- `teoflora.hu/` → a Teoflora weboldal (ugyanazon a dropleten). Egyetlen önálló `index.html` (képek base64-ben). Forrás: a projektmappa `elesites/index.html`-je.
  - 2026-11-15: téli frissítés (téli kezdőkép, 11.20. Őszi alkotóműhely, 11.21. Mikulásváró, 12.05. Karácsonyváró kinusaiga plakátokkal, Instagram-link, lejárt októberi dátumok törölve).
  - **Egyszeri beállítás a szerveren** (ha még nincs): `crontab -e` → `*/5 * * * * /usr/local/bin/hz-sync.sh teoflora.hu /var/www/teoflora.hu`

**Megjegyzés:** a hozdesigns.com szerverén is van egy `hz-sync.sh csaklitkavehaz.hu …` cron-sor (tévedésből, 2026-11-13). Ott nincs ilyen oldal, ezért minden futáskor hibával kilép, és nem csinál semmit. Kiszedhető: `crontab -l | grep -v hz-sync | crontab -`.

## Mikulás-foglalás: visszaigazolás és szabad helyek (2026-11-13)

- Táblázat: „Csáklit – Mikulás-foglalások” (zteny.horvath@gmail.com Drive-ja, id `1i52t5ojrrjluQ8H7sIcaet6vZAKnZKWwrC0uaWggGRc`). Lapok: Foglalások (személyes adatok, NEM nyilvános), Helyek (Létszám − visszaigazolt gyermek; csak ez a lap van közzétéve CSV-ként).
- Apps Script (a táblázathoz kötve): „Csáklit – Mikulás-visszaigazolás”, forrás: `csaklitkavehaz.hu/_apps-script/Code.gs` (ez a mappa nincs a files.txt-ben, nem kerül a szerverre). Webalkalmazás: a megnyitó felhasználóként fut, Google-fiókkal bárki megnyithatja, de csak az ALLOWED címekkel lehet visszaigazolni. URL a `mikulas/index.html` `CONF_URL` változójában.
- Folyamat: foglalás → Web3Forms-levél a kávéháznak „Visszaigazolás – …” linkkel → a kávéház a Teya-befizetés után megnyitja → „Visszaigazolás küldése” → a vendég levelet kap a kávéház Gmail-címéről, a foglalás bekerül a Foglalások lapra → a Helyek lap közzétett CSV-je (`SEATS_CSV`) frissíti az oldalon a szabad helyeket (~5 perc).

# W04 – Két megbeszélés összehasonlítása

Leadás (telepítés, API, tesztek, verziók): a tár gyökerében a `README.md`.

**Tantárgy:** Webalkalmazás-fejlesztés · **Feladat:** W04  
**Nehézség:** közepes · **Kliens:** MeetingNotes HTML5 (új API végpont nélkül)

AI kódsegéd (Cursor) használtam a nézet és a diff logika megírásához; a követelmények, tesztek és a biztonságos megjelenítés ellenőrzése a hallgató feladata.

## Mit csinál?

Új **Összehasonlítás** menüpont: két saját megbeszélés kiválasztása, átirat **vagy** összesítő mód, párhuzamos oszlopok, szövegszintű diff (közös / csak bal / csak jobb), XSS-biztos escape.

## Módosított fájlok

| Fájl | Változás |
|------|----------|
| `index.html` | Menü + Összehasonlítás nézet, cache verzió |
| `js/app.js` | Navigáció, lista, szöveglekérés, LCS/prefix diff, XSS-safe render |
| `css/site.css` | Kétoszlopos elrendezés, diff színek |
| `README_W04.md` | Ez a leadó leírás |

## Indítás (rövid)

1. MeetingNotesAPI futjon: `http://localhost:5200` (bejelentkezés, saját meetings).
2. HTML5: `START_HTML5.bat` → `http://localhost:5500` (ugyanaz a hostnév, mint az API-nál).
3. Belépés után: **Összehasonlítás** → két meeting → Átirat/Összesítő → **Összehasonlítás**.

Részletes rendszertelepítés: `GDE_MeetingNotes_KEZIKONYV.docx` / `OLVASD_EL_SQLITE_HU.md`.

## Adatáramlás (röviden)

```
HTML5  --süti+CSRF-->  GET /api/meetings
HTML5  -------------->  GET /api/meetings/{id}/transcript | /summary
HTML5  (kliens)         diff + escapeHtml → megjelenítés
```

A böngésző **nem** hívja közvetlenül az OmegaAI-t, és **nem** tárol X-Api-Key-t.

## Kötelező tesztesetek

### 1. Azonos szövegek – nincs hamis eltérés

1. Két megbeszélés, amelyek átirata/összesítője **szó szerint megegyezik** (vagy ugyanaz a tartalom).
2. Összehasonlítás futtatása.
3. **Elvárt:** „A két szöveg megegyezik.”; nincs téves piros/zöld kiemelés.

### 2. Különböző szövegek – olvasható kiemelés

1. Két eltérő tartalmú megbeszélés.
2. Összehasonlítás.
3. **Elvárt:** közös részek semlegesek; csak az elsőben lévő pirosas háttér; csak a másodikban lévő zöld kiemelés; a fejlécben cím és dátum látszik. (Nincs áthúzás.)

### 3. HTML / XSS – nem hajtódik végre (hibás működési helyzet)

1. Olyan szöveg, amely tartalmaz pl. `<script>alert(1)</script>` vagy `<img onerror=…>` mintázatot (tesztátirat / összefoglaló).
2. Összehasonlítás megjelenítése.
3. **Elvárt:** a címke **szövegként** látszik (escape); nincs script futás, nincs DOM-injection. (A kód `escapeHtml`-lel épít `span`-eket.)

### További hibakezelés (bemutatható)

- Ugyanaz a meeting mindkét oldalon → figyelmeztetés.
- Feldolgozás alatt / 404 / üres átirat → kulturált üzenet a panelen, nem üres diff.

## Elevator Speech váz (kb. 60–90 mp)

1. **Cél:** két meeting szövegének gyors összevetése.  
2. **Megoldás:** HTML5 Összehasonlítás nézet; meglévő MeetingNotesAPI GET-ek; kliensoldali diff.  
3. **Saját megértés:** ownership a listán, XSS-védelem, pending/404 kezelés.  
4. **Demó:** azonos → nincs diff; eltérés → kiemelés; `<script>` → szöveg.

## Bemutató

Elevator Speech videó (Drive-link a gyökér `README.md`-ben): kiinduló kliens vs saját Összehasonlítás, 3 kötelező teszt, XSS-escape a kódban (`js/app.js` `escapeHtml` + `renderDiffHtml`).

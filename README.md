# W04 – Két megbeszélés összehasonlítása

**Tantárgy / kurzus:** WEBALK-T-EA60 & WEBALK-T-LA60  
**Neptun:** E7G4OK  
**Kiinduló rendszer:** GDE MeetingNotes (HTML5 + MeetingNotesAPI .NET 10 + OmegaAI)  
**AI-támogatás:** Cursor (Grok Build) a nézet és a diff logikához; a hallgató ellenőrizte a követelményeket és a teszteket.

**Elevator Speech (funkcióbemutató):** [Google Drive videó](https://drive.google.com/file/d/1jVQ5wfevLlAah5fPkFoUR92a5xkgu7xi/view?usp=sharing)

Ez a README a leadási lista szerint készült: forrás, telepítés/indítás, API-konfig, programverziók, három teszteset (egy hibás helyzet), módosítások.

---

## 1. Forráskód

Git-repozitórium (vagy ZIP): a tár gyökere ez a mappa.

| Útvonal | Tartalom |
|---------|----------|
| `GDE_MeetingNotes_OmegaAI/MeetingNotes_HTML5/` | **Saját W04 fejlesztés** (Összehasonlítás nézet) |
| `GDE_MeetingNotes_OmegaAI/MeetingNotesAPI_NET10/` | MeetingNotesAPI – W04 **nem** ad új REST-végpontot |
| `GDE_MeetingNotes_OmegaAI/OmegaAI_Install_API/` | OmegaAI forráscsomag (példakonfig, nincs éles kulcs) |

A `.gitignore` kizárja: `private/` (felhasználók, API-kulcs), SQLite, `bin/`/`obj/`, kiinduló másolat. A kiinduló kliens és a saját menü különbsége a **videóban** látszik.

---

## 2. Szükséges programverziók

| Szoftver | Verzió / megjegyzés |
|----------|---------------------|
| Windows | 10/11 |
| [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) | API fordítás és `dotnet run` (`net10.0`) |
| Python 3 | HTML5 statikus szerver (`python -m http.server`) |
| Böngésző | Chrome / Edge / Firefox |
| OmegaAI + Ollama | Csak **új** hangfeldolgozáshoz; kész átirat összehasonlításához elég az API + HTML5 |

---

## 3. Telepítés és indítás

### 3.1 MeetingNotesAPI

```text
cd GDE_MeetingNotes_OmegaAI\MeetingNotesAPI_NET10\MeetingNotesAPI
dotnet restore
dotnet run --urls http://localhost:5200
```

Életjel: `http://localhost:5200/api/health/live`

Első fiók (a nyilvános regisztráció alapból ki van kapcsolva): a projektben `09_UJ_FELHASZNALO.bat` — e-mail + jelszó **interaktívan**, nem kerül fájlba. Részletek: `MeetingNotesAPI_NET10/MeetingNotesAPI/OLVASD_EL_SQLITE_HU.md`.

### 3.2 HTML5 kliens (W04)

```text
cd GDE_MeetingNotes_OmegaAI\MeetingNotes_HTML5
START_HTML5.bat
```

vagy: `python -m http.server 5500 --bind 127.0.0.1`

Megnyitás: **http://127.0.0.1:5500** (a hostnév egyezzen az API-éval: mindkettő `127.0.0.1` vagy mindkettő `localhost`).

Belépés után: bal menü **Összehasonlítás**.

### 3.3 OmegaAI (opcionális, új átirathoz)

Telepítés a kiadott `OmegaAI_Install_API` / `C:\OmegaAI` szerint (`setup\Install.ps1`, `Start.ps1`). A HTML5 **nem** hívja közvetlenül az OmegaAI-t.

---

## 4. API-konfiguráció (titkok nélkül)

| Fájl | Szerep |
|------|--------|
| `private.example/meetingnotes.secrets.example.json` | Másold `private/meetingnotes.secrets.json` néven; `OmegaAi.ApiKey` = a gép `C:\OmegaAI\config\api-key.txt` tartalma. **Ne commitold.** |
| `private.example/meetingnotes.auth.example.json` | SMTP / `RegistrationEnabled` minta → `private/meetingnotes.auth.json` |
| `appsettings.json` | `SqliteDatabaseFile`, `RegistrationEnabled` (alap: `false`) |
| `api-frontend-cors.json` | Engedélyezett frontend: `http://localhost:5500`, `http://127.0.0.1:5500` |

W04 adatáramlás (meglévő GET-ek, kliensoldali diff):

```text
GET /api/meetings
GET /api/meetings/{id}
GET /api/meetings/{id}/transcript   vagy   /summary
```

Süti + CSRF (`/api/auth/csrf`). Nincs `X-Api-Key` a böngészőben.

---

## 5. Három bemutatott teszteset

(A 3. a **hibás működési helyzet**: HTML-nek látszó tartalom nem futhat.)

### T1 – Azonos szövegek

Két saját megbeszélés, szó szerint azonos átirat vagy összesítő → **Összehasonlítás**.  
**Elvárt:** „A két szöveg megegyezik.” Nincs téves piros/zöld kiemelés.

### T2 – Különböző szövegek

Két eltérő tartalmú megbeszélés.  
**Elvárt:** cím és dátum mindkét oszlop fejléceben; közös rész semleges; csak az elsőben pirosas, csak a másodikban zöld (nincs áthúzás).

### T3 – HTML / XSS (hibás / támadó tartalom)

Átiratban vagy összesítőben pl. `<script>alert(1)</script>`.  
**Elvárt:** a címke **szövegként** jelenik meg, nem fut le. Megvalósítás: `js/app.js` — `escapeHtml` (31. sor), `renderDiffHtml` (kb. 1091–1099. sor).

További hibakezelés: ugyanaz a meeting mindkét oldalon; hiányzó / folyamatban lévő átirat → üzenet, nem üres diff.

---

## 6. Saját módosítások (röviden)

Új **Összehasonlítás** képernyő: nem átfestés, nem a meglévő átiratkereső. Két választó, párhuzamos oszlopok, szószintű (nagy szövegnél sor-) diff, XSS-escape.

| Fájl | Változás |
|------|----------|
| `MeetingNotes_HTML5/index.html` | Menü + Összehasonlítás nézet |
| `MeetingNotes_HTML5/js/app.js` | Lista, két GET, LCS-diff, `escapeHtml` |
| `MeetingNotes_HTML5/css/site.css` | Két oszlop, diff-színek |
| `MeetingNotes_HTML5/README_W04.md` | Részletes W04 jegyzet |

---

## 7. Bemutató

A Drive-videó: kiinduló alkalmazás (nincs Összehasonlítás) vs. saját fejlesztés, a három teszt.

Beküldés: `jakab.david@gde.hu` — Git URL + ez a README + videó link.

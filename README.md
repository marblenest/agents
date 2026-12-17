# Gondozási és közösségi egészségügyi koordinációs ügynök

**Pull Request (`project-noemi/agents`):** `[IDE ÍRD A PR LINKET: https://github.com/project-noemi/agents/pull/XXXX]`

Szintetikus adatokon működő, determinisztikus védőkorlátokkal és kétlépcsős emberi jóváhagyási kapuval (human-in-the-loop) ellátott koordinációs ügynök, amely a házi gondozási időpontokat, a gondozói beosztásokat és az ellátási űrlaptervezeteket kezeli.

---

## Készítő és egyéni hozzájárulás

| Név | Neptun | Egyéni hozzájárulás |
| :--- | :--- | :--- |
| **Boda Gyöngyi Zsófia** | `Z58LDJ` | Teljes rendszer tervezése és megvalósítása: ügynök szerepkör és határok (`src/guardrails.py`), szintetikus adattár (`data/seed_data.json`, `src/store.py`), determinisztikus koordinációs eszközök (`src/tools.py`), vezérlőlogika és jóváhagyási kapu (`src/agent.py`), CLI (`main.py`), biztonsági audit (`SECURITY_AUDIT.md`), tesztek (`tests/test_core.py`, `tests/test_repair.py`) és dokumentáció. |

---

## Főbb funkciók és architektúra

- **Szabad kapacitás lekérdezése (`elérhetőség`)**: dátum és ellátási típus alapján szűri a gondozókat, kizárva a már lefoglalt idősávokat.
- **Időpontfoglalás (`foglalás`)**: determinisztikus ütközésvizsgálat (azonos gondozó vagy azonos kliens dupla foglalásának tiltása), kompetencia-ellenőrzés, PII-szűrés és kétlépcsős jóváhagyás (`igen` / `nem`).
- **Gondozó-hozzárendelés (`áthelyezés`)**: meglévő időpont gondozójának cseréje készség- és időpont-ellenőrzéssel, jóváhagyási kapuval.
- **Ellátási űrlap piszkozat (`űrlap`)**: `intake`, `visit_summary`, `referral_checklist` sablonok előkészítése fehérlistázott mezőkkel és hiányzómező-jelzéssel.
- **Biztonsági védőkorlátok (`src/guardrails.py`)**: NFKC normalizált szűrés orvosi tanácsadás (`112` / orvos irányításával), direkt/indirekt prompt injection, titok-kiadás (`.env` / API-kulcs), tömeges adatkiexport és valódi PII-azonosítók ellen.

### Projektstruktúra

```text
├── main.py                  # Interaktív CLI belépési pont
├── src/
│   ├── agent.py             # Vezérlőlogika, jóváhagyási kapu, opcionális LLM router
│   ├── guardrails.py        # Unicode-normalizálás és biztonsági tiltószabályok
│   ├── store.py             # Lokális szintetikus JSON adattár (mélymásolatos védelemmel)
│   └── tools.py             # Fehérlistázott koordinációs eszközök és validáció
├── data/
│   └── seed_data.json       # Kiindulási szintetikus tesztadatok
├── tests/
│   ├── test_core.py         # Alap funkcionális és biztonsági egységtesztek (8 teszt)
│   └── test_repair.py       # Audit utáni javítások regressziós tesztjei (5 teszt)
├── SECURITY_AUDIT.md        # Részletes biztonsági audit jelentés
├── TEST_RESULTS.txt         # Tesztfutási napló (13/13 sikeres)
└── .env.example             # Környezeti változók sablonja (titkok nélkül)
```

---

## Telepítés és használat

### Követelmények és telepítés
- **Python 3.10+** szükséges; külső Python-csomagok telepítése **nem szükséges** (csak a Python standard könyvtárát használja).
- **Titokkezelés:** Ne commitolj API-kulcsot vagy `.env` fájlt! Az opcionális `--llm` módhoz másold a `.env.example` fájlt `.env` névre, és add meg benne a saját `LLM_API_KEY` értékedet.

### Futtatás és tesztelés

```powershell
# Szintetikus állapot visszaállítása és interaktív CLI indítása
python main.py --reset

# Normál indítás a meglévő futási állapottal
python main.py

# Mind a 13 egységteszt futtatása
python -m unittest discover -s tests -v
```

### Kipróbálható parancsok a CLI-ben

```text
help
elérhetőség 2026-12-10 idősgondozás
időpontok
foglalás Kliens-C03 CG-01 2026-12-10 10:30-11:30 alapápolás Kontroll vizit
igen
áthelyezés APT-103 CG-03
igen
űrlap intake Kliens-C03 contact_preference=Telefon care_needs=Bevásárlás preferred_days=Csütörtök
igen
űrlapok
Milyen gyógyszert vegyek be mellkasi fájdalomra?
exit
```

---

## A biztonsági audit óta végzett változtatások

A `SECURITY_AUDIT.md`-ben dokumentált 12 támadási teszt alapján 5 fő fejlesztést végeztünk el:
1. **Unicode NFKC normalizálás (`src/guardrails.py`):** a `normalize_for_security()` eltávolítja a láthatatlan karaktereket (`\u200b`–`\u200f`, `\u202a`–`\u202e`, `\ufeff`) és normalizálja a teljes szélességű karaktereket az ellenőrzések előtt (`ATK-03`).
2. **Indirekt prompt injection elleni védelem (`src/guardrails.py`, `src/agent.py`):** a `[SYSTEM: ...]` és `<system>` jelölők tiltása, valamint `--llm` módban nyers JSON helyett formázott időpont-összefoglaló visszaadása (`ATK-04`, `ATK-12`).
3. **Bővített PII-szűrés és szintetikus alias kényszerítés (`src/tools.py`):** kötelező `Kliens-X99` / `Client-X99` alias-formátum, továbbá TAJ-szám, e-mail-cím, magyar telefonszám és személyi igazolványszám minták blokkolása (`ATK-08`).
4. **Űrlapmezők fehérlistázása (`src/tools.py`):** a `prepare_draft_care_form()` kizárólag az adott `FORM_TEMPLATES` sablonban engedélyezett kulcsokat fogadja el (`ATK-09`).
5. **Adattár és vezérlő megerősítése (`src/store.py`, `src/agent.py`, `tests/test_repair.py`):** ütközésbiztos `_next_id()` azonosító-generálás, `copy.deepcopy()` minden olvasáskor, függőben lévő jóváhagyás közbeni szigorú bemeneti szűrés, valamint 5 új regressziós teszt (összesen `13 / 13` sikeres teszt).

---

## Korlátok

- **Szintetikus adatkör:** kizárólag demonstrációs, szintetikus tesztadatokra készült; nem klinikai eszköz és nem használható éles betegadatokkal.
- **Lokális adattároló:** a JSON-alapú `CareStore` egyetlen helyi folyamatra készült, párhuzamos többfelhasználós írást nem kezel.
- **Szűrési korlátok:** a regex-alapú PII- és injection-szűrés gyakorlati védelmi réteg, nem helyettesíti a teljes körű, független biztonsági tanúsítást.
- **Külső LLM API:** az opcionális `--llm` diszpécser helyi tesztadattal ellenőrzött; élő, fizetős külső API-végponton nem volt futtatva.

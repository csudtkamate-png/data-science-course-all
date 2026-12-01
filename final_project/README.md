# Késni fog-e a járat? — záró projekt

**Kérdés:** az indulás előtt 2 órával meg lehet-e mondani, hogy egy Delta-járat 15 percnél többet késik-e érkezéskor?
**Röviden az eredmény:** lásd [`osszefoglalo.md`](osszefoglalo.md); a terv és az állapot: [`projektterv.md`](projektterv.md).

## Fájlok

| Fájl | Tartalom | Futásidő |
|---|---|---|
| `01_eda.ipynb` | adat-előkészítés és EDA (csak a tanító időszakon, jan.–szept.) | ~30 s |
| `02_idojaras.ipynb` | repülőtéri időjárás letöltése (IEM ASOS/METAR), óránkénti tábla, időjárás-EDA, hipotézisvizsgálat | ~2 perc (az első futás a letöltés miatt ~10 perc) |
| `03_modell.ipynb` | modell-létra, költségalapú küszöb, diagnosztika, négy visszacsatolási kör, hangolás, szivárgás-ellenőrzés, záró teszt, sodródás, döntési kártya, perc-regresszió | ~15 perc |
| `osszefoglalo.md` | egyoldalas összefoglaló a kulcsábrákkal (`abrak/`) | |
| `eloadas_10perc.pdf` (`.md`) | **10 perces előadás**: 9 rész időkerettel, „Mondd el” pontok, a számok jelentése, ábrák, várható kérdések | |
| `eloadas_vazlat.md` | részletes, 19 diás előadás-vázlat: mit mondj, a számok és mit jelentenek, fogalomtár, várható kérdések | |
| `projektterv.md` | a projekt terve és állapota | |
| `requirements.txt` | a szükséges csomagok | |

## Futtatás

1. Csomagok:
   ```bash
   pip install -r requirements.txt
   ```
2. Adat: a Kaggle `usdot/flight-delays` adatsorból a `flights.csv`, `airports.csv` és `airlines.csv` a `data/` mappába kerüljön (kaggle.com → az adatsor oldala → Download, vagy a `kaggle` CLI-vel, saját API-kulccsal). A `data/` mappa nincs a repóban (`.gitignore`).
3. A notebookokat **sorrendben** kell futtatni, a `final_project` mappából; mindegyik a korábbi gyorsítótárára épít:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace 01_eda.ipynb
   ```
   ```bash
   jupyter nbconvert --to notebook --execute --inplace 02_idojaras.ipynb
   ```
   ```bash
   jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 03_modell.ipynb
   ```
   Az `02_idojaras.ipynb` állomásonként tölti le az időjárást a `data/weather_raw/` mappába (újrafuttatáskor nem tölt le újra), a `03_modell.ipynb` a hangolás eredményét a `data/tuning.pkl`-be menti.

## Szabályok, amelyekre a projekt épül

- **Csak a cutoffkor (az indulás előtt 2 órával) ismert jellemzők.** A `03_modell.ipynb` a záró teszt előtt kódban ellenőrzi, hogy egyetlen jellemző sem néz a cutoff utánra.
- **Időrendi split:** tanító + validáció jan.–szept., rés okt., zárolt teszt nov.–dec.; a teszt egyszer fut.
- **Előre rögzített mutatók és elfogadási szabály:** PR-AUC; egy változtatás csak akkor marad, ha mindhárom validációs hónapban javít, és az átlagos javulás nagyobb a hónapok közti szórásnál.

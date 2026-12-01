# Késni fog-e a járat? (10 perces előadás)

*Delta-járatok, 2015 · előrejelzés 2 órával az indulás előtt · `01_eda`, `02_idojaras`, `03_modell`*

**Időterv:** 9 rész, összesen kb. 10 perc. A *„Mondd el”* pontokat mondd ki; a *„Mit jelent”* a szám magyarázata, ha kérdezik vagy ha van rá idő.

---

## 1. A kérdés · 0:45

**Mondd el**
- Meg tudjuk-e mondani **2 órával az indulás előtt**, hogy egy Delta-járat **15 percnél többet késik** érkezéskor?
- Kinek jó: a légitársaság műveleti központjának. Előre átfoglalhatja a csatlakozó utasokat, és tartalék személyzetet jelölhet ki.
- Egy szabály végig érvényes: **csak az használható, ami 2 órával előtte már ismert.**
- A drágább hiba a **kihagyott késés**. Feltevésem: 4-szer annyiba kerül, mint egy téves riasztás.

---

## 2. Az adat · 1:00

**Mondd el**
- US DOT 2015 járatadat (Kaggle): a **Delta 875 881 járata**, plusz óránkénti **repülőtéri időjárás** 155 repülőtérről.
- A járatok **13,7%-a késik** 15 percnél többet.
- **Időrendi felosztás:**
  - **január–szeptember**: tanulás és validáció;
  - **október**: kimarad;
  - **november–december**: zárolt teszt, a végén **egyszer**.

**Mit jelent:** a modell mindig a múltból tanul, és a jövőt jósolja, mint élesben. A teszt adatot a fejlesztés közben nem láttam.

---

## 3. Mit mutat az adat? · 1:30

**Mondd el**
- **A késés továbbgyűrűzik.** Ha a gép előző járata korán érkezett, a következő **7%**-ban késik. Ha 60 percnél többet késett, **~80%**-ban.
- **A rossz idő 2–5-ször annyi késést okoz:** zivatarban 47%, hóban 48% késik (jó időben 12%). A legrosszabb napok fele havas nap volt.
- A késés **a nap folyamán felhalmozódik**: reggel 5%, este 6-kor 21%.

**Mit jelent:** a késés főleg az aznapi eseményeken múlik, nem a menetrenden. Ezért a döntő jellemző a gép előző járata és az időjárás lesz.

![A késés továbbgyűrűzése](abrak/tovagyuruzes.png)

---

## 4. Mit tudunk 2 órával előtte? · 1:00

**Mondd el**
- **A gép előző járata:** leszállt, a levegőben van, vagy még el sem indult, és mennyit késik.
- **A repülőterek az elmúlt órában:** hány járat késett az induló és a cél-repülőtéren.
- **Az időjárás** a legutóbbi mérésből: zivatar, hó, ónos eső, látótávolság.
- **Egy csapdát javítottam:** az adat a ténylegesen repült gépet mutatja, a gépcserék csak utólag látszanak (az ilyen járatok 82%-a késik). Ezeken a modell nem tanul. A teszt előtt **7 ellenőrzés** igazolja kódban, hogy egyik jellemző sem néz előre.

---

## 5. A modell-létra · 1:30

**Mondd el**
- Egyszerűtől a bonyolultig, ugyanazokon a validációs hónapokon. A mérce a **PR-AUC**: a véletlen szint 0,13, a tökéletes 1.
- **Csak a menetrendből: 0,21.** Ez rosszabb, mint a naiv „késett-e a gép előző járata” szabály (0,23).
- **A gép előző járatával: 0,42.** Ez a nagy ugrás.
- Egy **szándékosan csaló** modell (a saját, csak utólag ismert indulási késéssel) 0,83-at ér el. Ez mutatja, milyen a „túl jó” szám.

**Mit jelent:** a nyereség a jó jellemzőből jön, nem a bonyolult modellből. A hiperparaméter-hangolás semmit nem javított.

![Modell-létra](abrak/modell_letra.png)

---

## 6. Javítás lépésről lépésre · 1:00

**Mondd el**
- Új jellemző csak akkor maradt, ha **mindhárom validációs hónapban** javított, és többet, mint a hónapok közti szórás.
- **A repülőtér elmúlt órája:** +0,015 → **elfogadva**.
- **Időjárás a cutoffkor:** +0,016 → **elfogadva**.
- Egy **tökéletes** 2 órás időjárás-előrejelzés még +0,05-öt érne. Ennyit adna egy jó előrejelzés.

---

## 7. A záró teszt · 1:30

**Mondd el**
- November–december, 142 ezer járat, egyszer lefuttatva:
  - **végső modell: PR-AUC 0,52** [95% CI 0,44–0,59];
  - időjárás nélkül 0,48;
  - logisztikus regresszió 0,35;
  - naiv szabály 0,27;
  - véletlen 0,13.
- **Egy átlagos napon** (~2 300 járat): **154 késést előre jelez, 141-et kihagy**, 198 téves riasztás árán.
- A késések **52%-át** fogja meg, a riasztások **44%-a** valódi. A teszten is kalibrált.

**Mit jelent:** kb. négyszer jobb a véletlennél, és minden egyszerűbb megoldásnál egyértelműen jobb (az intervallumok nem fednek át).

![Záró teszt](abrak/teszt_eredmeny.png)

---

## 8. Mit érünk vele? · 1:00

**Mondd el**
- **Döntés:** ahol a késés valószínűsége legalább 20%, a műveleti központ előre beavatkozik.
- **Megtakarítás:** 4:1 költségaránynál **36%** a semmittevéshez képest. Ha a téves riasztás olcsóbb vagy drágább, 26–48%.
- **Mérőszám:** heti találati arány és a lekésett csatlakozások költsége.
- **Kill-kritérium:** 4 hetes próba után leállítjuk, ha a találati arány 30%, vagy a megfogott késések aránya 35% alá esik.

---

## 9. Korlátok és tanulság · 0:45

**Mondd el**
- **A legrosszabb napokat alulbecsli:** 19%-ot jósol a valós 28% helyett. Még a következő 2 óra ismeretével is csak 22% lenne, tehát ez a **2 órás horizont korlátja**: a rossz nap órákkal később alakul ki.
- **Hány percet késik?** Ez sokkal nehezebb: a modell csak a nagyságrendet adja (R² = 0,18).
- **Tanulság:**
  - a jó jellemző többet ér a bonyolult modellnél;
  - a „túl jó” szám gyanús;
  - az időrend és az egyszeri teszt teszi hihetővé a 0,52-t.

---

### Ha kérdezik (nem kell elmondani)

- **PR-AUC:** mennyire jól sorolja a modell a késő járatokat a többi elé. A véletlen szint a késési arány (0,13), a tökéletes 1.
- **Precision / recall:** a riasztások hány %-a valódi (44%) / a késések hány %-át fogjuk meg (52%).
- **Honnan tudod, hogy nincs szivárgás?** 7 kódban futó ellenőrzés a teszt előtt; a gépcserés sorok nélkül is ugyanannyi az eredmény; a csaló kontrollmodell mutatja, milyen lenne a szivárgás (0,83).
- **Miért jobb a teszt (0,52), mint a validáció (0,45)?** A végső modell a teljes tanító adaton tanult (a validáció csak mintán), és télen a hó jól látszik a mérésekből. A validációs becslés a teszt intervallumán belül van.
- **Miért nem bonyolultabb modell?** A hangolás sem javított; a nagy ugrás a jellemzőkből jött (0,21 → 0,42).

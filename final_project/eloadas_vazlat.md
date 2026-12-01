# Előadás-vázlat: Késni fog-e a járat?

Diánként: **mit mondj**, a **számok**, és **mit jelent** a szám. Minden szám a lefuttatott notebookokból van (`01_eda`, `02_idojaras`, `03_modell`). Az ábrák az `abrak/` mappában és a notebookokban vannak.

---

## Egy percben (ha csak ennyi időd van)

- **Kérdés:** az indulás előtt 2 órával meg tudjuk-e mondani, hogy egy Delta-járat 15 percnél többet késik-e érkezéskor?
- **Válasz:** igen, használható mértékben. A modell a késések **kb. felét (52%) előre jelzi**, és a riasztásai közül **minden második-harmadik valódi (44%)**. Véletlenszerű tippeléshez képest kb. **négyszer jobb** (PR-AUC 0,52 a 0,13-as alapszint helyett).
- **Mi számít a legtöbbet:** hol tart **a gép előző járata** (leszállt, a levegőben van, vagy még el sem indult), és a **cutoffkori időjárás** (főleg a hó és a zivatar). A menetrend önmagában szinte semmit nem ér.
- **Üzleti érték:** ha egy kihagyott késés 4-szer annyiba kerül, mint egy téves riasztás, a modell **36%-kal csökkenti a költséget** a semmittevéshez képest.
- **Korlát:** a legrosszabb napokat alulbecsli, és ez a 2 órás horizont korlátja: azt, ami a cutoff után órákkal alakul ki, nem lehet előre látni.

---

## 1. dia: A kérdés és miért fontos

- **Kérdés:** 2 órával az indulás előtt megjósolni, hogy a járat **15 percnél többet késik-e** érkezéskor.
- **Kinek jó?** A légitársaság műveleti központjának: előre átfoglalhatja a csatlakozó utasokat, tartalék személyzetet jelölhet ki. Az utasnak: értesítés, másik csatlakozás.
- **Miért 2 óra?** Ennyi idő kell a beavatkozáshoz. Ez a projekt legfontosabb szabálya: **csak az lehet jellemző, ami ekkor már ismert** (ezt hívom *cutoff*-nak).
- **Miért 15 perc?** Ez az amerikai hivatalos késés-definíció.
- **Melyik hiba drágább?** A **kihagyott késés** (lekésett csatlakozás, kártérítés, továbbgyűrűző késés). Feltevés: 4-szer drágább, mint egy téves riasztás.

---

## 2. dia: Az adat

- **US DOT 2015 Flight Delays** (Kaggle): 5,8 millió járat, ebből a **Delta 875 881 járata** (15,1%).
- **Miért a Delta?** Kezelhető méret, és megvan a **gépek teljes útja** (a lajstromjel szerint), ami a késés továbbgyűrűzéséhez kell.
- **Plusz:** óránkénti **repülőtéri időjárás** (Iowa Environmental Mesonet, METAR), 155 repülőtérre, 1,68 millió mérés.
- **Split (időrendben!):**
  - tanító és validáció: **január–szeptember**;
  - **október kimarad** (rés): ebben a hónapban a repülőtér-kódok számok, nem betűkódok;
  - **zárolt teszt: november–december**, egyszer, a legvégén.
- **Mit jelent:** a modell mindig a múltból tanul, és a jövőt jósolja, mint élesben. A teszt adatot a fejlesztés közben nem láttuk.

---

## 3. dia: EDA, mit mutat az adat? (`01_eda.ipynb`)

- **A célváltozó:** a tanító időszakban a járatok **13,7%-a késik** 15 percnél többet. A tipikus járat korábban érkezik (medián −7 perc), de a késéseknek hosszú farka van (a járatok 1%-a több mint 156 percet késik).
  - **Mit jelent:** kiegyensúlyozatlan osztályok, ezért a sima pontosság (accuracy) félrevezető, a fő mutató a **PR-AUC**.
- **A késések okai** (a késett percek szerint): légitársaság 37%, **késve érkező gép 30%**, légtér-rendszer 25%, időjárás 9%.
- **Napszak:** reggel 5-kor 5%, este 6-kor **21%** késik: a késés a nap folyamán felhalmozódik.
- **Hónapok:** február 18,9%, szeptember 8,9%.
- **Ünnepek:** maguk az ünnepnapok nyugodtak (5–6%), a körülöttük lévő utazási napok rosszak (28–33%).
- **Repülőterek:** a zsúfolt északkeleti repülőterek a legrosszabbak (LaGuardia 23%, Boston 21%, JFK 21%), Atlanta átlagos (13%).

---

## 4. dia: A legfontosabb felfedezés, a késés továbbgyűrűzik

- Ha a gép **előző járata korán érkezett**, a következő járata csak **7%**-ban késik.
- Ha az előző járat **60 percnél többet késett**, a következő **78–80%**-ban késik.
- A **fordulóidő tompít:** késett előző járat után 10–40 perces fordulónál 78%, 90 perc fölött már csak 24–29% késik.
- **Mit jelent:** a projekt legerősebb jele a gép előző járata. De csak annyit használhatunk belőle, amennyi **2 órával az indulás előtt ismert**.

![](abrak/tovagyuruzes.png)

---

## 5. dia: Az időjárás (`02_idojaras.ipynb`)

- Rossz időben **2–5-ször annyi járat késik**: az induló repülőtéren zivatarban 47,5% (jó időben 12,3%), hóban 47,8%, ónos esőben 58%.
- **Hipotézisvizsgálat:** a zivatar hatása **+35 százalékpont [95% CI: +31; +39]**.
  - Napi blokk-bootstrappal számoltam, mert egy viharban a járatok nem függetlenek. A sima z-próba túl magabiztos lenne.
  - **Bonferroni-korrekció:** 8 hipotézist teszteltem egyszerre, de a korrekció után is mind szignifikáns.
- **Meglepetés:** a legrosszabb napok fele **havas** nap, nem zivataros. Ezért a hó is jellemző lesz, nem csak a zivatar.

![](abrak/idojaras_hatas.png)

---

## 6. dia: A jellemzők, mit tudunk 2 órával az indulás előtt?

- **Menetrend:** az indulás órája, a hét napja, a távolság, a repülőtér és az útvonal korábbi késési aránya, és hány nap van a legközelebbi ünnepig.
- **A gép előző járata a cutoffkor**, négy állapot:
  - **leszállt:** ismerjük a tényleges késését;
  - **a levegőben:** csak az indulási késését ismerjük;
  - **még el sem indult:** tudjuk, hogy legalább ennyit késik;
  - **nem ismert:** a gép napi első útja, vagy szabálytalan a lánca.
- **Tartalék (slack):** a tervezett fordulóidő mínusz az ismert késés.
- **Repülőterek az elmúlt órában:** hány járat indult vagy érkezett késve az induló és a cél-repülőtéren.
- **Időjárás:** a cutoff előtti utolsó teljes óra mérése mindkét repülőtéren, plusz hány nagy repülőtéren van zivatar vagy hó.
- **A hónap szándékosan nem jellemző:** a teszt hónapjai (november, december) nincsenek a tanító adatban, a modell nem tudna mit kezdeni velük.

---

## 7. dia: Egy rejtett szivárgás, és a javítása

- **A csapda:** az adatban a lajstromjel a **ténylegesen repült** gépet mutatja, nem a 2 órával előtte tervezettet. Gépcserénél az új gép előző járata akár a mi indulásunk *után* érkezik.
- **Számokkal:** 3 839 ilyen járat, ezek **82%-a késik**; további 11 475 járatnál a gép máshonnan jött (23% késik). Ez csak utólag derül ki.
- **A javítás:** a modell ezeken a sorokon **nem tanul**. A kiértékelésben benne maradnak, „ismeretlen előző járat” állapottal.
- **Bizonyíték:** a záró teszten a szabálytalan sorokkal és nélkülük is 0,521 a PR-AUC, tehát a modell már nem „nyer” rajtuk.
- **Szivárgás-ellenőrzés:** a notebook a teszt előtt **7 állítást** ellenőriz kódban (nincs utólagos oszlop, az időjárás-óra a cutoff előtt zárul le stb.). Mind igaz.

---

## 8. dia: A modell-létra (`03_modell.ipynb`, 5. fejezet)

- **Az elv:** egyszerűtől a bonyolultig, mindenkinek ugyanazokon a foldokon (július, augusztus, szeptember).
- **PR-AUC (a validációs hónapok átlaga):**
  - alapráta (mindenkinek ugyanaz a valószínűség): **0,125**
  - naiv szabály, az útvonal múltbeli késési aránya: 0,173
  - naiv szabály, „késett-e a gép előző járata”: **0,231**
  - csak a menetrend: logisztikus regresszió 0,208, Random Forest 0,212, XGBoost 0,209
  - logisztikus regresszió + a gép előző járata: 0,308
  - **XGBoost + a gép előző járata: 0,417**
  - szándékosan hibás kontroll (a saját indulási késéssel, ami csak utólag ismert): 0,827
- **Mit jelent:**
  - **A menetrend önmagában kevés:** a naiv szabályt sem veri. A késés a nap aznapi alakulásán múlik.
  - **A gép előző járata megduplázza a teljesítményt.** Itt a fa (XGBoost) messze veri a lineáris modellt, mert az állapot és a késés **kölcsönhatását** a lineáris modell nem tudja leírni.
  - **A kontroll 0,83-as „túl jó” száma** megmutatja, hogy néz ki a szivárgás: ha egy szám túl jó, gyanús.

![](abrak/modell_letra.png)

---

## 9. dia: A mutatók és a küszöb (6. fejezet)

- **PR-AUC:** mennyire jól rangsorolja a modell a késő járatokat a nem késők elé. A véletlen szint a késési arány (~0,13), a tökéletes 1.
- **Küszöb:** hol mondjuk ki, hogy „késni fog”. A **költség dönti el:** 4:1 aránynál a legolcsóbb küszöb **0,20** (2:1-nél 0,34, 8:1-nél 0,11).
- **A küszöbnél a validáción:** a járatok 14%-ára riaszt, a késések 43%-át fogja meg, és a riasztások 38%-a valódi.
- **Miért nem a pontosság?** A „senki sem késik” modell pontossága 87%, a mi modellünké a küszöbnél 84%. A pontosság szerint a semmittevés nyerne, pedig az egyetlen késést sem fog meg. Ezért **kiegyensúlyozott pontosságot** használok (0,67).

---

## 10. dia: Diagnosztika, hol hibázik? (7. fejezet)

- **Kalibrált:** ha a modell 20%-ot mond, tényleg kb. 20% késik (a legnagyobb eltérés a decilisekben 2,5 százalékpont).
- **Mely késéseket fogja meg?** A „késve érkező gép” okúak **75%-át**, a légtér-rendszer miattiaknak csak **25%-át**.
  - **Mit jelent:** a modell a késés-láncot látja, a hirtelen repülőtéri vagy légtéri gondokat (vihar, forgalomkorlátozás) kevésbé.
- **A rossz napokat alulbecsli:** a legrosszabb 10% napon 16% a jóslat, a valóság 28%.
- **Ebből a hipotézis:** hiányzik a repülőterek és a hálózat pillanatnyi állapota, és az időjárás. Ezt próbáltam ki a visszacsatolási körökben.

---

## 11. dia: Visszacsatolási körök (8. fejezet)

- **A szabály (előre rögzítve):** egy új jellemző csak akkor marad, ha **mindhárom validációs hónapban** javít, és a javulás **nagyobb, mint a hónapok közti szórás**.

| Kör | Mit adtam hozzá | Eredmény (PR-AUC) | Döntés |
|---|---|---|---|
| 1. | az induló repülőtér az elmúlt órában | **+0,015** | elfogadva |
| 2. | a cél-repülőtér az elmúlt órában | +0,005 | elfogadva |
| 2. | a teljes hálózat késései | +0,002, egy hónapban ront | elvetve |
| 3. | **időjárás a cutoffkor** | **+0,016** | elfogadva |
| 3. | „tökéletes” időjárás (felső korlát) | +0,067 | csak összevetés |
| 4. | havazás a hálózaton | +0,001 | elfogadva |
| 4. | törlések, 2. lépcsős korrekció | ±0,002 | elvetve |

- **Mit jelent a „tökéletes időjárás”?** Ha pontosan tudnánk, milyen lesz az idő az indulás és az érkezés órájában, a modell még **+0,05**-tel jobb lenne. Ennyit érne egy jó 2 órás repülőtéri előrejelzés.

![](abrak/idojaras_erteke.png)

---

## 12. dia: Miért nem javult a rossz napok szintje? (8.4 fejezet)

- **A rés valódi:** szimulációval ellenőriztem. Egy tökéletesen kalibrált modellnél a legrosszabb napokon a rés eltűnne (19,8% kontra 20,0%), nálunk 19,4% kontra 28,1%.
- **Jó sorrend, összenyomott szóródás:** a modell jól rangsorolja a napokat (korreláció 0,93), de a rossz napokon túl keveset, a jó napokon túl sokat mond (meredekség 1,69).
- **A döntő érv:** egy szándékosan szivárgó modell, amely **ismeri a cutoff utáni 2 óra késéseit**, is csak 21,9%-ot jósolna.
- **Mit jelent:** a rés **nem modellezési hiba, hanem a 2 órás horizont korlátja.** A rossz nap nagy része órákkal később, a láncreakcióban alakul ki. Ezt csak egy óránként frissülő jóslat tudná követni.

![](abrak/rossz_napok.png)

---

## 13. dia: Hangolás (9. fejezet)

- **Véletlen keresés** 20 beállítással. A felület lapos: a legjobb 5 beállítás között nincs érdemi különbség.
- **Három új mintán ellenőrizve:** a hangolt beállítás csak egyszer ment át a szabályon, ezért **az alapbeállítás marad**.
- **Ami számít, az az adat mennyisége:** a teljes tanító adat a 150 ezres minta helyett **+0,008**, mindhárom hónapban.
- **Mit jelent:** a nyereség a jó jellemzőkből jön, nem a beállítások csavargatásából (ugyanez volt a tanulság a 4. háziban is).

---

## 14. dia: A záró teszt, egyszer (10. fejezet)

- **November–december:** 142 426 járat, a késési arány 12,6%.
- **PR-AUC (95%-os intervallum, napi blokk-bootstrappal):**
  - **végső modell: 0,521 [0,442; 0,586]**
  - ugyanez időjárás nélkül: 0,479; az időjárás hozzájárulása **+0,03 … +0,05**
  - logisztikus regresszió: 0,347
  - naiv „előző járat” szabály: 0,270
  - alapráta: 0,126
- **Mit jelent:** a végső modell minden összevetett modellnél egyértelműen jobb, az intervallumok nem fednek át. A teszten is **kalibrált** (a legnagyobb eltérés 1,4 százalékpont).
- **A gyakorlatban, egy átlagos napon** (~2 335 Delta-járat, 0,20-as küszöb):
  - **154 késést előre jelez**;
  - **141 késést kihagy**;
  - mindezt **198 téves riasztás** árán.
- **A legkockázatosabb 10%:** ha a műveleti központ csak a járatok tizedét tudja átnézni, ott **minden második járat (54,5%) valóban késik**.

![](abrak/teszt_eredmeny.png)

---

## 15. dia: Mit használ a modell?

- A legfontosabb jellemzők sorrendben:
  1. **tartalék** (fordulóidő − ismert késés);
  2. **„az előző járat még el sem indult”**;
  3. **hó az induló repülőtéren**;
  4. az előző járat a levegőben van;
  5. az előző járat ismert késése;
  6. zivatar az induló repülőtéren.
- A menetrendből csak az útvonal múltbeli késési aránya kerül a top 10-be.
- **Mit jelent:** a késés **aznapi dinamika**, nem a menetrend tulajdonsága.

---

## 16. dia: Sodródás és döntési kártya

- **Sodródás:** a modell rangsoroló képessége a téli teszthónapokban sem romlik (a PR-AUC minden hónapban 3,2–4,3-szorosa az alaprátának). A **szintet** viszont a csendes hónapokban 12–15%-kal túlbecsüli, ezért élesben a küszöböt havonta érdemes újrakalibrálni.
- **Döntési kártya:**

| | |
|---|---|
| **Mit teszünk?** | Ahol a valószínűség legalább 0,20, a műveleti központ előre átfoglalja a szoros csatlakozású utasokat, és tartalék személyzetet jelöl ki. |
| **Mit nyerünk?** | 4:1 költségaránynál napi 1 181 helyett **761 költségegység: 36% megtakarítás** (2:1-nél 26%, 8:1-nél 48%). Mindenhol beavatkozni (2 040) drágább, mint semmit sem tenni. |
| **Mérőszám** | heti találati arány, a megfogott késések aránya, a lekésett csatlakozások költsége |
| **Kill-kritérium** | 4 hetes próba után leállítjuk, ha a találati arány 30%, vagy a megfogott késések aránya 35% alá esik (a teszten 44% és 52%). |

---

## 17. dia: Mellékkérdés, hány percet késik? (11. fejezet)

- **Sokkal nehezebb:** a legjobb modell az eltérések kb. ötödét magyarázza (R² = 0,18), a nagy (2 óránál hosszabb) késésekre is csak néhány tíz percet jósol.
- **Az MAE csapdája:**
  - A járatok **72%-a 0 perces** (időben vagy korán érkezik), ezért a semmitmondó „mindig 0 perc” jóslat MAE-je is erős (9,3 perc a teszten).
  - Az MAE szerint legjobb modell (log cél, 8,5 perc) az **összes késett percnek csak a harmadát** jósolja.
  - Az előre rögzített mutatót nem cseréltem le utólag, de kimondom, hogy itt az RMSE és az összeg a jobb mérce.
- **A használható percmodell:** a nyers percre tanított XGBoost (R² 0,18) a **teljes késés-terhelést pontosan becsli** (100%), ami tervezésre jó.
- **Bizonytalansági sáv (80%):** összességében túl óvatos (89–90%-ot fed le), a késő járatoknál viszont csak 32–38%-ot. A percekre a modell megbízható ígéretet nem tud adni.

---

## 18. dia: Korlátok

1. **Csak egy év adat:** a téli ünnepek (hálaadás, karácsony) csak a tesztben szerepelnek.
2. **Rekonstruált állapot:** a cutoffkori állapotot a tényleges időkből raktam össze. A valóságban az adatok percekkel később érkeznek, ezért kissé optimista.
3. **Felismerhetetlen gépcsere:** azt a gépcserét, ahol a cseregép időben odaér, az adat nem mutatja.
4. **Feltevések:** a 4:1 költségarány feltevés; az időjárás a cutoffkor *megfigyelt* érték, nem előrejelzés.
5. **Rossz napok:** továbbra is alulbecsültek; ez a 2 órás horizont korlátja.

---

## 19. dia: Tanulságok (zárás)

- **A legtöbbet a jó kérdés és a jó jellemző ér,** nem a modell bonyolultsága: a gép előző járata megduplázta a teljesítményt, a hangolás semmit nem adott.
- **A „túl jó” szám gyanús:** a 0,83-as kontroll és a gépcsere-szivárgás is ezt mutatta. Mindig meg kell kérdezni, hogy ezt tényleg tudnám-e a jóslás pillanatában.
- **Időrend, előre rögzített szabályok, egyszeri teszt:** ezért hihető a 0,52.
- **Az eredmény egy döntést szolgál:** a döntési kártya szerint a modell 36%-kal csökkenti a költséget.

---

## Fogalomtár (ha kérdezik)

- **Cutoff:** a jóslás pillanata, az indulás előtt 2 órával. Csak az ekkor ismert adat használható.
- **PR-AUC:** a precision–recall görbe alatti terület. Azt méri, mennyire jól sorolja a modell a késő járatokat a többi elé. A véletlen szint a késési arány (~0,13), a tökéletes 1.
- **Precision (találati arány):** a riasztások hány százaléka valódi késés.
- **Recall (megfogott arány):** a késések hány százalékát jelezte előre a modell.
- **Kiegyensúlyozott pontosság:** a későkön és a nem későkön elért találati arány átlaga. Nem csalja meg a kiegyensúlyozatlanság.
- **Kalibráció:** ha a modell 30%-ot mond, tényleg 30% késik-e.
- **Fold:** egy validációs hónap. A modell az előtte lévő hónapokon tanul, és ezt a hónapot jósolja.
- **Szivárgás (leakage):** olyan információ a modellben, ami a jóslás pillanatában még nem ismert. „Túl jó” eredményt ad, élesben nem működik.
- **Napi blokk-bootstrap:** a bizonytalanságot úgy becsüljük, hogy a napokat (nem az egyes járatokat) mintavételezzük újra, mert egy napon belül a járatok együtt mozognak.
- **Célkódolás:** egy kategória (például útvonal) helyett a múltbeli késési aránya. Csak a tanító részből számolható, különben szivárgás.

---

## Várható kérdések és rövid válaszok

- **„Miért nem neurális háló vagy több modell?”** A létrán a jellemzők adták a nagy ugrást (0,21 → 0,42), a modelltípus csak kicsit (RF és XGBoost a menetrenden egyforma). A hangolás sem javított, ezért egy bonyolultabb modell várhatóan keveset adna.
- **„Honnan tudod, hogy nincs szivárgás?”** A teszt előtt 7 ellenőrzés fut kódban; a szivárgó kontrollmodell (0,83) mutatja, hogyan nézne ki; a gépcserés sorok nélkül is ugyanannyi az eredmény.
- **„Miért jobb a teszt (0,52), mint a validáció (~0,45)?”** A végső modell a teljes tanító adaton tanult (a validáció csak 150 ezres mintán), ez önmagában +0,008. A téli hónapokban pedig a hó jól látszik a cutoffkori mérésből. A teszt az intervallumon belül van.
- **„Miért nem 1 vagy 3 órával előtte?”** A 2 óra üzleti döntés (ennyi idő kell a beavatkozáshoz). Rövidebb horizonton a modell jobb lenne (ezt mutatja a szivárgó korlát is), hosszabbon gyengébb.
- **„Mennyibe kerül egy téves riasztás?”** Ezt nem tudjuk, a 4:1 feltevés. Ezért néztem 2:1 és 8:1 arányt is; a megtakarítás 26 és 48% között van.
- **„Működne más légitársaságra?”** A módszer igen, de újra kellene tanítani; a Delta-hálózat (atlantai központ) sajátos.

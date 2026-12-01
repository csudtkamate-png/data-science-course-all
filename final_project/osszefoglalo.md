# Késni fog-e a járat? Előrejelzés 2 órával az indulás előtt

**Adat:** US DOT 2015 Flight Delays (Kaggle `usdot/flight-delays`), a Delta 875 881 járata, plusz óránkénti repülőtéri időjárás (Iowa Environmental Mesonet, ASOS/METAR). **Cél:** az indulás előtt 2 órával megjósolni, hogy egy járat 15 percnél többet késik-e érkezéskor (a tanító időszakban a járatok 13,7%-a). Részletek, kód és minden szám: `01_eda.ipynb`, `02_idojaras.ipynb`, `03_modell.ipynb`.

**Hipotézis.** A késés nagy része nem a menetrenden, hanem a nap aznapi alakulásán múlik: a gép előző járatának késése továbbgyűrűzik, és a rossz időjárás ezt felerősíti. Ezért a döntő jellemzők azok lesznek, amelyek a cutoffkor (indulás − 2 óra) már látszanak: hol tart a gép előző járata, mennyit késik, mi történt az elmúlt órában a repülőtereken, és milyen az idő.

**Fő változók és amit az adat mutat.** A késett percek 37%-a légitársasági ok, 30%-a késve érkező gép. Ha a gép előző járata 60 percnél többet késett, a következő járata 78–80%-ban késik, és a hosszabb fordulóidő tompít (10–40 perc: 78%, 90 perc fölött: 24–29%). Zivatarban, hóban és ónos esőben 2–5-ször annyi járat késik, mint jó időben, és a legrosszabb napok fele havas nap.

![Továbbgyűrűzés](abrak/tovagyuruzes.png)
![Időjárás](abrak/idojaras_hatas.png)

**Módszer.** Időrendi split: tanító és validáció január–szeptember (három havi validációs blokk, kiterjesztett ablakkal), október rés, november–december zárolt teszt, egyszer. A mutatókat előre rögzítettem: PR-AUC; mellette kiegyensúlyozott pontosság, konfúziós mátrix, a legkockázatosabb 10% találati aránya és egy 4:1 költségarányból számolt küszöb. Elfogadási szabály: egy változtatás csak akkor marad, ha mindhárom validációs hónapban javít, és az átlagos javulás nagyobb a hónapok közti szórásnál. Csak a cutoffkor ismert jellemzők; ezt a notebook a teszt előtt kódban ellenőrzi. Egy rejtett szivárgást (a lajstromjel a ténylegesen repült gépet mutatja, a gépcserék csak utólag látszanak) javítottam: a modell a szabálytalan láncokon nem tanul.

![Modell-létra](abrak/modell_letra.png)

**Visszacsatolási körök.** A repülőterek elmúlt órás késései (+0,015), a cél-repülőtér (+0,005) és a cutoffkori időjárás (+0,016) mind átment a szabályon. Egy *tökéletes* 2 órás időjárás-előrejelzés még +0,05-öt érne (felső korlát). A hiperparaméter-hangolás három mintán sem javított; a teljes tanító adat a 150 ezres minta helyett igen (+0,008).

![Az időjárás értéke](abrak/idojaras_erteke.png)

**Eredmény a teszten (egyszer).** PR-AUC **0,521 [95% CI 0,442–0,586]** (napi blokk-bootstrap); időjárás nélkül 0,479, logisztikus regresszióval 0,347, a naiv „késett-e a gép előző járata” szabállyal 0,270, alaprátával 0,126. A 0,20-as küszöbnél a modell a járatok 15%-ára riaszt, a késések **52%-át** fogja meg, és a riasztások 44%-a valódi. A teszten is kalibrált, és a rangsor a téli hónapokban sem sodródik el.

![Záró teszt](abrak/teszt_eredmeny.png)

**Döntési kártya.** *Mit teszünk:* a 0,20 fölötti járatoknál a műveleti központ előre átfoglalja a szoros csatlakozású utasokat, és tartalék személyzetet jelöl ki. *Mit nyerünk:* 4:1 költségaránynál a napi költség 36%-kal kisebb, mint semmittevéssel (2:1-nél 26%, 8:1-nél 48%). *Mérőszám:* heti találati arány, megfogott késések aránya, a lekésett csatlakozások költsége. *Kill-kritérium:* 4 hetes próba után leállítjuk, ha a találati arány 30%, vagy a megfogott késések aránya 35% alá esik.

**A rossz napok.** A legrosszabb 10% napon a modell 19%-ot jósol a tényleges 28% helyett. A napokat jól rangsorolja (r = 0,93), de a szóródásukat összenyomja. Még a cutoff utáni 2 óra késéseinek (szándékosan szivárgó) ismeretével is csak 22% lenne: a rés a 2 órás horizont korlátja, nem modellezési hiba.

![Rossz napok](abrak/rossz_napok.png)

**Hány percet késik?** Ez sokkal nehezebb: a legjobb modell R²-je 0,18, a nagy késéseket egyik modell sem látja előre, és az előre rögzített MAE itt félrevezető, mert a járatok 72%-a 0 perces, így a „0 perc” jóslat is erős. A percbecslés legfeljebb a teljes késés-terhelés tervezésére jó (a nyers XGBoost összege pontos).

**Korlátok.** Csak egy év adat, a téli ünnepek csak a tesztben szerepelnek; a cutoffkori állapotot a tényleges időkből rekonstruáltam (a valóságban percekkel később érkezik); a felismerhetetlen gépcseréket az adat nem mutatja; a 4:1 költségarány feltevés; az időjárás a cutoffkor *megfigyelt*, nem előrejelzett érték.

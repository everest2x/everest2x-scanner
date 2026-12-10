# everest2x-scanner
A dokumentáció tartalmazza:
- A scanner feladatát és helyét az Everest2X rendszerben.
- A megnyitás módját és a főalkalmazással való kapcsolatát.
- A kamera inicializálását és működését.
- A QR-kód beolvasásának teljes folyamatát.
- A # karakter kezelésének elsőbbségét.
- A HTTP és HTTPS címek feldolgozásának szabályait.
- A normál és az event-id üzemmód közötti különbséget.
- A postMessage kommunikációt és az átadott adatok szerkezetét.
- A hibakezelést, megszakítást és automatikus bezárást.
- A fontos függvények és változók szerepét.
- A későbbi módosításoknál figyelembe veendő szempontokat.
Everest2X Scanner – Részletes műszaki dokumentáció
Rendszer: Everest2X
Modul: Külső QR-kód olvasó (Scanner)
Fájl: scanner.html
Technológia: HTML, CSS, JavaScript, html5-qrcode
Kommunikáció: JavaScript window.postMessage()
Dokumentáció célja: A működés, az adatfeldolgozás és a rendszerkapcsolatok teljes körű rögzítése későbbi karbantartáshoz és továbbfejlesztéshez.

1. A scanner feladata és helye a rendszerben
Az Everest2X Scanner egy önálló HTML-oldalként működő külső QR-kód olvasó.

Feladata, hogy a telefon vagy más eszköz kamerájával beolvassa a QR-kódot, feldolgozza annak tartalmát, majd a megfelelő adatot visszaküldje annak az Everest2X alkalmazásnak, amelyből a scanner elindult.

A scanner nem végez közvetlen szerverkommunikációt, nem olvas és nem ír Google Táblázatot, és nem hajtja végre az ellenőrzőpontokhoz kapcsolódó üzleti logikát.

Ezeket a feladatokat az Everest2X főalkalmazás végzi.

A scanner kizárólag a következő feladatokat látja el:
1. Kamera elérése és inicializálása.
2. QR-kód felismerése.
3. A beolvasott szöveg feldolgozása.
4. A megfelelő azonosító továbbítása a főalkalmazásnak.
5. A scanner bezárása.
A scanner így egy különálló, de a főalkalmazással szorosan együttműködő modul.
2. A scanner meghívása
A scannert az Everest2X főalkalmazás nyitja meg egy külön böngészőablakban vagy felugró ablakban.

A scanner működésének alapfeltétele, hogy rendelkezésre álljon a megnyitó ablak, vagyis a window.opener objektum.

A scanner ezt a checkOpenedFromApp() függvénnyel ellenőrzi.

Ha a scanner nem az Everest2X alkalmazásból indult:
- Tájékoztató hibaüzenetet jelenít meg.
- Letiltja a kamera indítását.
- Nem engedi az önálló QR-kód beolvasást.
Ez azért fontos, mert a scanner eredménye egy másik ablaknak kerül továbbításra. Önálló megnyitás esetén nem lenne olyan fogadó alkalmazás, amely feldolgozza a beolvasott adatot.
Üzemmódok
A scanner két üzemmódot támogat.

1. Normál Everest2X Scanner

Alapértelmezett üzemmód. A QR-kód feldolgozott tartalmát a főalkalmazás qrText mezőjében adja vissza.

2. Everest2X-ID Scan

A scanner akkor kapcsol erre az üzemmódra, ha az URL-ben a következő paraméter szerepel:

mode=event-id

Ebben az esetben:
- A fejléc „Everest2X-ID Scan” feliratú lesz.
- A böngészőlap címe is megváltozik.
- A tájékoztató szöveg az adminisztrációs alkalmazásra utal.
- A visszaküldött adat mezőneve decodedText lesz.
A két üzemmód közötti különbség tehát elsősorban az adatot fogadó főalkalmazás elvárásaihoz igazodik.

A QR-kód tartalmának feldolgozási szabályai mindkét üzemmódban azonosak.
3. A kamera inicializálása
A scanner a html5-qrcode JavaScript-könyvtárat használja.

A könyvtár külső forrásból töltődik be:

https://unpkg.com/html5-qrcode

A kamera indítását a startScanner() függvény végzi.

A folyamat lépései:
1. Ellenőrzi, hogy a scanner az Everest2X alkalmazásból indult-e.
2. Ellenőrzi, hogy nem fut-e már egy másik beolvasási folyamat.
3. Előkészíti a felhasználói felületet.
4. Lekéri az elérhető kamerákat a Html5Qrcode.getCameras() függvénnyel.
5. Elsődlegesen a hátlapi kamerát keresi.
6. Ha a kamera neve alapján nem található hátlapi kamera, az utolsó elérhető kamerát választja.
7. Létrehozza a scanner példányát.
8. Elindítja a QR-kód felismerést.
A használt kamera beállításai:
- Képkockasebesség: 10 FPS.
- QR-olvasási terület: 250 × 250 pixel.
A kamera indításakor a felhasználói felület tájékoztató üzenetet jelenít meg.

A sikeres inicializálás után a scanner várja a QR-kód beolvasását.
4. A QR-kód beolvasásának folyamata
A QR-kód sikeres felismerésekor a html5-qrcode meghívja a startScanner() függvényben megadott visszahívási függvényt.

Ennek paramétere:

decodedText

Ez tartalmazza a QR-kódban tárolt eredeti szöveget.

A sikeres beolvasáskor:
1. Ellenőrzi, hogy a scanner még aktív-e.
2. Leállítja a további beolvasás lehetőségét.
3. Törli a beolvasási figyelmeztetés időzítőjét.
4. Frissíti a gombok állapotát.
5. Sikeres beolvasást jelző üzenetet jelenít meg.
6. Elindítja a QR-kód tartalmának feldolgozását.
A további feldolgozás központi eleme a processedQrText változó.

Ez tartalmazza azt a végleges szöveget, amelyet a scanner visszaküld a főalkalmazásnak.
5. A QR-kód tartalmának feldolgozása
Ez a scanner egyik legfontosabb része.

A QR-kódok különböző tartalmúak lehetnek. Előfordulhat, hogy közvetlen azonosítót, webcímet vagy speciális ellenőrzőpont-azonosítót tartalmaznak.

Ezért a beolvasott szöveg feldolgozása három egymást követő feltétel alapján történik.
5.1. Első feltétel: a # karakter vizsgálata
A program először megvizsgálja, hogy a beolvasott szöveg tartalmaz-e # karaktert.

A vizsgálat:

rawQrText.indexOf("#")

Ha a karakter megtalálható, a program kizárólag az utána következő szövegrészt tartja meg.

Példa:

Eredeti QR-tartalom:

https://everest2x.webnode.page/#E2X7K9M4P2

Továbbított érték:

E2X7K9M4P2

Ez a szabály elsőbbséget élvez minden további feldolgozással szemben.

Ennek oka, hogy a # utáni rész az Everest2X speciális ellenőrzőpont-azonosítóját tartalmazhatja.

A program tehát nem próbálja URL-ként tovább feldolgozni az ilyen tartalmat.
5.2. Második feltétel: HTTP és HTTPS webcímek felismerése
Ha a beolvasott szöveg nem tartalmaz # karaktert, a program megvizsgálja, hogy HTTP vagy HTTPS protokollal kezdődik-e.

A feltétel:

/^https?:\/\//i.test(rawQrText)

Ez az alábbi formákat ismeri fel:
- http://
- https://
A vizsgálat nem érzékeny a kis- és nagybetűkre.

Ha a feltétel teljesül, a program a JavaScript URL() objektumával feldolgozza a címet.

A feldolgozás:
1. A pathname tulajdonságból kiolvassa az URL útvonalát.
2. A split("/") segítségével szétválasztja az útvonal elemeit.
3. A filter(Boolean) eltávolítja az üres elemeket.
4. Kiválasztja az utolsó megmaradó útvonalelemet.
Ha az útvonalban nincs ilyen elem, a program a webcím domainnevét használja.

Példák:

1. példa – egyszerű domainnév

Beolvasott érték:

https://everest2x.webnode.page/

Továbbított érték:

everest2x.webnode.page

2. példa – többszintű webcím

Beolvasott érték:

https://kaptarko.hu/ismeretterjesztes/tanosvenyek/nagy-eged-hegyi-tanosveny/nagy-eged-hegyi-tanosveny-english-01/

Továbbított érték:

nagy-eged-hegyi-tanosveny-english-01

3. példa – HTTP protokoll

Beolvasott érték:

http://pelda.hu/ellenorzopont01/

Továbbított érték:

ellenorzopont01

Fontos, hogy a program nem a teljes webcímet küldi tovább, hanem kizárólag az utolsó útvonalelemet.

A feldolgozás során az URL lekérdezési paraméterei nem kerülnek továbbításra.

Ha az URL feldolgozása hibára fut, a program biztonsági tartalékként az eredeti beolvasott szöveget használja.
5.3. Harmadik feltétel: minden más szöveg
Ha a beolvasott szöveg:
- nem tartalmaz # karaktert;
- nem HTTP vagy HTTPS kezdetű URL;
akkor a program az eredeti szöveget változtatás nélkül továbbítja.

Például:

Beolvasott érték:

E2X7K9M4P2

Továbbított érték:

E2X7K9M4P2

Ez biztosítja a korábbi, közvetlen QR-kód-azonosítók változatlan működését.
5.4. A feldolgozás teljes sorrendje
A három feltétel prioritási sorrendje:
1. # karakter található → a # utáni rész továbbítása.
2. HTTP vagy HTTPS kezdetű URL → az utolsó útvonalelem továbbítása, üres útvonal esetén a domainnév.
3. Egyéb szöveg → az eredeti tartalom továbbítása.
A feltételek egymásba ágyazott if / else if / else szerkezetben működnek.

Ez azt jelenti, hogy egy QR-kód tartalma mindig csak az egyik feldolgozási ágon halad végig.
6. Adattovábbítás a főalkalmazásnak
A feldolgozott adatot a scanner a böngészőablakok közötti kommunikációra szolgáló window.postMessage() metódussal küldi vissza.

A kommunikációt a postToOpener(payload) függvény végzi.

Ez a függvény:
- Ellenőrzi, hogy létezik-e megnyitó ablak.
- Ellenőrzi, hogy a megnyitó ablak nincs-e bezárva.
- Kiegészíti az üzenetet egy azonosító mezővel.
- Elküldi az üzenetet a főalkalmazásnak.
Minden elküldött üzenet tartalmazza:

source: "everest2x-scanner"

Ez teszi lehetővé, hogy a főalkalmazás felismerje a scannertől érkező üzeneteket.
6.1. Normál üzemmód adatküldése
Sikeres beolvasáskor az alábbi struktúra kerül továbbításra:

source: "everest2x-scanner"

type: "SCAN_SUCCESS"

qrText: processedQrText

A főalkalmazásnak tehát a qrText mezőből kell kiolvasnia a feldolgozott QR-kód tartalmát.
6.2. Adminisztrációs üzemmód adatküldése
event-id módban az üzenet szerkezete:

source: "everest2x-scanner"

type: "SCAN_SUCCESS"

decodedText: processedQrText

Itt a fogadó alkalmazás a decodedText mezőt használja.
6.3. A főalkalmazás további feladata
A scanner nem végzi el a beolvasott kód ellenőrzését.

A visszaküldött adatot az Everest2X főalkalmazás fogadja, amely a saját üzenetkezelő logikáján keresztül feldolgozza.

Normál üzemmódban a főalkalmazás a kapott qrText értéket használja tovább a saját QR-feldolgozási folyamatában.

Az ellenőrzőpont érvényességének vizsgálata, a GPS-adatok kezelése és a szerveroldali ellenőrzés már a főalkalmazás, illetve a Google Apps Script feladata.

Az adminisztrációs üzemmódban a főalkalmazás a decodedText értéket használja fel az adminisztrációs folyamatban.
7. A scanner bezárása
Sikeres QR-beolvasás után a scanner automatikusan bezárja magát.

A folyamat:
1. Elküldi a SCAN_SUCCESS üzenetet.
2. Vár 50 milliszekundumot.
3. Megpróbálja leállítani a kamerát.
4. Törli a scanner példányát.
5. Meghívja a window.close() metódust.
A rövid várakozás célja, hogy az üzenetküldés megtörténhessen, mielőtt az ablak bezáródik.

A scanner megszakítása esetén a stopScanner() függvény fut le.

Ez:
- Leállítja a kamerát.
- Törli az időzítőt.
- Elküldi a SCAN_CANCELLED üzenetet.
- 150 milliszekundum után bezárja az ablakot.
A bezárás előtt az oldal beforeunload eseménye is lefut, amely szintén megpróbálja elküldeni a megszakítási üzenetet.

A kettős üzenetküldést a postCloseSignalOnce() függvény akadályozza meg.

A closeSignalSent változó biztosítja, hogy egy scanner-munkamenet során csak egy lezáró üzenet kerüljön továbbításra.
8. Hibakezelés
A kamera indításakor és működtetésekor előforduló hibákat a program a try / catch szerkezettel kezeli.

A fontosabb hibák:
- NotAllowedError: a felhasználó nem engedélyezte a kamera használatát.
- NotReadableError: a kamera foglalt vagy nem olvasható.
- OverconstrainedError: a kért kamera-beállítás nem érhető el.
- Nincs elérhető kamera: a program külön hibaüzenetet jelenít meg.
Hiba esetén:
- A scanner futási állapota megszűnik.
- Törlődik az időzítő.
- A hibaüzenet megjelenik.
- A kamera indítására szolgáló gomb ismét láthatóvá válik.
- A felhasználó újrapróbálhatja a műveletet.
A kamera hibája tehát nem eredményezi automatikusan az alkalmazás teljes leállását.
9. Időzítők és automatikus indítás
A scanner két fontos időzítőt használ.

Automatikus indítás

A scanner oldal betöltése után 150 milliszekundummal megpróbálja elindítani a kamerát.

Ezt az autoStartTried változó védi, hogy az automatikus indítás ne történjen meg többször.

Beolvasási figyelmeztetés

A kamera elindítása után 30 másodperccel ellenőrzi, hogy történt-e már beolvasás.

Ha nem, figyelmeztetést jelenít meg, amely arra kéri a felhasználót, hogy irányítsa a kamerát a QR-kódra, vagy próbálja újra a műveletet.

Ez nem automatikus leállítás: a kamera tovább működik.

Sikeres beolvasás vagy megszakítás esetén az időzítő törlődik.
10. Fontos függvények és változók
Függvények
Név	Feladat
postToOpener()	Üzenet küldése a megnyitó ablaknak.
setMsg()	Állapot- és hibaüzenetek megjelenítése.
refreshCloseButtonLabel()	A megszakítás/bezárás gomb feliratának frissítése.
clearScanHintTimer()	A beolvasási figyelmeztetés időzítőjének törlése.
checkOpenedFromApp()	Ellenőrzi, hogy a scanner az alkalmazásból indult-e.
postCloseSignalOnce()	Egyszeri lezáró üzenet küldése.
startScanner()	Kamera inicializálása és a QR-beolvasás indítása.
stopScanner()	Beolvasás megszakítása és a scanner bezárása.Fontos változók
Változó	Jelentés
qs	Az URL paramétereinek feldolgozására szolgáló objektum.
isEventIdMode	Jelzi, hogy adminisztrációs üzemmódban működik-e a scanner.
qrScanner	A html5-qrcode scanner példánya.
isRunning	Jelzi, hogy aktív-e a beolvasás.
closeSignalSent	Megakadályozza a többszörös lezáró üzenetet.
autoStartTried	Jelzi, hogy megtörtént-e az automatikus indítási kísérlet.
scanHintTimer	A 30 másodperces figyelmeztetés időzítője.
decodedText	A QR-kódból közvetlenül kiolvasott eredeti szöveg.
rawQrText	A megtisztított, feldolgozásra előkészített eredeti szöveg.
hashIndex	A # karakter pozíciója.
processedQrText	A végleges, továbbítandó adat.11. Karbantartási és továbbfejlesztési szempontok
A scanner módosításakor az alábbi szabályokat érdemes szem előtt tartani.

1. A QR-feldolgozás sorrendjét meg kell őrizni.

A # karakter vizsgálata mindig előzze meg az URL-feldolgozást.

Ezzel biztosítható, hogy a speciális Everest2X-azonosítók továbbra is elsőbbséget élvezzenek.

2. A normál és az adminisztrációs üzemmódot nem szabad összekeverni.

A normál mód qrText mezőt, az adminisztrációs mód decodedText mezőt használ.

Ha ezek valamelyikét módosítjuk, a fogadó alkalmazás megfelelő üzenetkezelését is ellenőrizni kell.

3. A scanner nem helyettesíti a szerveroldali ellenőrzést.

A QR-kód tartalmának átalakítása nem jelent érvényességi ellenőrzést.

A tényleges ellenőrzést továbbra is a főalkalmazásnak és a szerveroldali programnak kell elvégeznie.

4. A lezáró üzenetek kezelését meg kell őrizni.

A postCloseSignalOnce() biztosítja, hogy a sikeres beolvasást vagy megszakítást ne kövesse egy második, téves lezáró üzenet.

5. A kamera leállítása és az ablak bezárása külön művelet.

A kamera megfelelő leállítása fontos, különösen mobiltelefonokon, ahol a kamera erőforrásának felszabadítása szükséges.

6. Az URL-feldolgozásnál figyelembe kell venni az új QR-típusokat.

Ha a jövőben olyan QR-kód kerül bevezetésre, amely nem illeszkedik a jelenlegi három feltétel valamelyikéhez, a feldolgozási logikát célzottan kell bővíteni.

7. A külső könyvtár elérhetősége fontos függőség.

A scanner a html5-qrcode könyvtárat külső CDN-ről tölti be. Ha a könyvtár nem érhető el, a QR-beolvasás nem fog működni.

8. A kommunikáció biztonságát is érdemes felülvizsgálni.

A jelenlegi postToOpener() a postMessage() hívásnál "*" cél-origin értéket használ. Ez a fogadó ablak eredetét nem korlátozza. Ha a scanner kommunikációját biztonsági szempontból továbbfejlesztjük, célszerű az Everest2X főalkalmazás pontos eredetét használni, és a fogadó oldalon is ellenőrizni az üzenet forrását.

12. A teljes adatáramlás összefoglalása
A működés logikai folyamata:
1. Az Everest2X főalkalmazás megnyitja a scannert.
2. A scanner ellenőrzi a megnyitó ablak meglétét.
3. Meghatározza az üzemmódot.
4. Automatikusan elindítja a kamerát.
5. A kamera felismeri a QR-kódot.
6. A beolvasott szöveg a decodedText változóba kerül.
7. A program előkészíti a rawQrText értéket.
8. Megvizsgálja a # karaktert.
9. Ha nincs #, megvizsgálja a HTTP/HTTPS kezdetet.
10. URL esetén kiválasztja az utolsó útvonalelemet, vagy üres útvonal esetén a domainnevet.
11. Egyéb esetben megtartja az eredeti szöveget.
12. Az eredmény a processedQrText változóba kerül.
13. A scanner elküldi az adatot a főalkalmazásnak.
14. A főalkalmazás feldolgozza az üzenetet.
15. A scanner leállítja a kamerát és bezárja az ablakot.
A legfontosabb elv: a scanner kizárólag a QR-kód felismeréséért és a tartalom egységesítéséért felel. Az ellenőrzőpontokhoz, versenyzőkhöz, GPS-adatokhoz és szerveroldali műveletekhez kapcsolódó döntéseket az Everest2X főalkalmazás végzi.

Mikor működik az NFC olvasás?
Csak Androidos böngészők: Működik például Chrome for Android, Samsung Internet és Edge/Opera Android böngészőkben.   
iOS és asztali gépek nem támogatják: iPhone/iPad eszközökön (Safari és egyéb iOS böngészők) valamint asztali Chrome/Edge/Firefox alatt nem elérhető.

Dokumentációs megjegyzés: Ez a leírás a scanner forráskódjának és a bevezetett URL-feldolgozási módosításnak az alapján készült. A főalkalmazás belső függvényeinek és a szerveroldali feldolgozásnak a részleteit nem tekinti a scanner saját működésének.
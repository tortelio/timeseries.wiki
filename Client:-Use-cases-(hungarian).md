# Use case-ek

## index.html

1. Legyen címe az oldalnak.
2. Legyen egy rövid leírás az oldalról, pl: „Choose a timeseries...”
3. Látszódjon az elérhető idősorok listája kiegészítő információkkal, pl.:
    1. idősor hossza (mérési pontok száma)
    2. rövid leírás az idősorról
4. Az idősorok nevére kattintva töltődjön be az TimeseriesClient.html, jelenjen meg egy chart az adatról.

## TimeseriesClient.html

1. Legyen címe az oldalnak.
2. „Configuration box” bal oldalán: Legyen egy rövid leírás a lehetőségekről (configuration, dataset selection, animation).
3. „Configuration box”-ban
    1. Lehessen hozzáadni új chartot.
    2. Lehessen törölni chartot (bármelyiket, nem csak az utolsót).
    3. Chart-onként lehessen kiválasztani a megjelenítendő idősort.
        1. Új idősor kiválasztásakor, ha a dimenziók azonosak az előző idősoréval: maradjon meg a konfiguráció.
        2. Új idősor kiválasztásakor, ha változnak a dimenziók: jelenjen meg egy chart az idősorról.
    4. Chart-onként lehessen kiválasztani a megjelenítendő dimenziókat.
    5. Több chart esetén legyen választható hogy egy vagy két oszlopban jelenjenek meg a chartok.
    6. Lehessen az első deriváltat megjeleníteni az eredeti adat helyett.
    7. OPTIONAL: Lehessen menteni a konfigurációt.
    8. OPTIONAL: Lehessen betölteni mentett konfigurációt.
4. „Configuration box” jobb oldalán: idősorok metaadatai (ha van)
5. Lehessen „On the fly” módot kiválasztani. TODO KONCEPCIÓ
    1. Ennek a kiválasztása hol legyen az oldalon?
    2. Ilyenkor is lehet több chart? Gondolom, igen.
    3. Animation ilyenkor is lehetséges? Gondolom, nem.
    4. Nagyítani, húzni (dragging) ilyenkor is lehet a chartokat?
    5. Egész adat megjelenítése, vagy csak utolsó x pont?
6. Chartonként
    1. Legyen lehető legnagyobb értelmes méret (böngésző ablak méretétől, konfigurációtól függ).
    2. Lehessen nagyítani (ablakkijelöléssel).
    3. Lehessen huzogatni / dragging.
    4. Nagyítás és huzogatás között gombbal lehessen váltani.
    5. Adatpont fölé állva jelenjenek meg a pont koordinátái.
    6. „Animation” gomb: idősor pontonkénti kirajzolása
        1. Lehessen szüneteltetni, folytatni („Pause/Continue” gomb)
        2. Lehessen félbehagyni, kilépni az animation módból („Stop” gomb)
        3. OPTIONAL Lehessen elölrő kezdeni („Start over” gomb) Van értelme?
        4. OPTIONAL Ha van „t” koordináta, a megjelenítés üteme az alapján legyen.
        5. Tengelyek legyenek fixek.
 6.7. „Sliding window” gomb: idősor megjelenítése n-esenként
        1. Lehessen szüneteltetni, folytatni („Pause/Continue” gomb)
        2. Lehessen félbehagyni, kilépni az sliding window módból („Stop” gomb)
        3. OPTIONAL Lehessen elölről kezdeni („Start over” gomb) Van értelme?
        4. OPTIONAL Ha van „t” koordináta, a megjelenítés üteme az alapján legyen.
        5. OPTIONAL Lehessen kiválasztani, hogy hány pont jelenjen meg egyszerre (n). Van értelme?
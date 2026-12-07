# Településkereső – Magyarország

Földrajzi játék 70 magyarországi településsel. Egy játék nyolc különböző feladványból áll. A leírás elolvasása után a település központi célpontját kell megjelölni a térképen.

Feladványonként egyszer kérhető segítség. Egyszerre jelenik meg a topográfiai útmutató, valamint mind a 19 vármegye és Budapest határa és neve. Segítséggel a kör pontszámának 75%-a jár. A Kontúrtérkép ×2 szorzóját a vármegyei réteg mellett is megkapod, ha a feladvány során végig feliratmentes alaptérképet használsz. Az időlevonás 30 másodperc után kezdődik, és 60 másodpercnél éri el az 5%-os maximumot.

A **Tanulás** nézetben a zöld jelölőkre vagy az ábécérendű lista településneveire kattintva nyithatók meg a bemutatók. A vármegyehatárok és a nevek itt szabadon kapcsolhatók.

## Helyi kipróbálás

Csomagold ki a teljes ZIP-fájlt. A kicsomagolt mappában, az `index.html` mellett futtasd Windows alatt ezt a parancsot (Python 3 szükséges).

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

Nyisd meg a [helyi alkalmazást](http://127.0.0.1:8000/). Az adatfájlok HTTP-n töltődnek be, ezért a helyi kiszolgálón keresztül nyisd meg a játékot. Ha az online alaptérképek nem érhetők el, a **Tartaléktérkép betöltése** gombbal választható a beépített Natural Earth térkép. A helyi kiszolgálót a terminálban a Ctrl+C állítja le.

## GitHub és visszaállítás

A 2.0 a [kiinduló main commitra](https://github.com/havassy/telepuleskereso/commit/da71a46e9239580d2021fdbda3d0262dd77dae27) épül. A fejlesztés az `index.html` és a `README.md` fájlt érinti. A repóban levő `data/` mappát és `telepuleskereso-preview.png` képet az alkalmazás közvetlenül használja.

A helyi kipróbálás után az `index.html` és a `README.md` fájlt a repó gyökérmappájába töltsd fel egy külön ágon. A GitHubon erről az ágról nyitható pull request a `main` felé. A Pages-frissítéshez külön jóváhagyás után egyesíthető a pull request. Ha a kiadás után visszaállítás szükséges, a kiadási pull request `Revert` műveletével hozható létre visszaállító pull request.

Az előnézeti kép a repó gyökerében lévő `telepuleskereso-preview.png`. A publikálás után a [képhivatkozás](https://havassy.github.io/telepuleskereso/telepuleskereso-preview.png), a favicon és a Teams vagy Facebook megosztási előnézete ellenőrizhető.

## Adatok és források

- A `data/telepulesek.json` tartalmazza a 70 elsődleges leírást és a hozzájuk tartozó segítségeket. A benne tárolt 10 alternatív szöveg későbbi felhasználásra maradt meg. A célpontok, koordináták, ismertetők és a korábban rögzített települési forráshivatkozások az `index.html` fájlban vannak. A forráshivatkozások a menet végén érhetők el.
- A `data/hungary-counties.geojson` OpenStreetMap-adatokból, Overpass Turbo-exportból készült. A forrásállapot dátuma 2026. december 7. A 20 közigazgatási poligon közös határait az adatelőkészítés során EOV-vetületben (EPSG:23700), 50 m-es toleranciával egyszerűsítették. A WGS84-koordináták hét tizedesre kerekítettek. A fájl tartalmazza a magyar neveket és a feliratokhoz tartozó pontokat. [© OpenStreetMap közreműködők](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- A Normál térkép az [OpenStreetMap](https://www.openstreetmap.org/copyright), a Kontúrtérkép a [CARTO Positron](https://carto.com/attributions) feliratmentes rétege. A tartaléktérkép forrása a [Natural Earth](https://www.naturalearthdata.com/).

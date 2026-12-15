# LiDAR paieška Lietuvoje

Lėktuvo lazeris (LiDAR) mato žemės paviršių po mišku. Šiame projekte dirbtinis intelektas peržiūri visos Lietuvos lazerinio skenavimo duomenis ir ieško to, ko nematyti akimis: pilkapių, piliakalnių ir smegduobių.

Būsena 2026-12-15: peržiūrėta 496 iš 2 741 kvadratų (5 × 5 km), apie 18 % Lietuvos. Paieška tęsiasi, kasdien apie 100 kvadratų.

![Pukštos miškas prie Sližiūnų: aerofoto ir lazerio vaizdas](paveikslai/radinys_1_sliziunai.jpg)

## 1. Smegduobės Biržų-Pasvalio karste

- **15 273** galimos smegduobės 25 kvadratuose (625 km²).
- 3 724 iš jų yra 2 m gylio ar gilesnės. Giliausia siekia 9.3 m, plačiausia 50 m.
- Failai: [`smegduobes/smegduobes.csv`](smegduobes/smegduobes.csv) ir [`smegduobes/smegduobes.geojson`](smegduobes/smegduobes.geojson). GeoJSON atsidaro QGIS, Google Earth ar geojson.io.

Kas laikoma smegduobe: uždara duobė, ne seklesnė kaip 1 m, gylis siekia bent 10 % pločio, duobė nepailga (ilgis ne didesnis kaip du pločiai).

Kiek galima tikėti:
- Žinomas smegduobes paieška randa: Karvės ola rasta 2 m tikslumu, Geologų duobė 14 m tikslumu.
- Ne karsto vietose randama apie 15 tokių duobių viename km²: karjerai, kūdros, karo laikų duobės. Todėl maždaug pusė taškų turėtų būti tikros smegduobės.
- Vietoje taškai netikrinti.
- Lietuvos geologijos tarnybos smegduobių sąrašas nėra viešas, todėl nežinome, kurios smegduobės naujos.

Stulpeliai: `id`, `lat`, `lon` (WGS84), `x_lks94`, `y_lks94` (LKS94, EPSG:3346), `plotis_m`, `gylis_m`, `turis_m3`, `kvadratas`.

![Kirkilų apylinkės: aerofoto ir lazerio vaizdas](paveikslai/radinys_2_kirkilai.jpg)

## 2. Galimi pilkapiai

| Nr. | Vieta | Koordinatės (WGS84) | Kauburių | Ar tikri pilkapiai? | Jei tikri, ar niekam nežinomi? | Naujas radinys | Ištrauka |
|---|---|---|---|---|---|---|---|
| 1 | Šalčininkų r., Pukštos miškas prie Sližiūnų | 54.44055, 25.28356 | 16 | ~45 % | ~33 % | ~15 % | [vaizdas](pilkapiai/1_sliziunai.jpg) |
| 2 | Šalčininkų r., Barovkos miškas prie Reistinių | 54.25543, 25.67687 | 5-6 | ~35 % | ~35 % | ~12 % | [vaizdas](pilkapiai/2_reistiniai.jpg) |
| 3 | Molėtų r., Motiejūnų šilelis | 55.38388, 25.36002 | 2 | ~15 % | ~45 % | ~7 % | [vaizdas](pilkapiai/3_motiejunai.jpg) |

Procentai yra mūsų įvertinimas, ne matavimas. „Naujas radinys“ = „Ar tikri pilkapiai?“ × „Jei tikri, ar niekam nežinomi?“. Vietoje dar niekas netikrino. Visi duomenys: [`pilkapiai/kandidatai.csv`](pilkapiai/kandidatai.csv).

Patikrinta 2026-12-15, niekur šių vietų nerasta: Kultūros vertybių registras; naujų pilkapynų sąrašai (E. Šatavičius, ATL 2017, 2018 ir 2022; G. Piličiauskas, ATL 2024); „Archeologinių tyrinėjimų Lietuvoje“ tomai 1947-2024 pagal vietovardžius; VLE; seni 1860-1940 m. žemėlapiai; vietovardžiai aplink. Nr. 2 yra tame pačiame miške kaip E. Šatavičiaus 2018 m. rasti Gurelių I ir Urelių I pilkapynai (0,8 ir 1,5 km), bet atskirai nuo jų.

Prašome nekasinėti ir neieškoti metalo detektoriais: archeologinius tyrimus gali atlikti tik archeologai su leidimu. Prieš eidami į mišką pasiteiraukite žemės savininko.

![Nr. 1: Pukštos miškas prie Sližiūnų](pilkapiai/1_sliziunai.jpg)

Aerofoto ir lazerio vaizdai: [Nr. 1](paveikslai/radinys_1_sliziunai.jpg), [Nr. 2](paveikslai/radinys_3_reistiniai.jpg), [Nr. 3](paveikslai/radinys_4_motiejunai.jpg).

## 3. Ką patikrinome ir atmetėme

Prie stalo patikrinta 417 vietų: reljefas, ortofoto, senieji žemėlapiai, paveldo registras. Liko 3 kandidatai. Kitos atmestos: jau žinomi paveldo objektai, natūralios kalvos, karo laikų duobės ir įtvirtinimai, karjerai, kelių ir geležinkelio iškasos, kūdros, duomenų triukšmas. Suvestinė: [`patikrinta/suvestine.csv`](patikrinta/suvestine.csv).

Meteoritų kraterių kol kas nerasta: visi kandidatai pasirodė esą kūdros ar duobės.

## 4. Kur jau ieškota

[`progresas/kvadratai.csv`](progresas/kvadratai.csv): kiekvienas 5 × 5 km kvadratas ir jo būsena (`perziureta`, `smegduobiu paieska`, `laukia`). `x_min` ir `y_min` yra kvadrato kampas LKS94 koordinatėmis.

![Lietuvos žemėlapis](paveikslai/3_lietuvos_zemelapis.jpg)

## Duomenys ir metodas

- Šaltinis: LiDAR 2019-2022 (Lidar_DR_LT), gauta per [geoportal.lt](https://www.geoportal.lt). Iš jo padarytas 1 m žemės paviršiaus modelis.
- Pilkapiai: kauburių detektorius, atranka pagal formą ir mišką, tada kiekvienos vietos peržiūra prie stalo.
- Smegduobės: uždarų duobių paieška su dydžio ir formos testais.
- Pirminių LiDAR duomenų čia nėra. Jų naudojimo sąlygos skelbiamos geoportal.lt.

Projektas: Danielius Stasiulis ([@xndanius](https://x.com/xndanius)). Analizė: Claude (Anthropic).

## Licencija

Šios repozitorijos duomenys ir paveikslai: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.lt). Naudokite laisvai, nurodydami šaltinį: „LiDAR paieška Lietuvoje, D. Stasiulis, 2026“.

Klausimai ir pastebėjimai: X [@xndanius](https://x.com/xndanius) arba GitHub Issues.

---

## English summary

An AI is going through Lithuania's airborne LiDAR (2019-2022) to find what the eye cannot see under the forest. As of 15 December 2026 it has covered about 18 % of the country (496 of 2 741 squares of 5 × 5 km).

- **Sinkholes:** 15 273 possible sinkholes in the Biržai-Pasvalys karst, with coordinates, width and depth (`smegduobes/`). Roughly half should be real sinkholes. None has been checked on the ground.
- **Possible barrows:** 3 candidate groups with coordinates and LiDAR excerpts (`pilkapiai/`). Odds of a new find: about 15 %, 12 % and 7 % (real barrows × not yet known to anyone). They are our estimates and nothing has been checked on the ground. Please do not dig or use metal detectors: excavation needs a licensed archaeologist and a permit.
- Data and images: CC BY 4.0. Contact: [@xndanius](https://x.com/xndanius).

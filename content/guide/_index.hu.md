+++
title = "A legjobb Boosteroid beállítások: böngésző, 4K felbontás és 120 FPS"
description = "Melyik böngészőt használd a Boosteroidhoz, hogyan változtasd meg a felbontást vagy játssz 4K-ban, és a beállítások a legélesebb képhez és a legkisebb bemeneti késleltetéshez."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

A Boosteroid a böngésződben fut, így a böngésző és néhány beállítás dönti el, mennyire éles a kép és milyen gyorsan reagál a játék. Ez az útmutató bemutatja a legjobb böngészőt, a felbontás módosítását és az általunk ajánlott beállításokat. Azokhoz a beállításokhoz, amelyeket a Boosteroid nem mutat, a [Boosteroid Optimizer Plus](/hu/) ingyenes, nyílt forráskódú szkriptet használja.

## A legjobb böngésző a Boosteroidhoz

**Használd a Google Chrome-ot vagy a Microsoft Edge-et.** Mindkettő a videokártyán dekódolja az AV1 és HEVC videót. Mindkettő támogatja a WebGPU-t is: az Optimizer Plus ezzel külön szálon rajzolja a képet, így az egér soha nem akasztja meg a videót. A Brave és az Opera ugyanazt a motort használja, és szintén működik.

A Firefox működik, de nincs benne WebGPU, ezért ott a szkript WebGL2-t használ. Macen is a Chrome-ot vagy az Edge-et használd.

Minden böngészőben hagyd bekapcsolva a hardveres gyorsítást. A böngésző Rendszer beállításaiban kapcsold be a **Grafikus gyorsítás használata, ha rendelkezésre áll** opciót.

## Hogyan változtasd meg a felbontást a Boosteroidon

Szkript nélkül a Boosteroid webes lejátszója a képernyőd alapján választ felbontást. Egy 1080p-s képernyő legfeljebb 1080p-t kap, az ultraszéles képernyőkön pedig gyakran fekete sávok maradnak.

Az Optimizer Plusszal:

1. Telepítsd a [Tampermonkey](https://www.tampermonkey.net/) bővítményt, majd [telepítsd a szkriptet](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. A Boosteroid kezdőlapján nyisd meg a lebegő Optimizer Plus widgetet, válassz felbontást, és töltsd újra az oldalt. Játék közben a játékmenüt is megnyithatod, az Optimizer Plus panelen kiválaszthatod a felbontást, és rákattinthatsz az **Alkalmaz** gombra.
3. Egy üzenet mutatja a ténylegesen kapott felbontást. Ha azt írja, hogy a stream még a régi felbontáson fut, töltsd újra az oldalt.

A lista csak a Boosteroid szerver által elfogadott felbontásokat mutatja: 16:9 és 16:10 egészen 4K-ig (3840×2160), ultraszéles 21:9 (2560×1080, 3440×1440) és 32:9 (3840×1080). Az **Auto** a képernyőd natív felbontását használja.

### Hogyan játssz 4K-ban a Boosteroidon

Válaszd a **3840×2160 (4K)** opciót. Nem kell hozzá 4K-s képernyő: 1080p-s vagy 1440p-s képernyőn a böngésző lekicsinyíti a 4K streamet, és a kép élesebb, mint egy 1080p-s streamé. A 4K-hoz gyors, stabil kapcsolat és olyan videokártya kell, amely hardveresen dekódolja a 4K videót. Ha megjelenik a „Video decoder overloaded” üzenet, válassz kisebb felbontást vagy 60 FPS-t.

## A legjobb beállítások a Boosteroidhoz

- **120 FPS, 60 Hz-es képernyőn is.** Válaszd a Boosteroid stream-beállításaiban; a szkript minden képernyőn elérhetővé teszi. Tesztjeinkben 35 Mbps mellett a 120 FPS a képkockák várakozását a fogadási pufferben 12–14 ms-ról 4–5 ms-ra csökkentette, és 17 ms helyett 8 ms-onként érkezett új képkocka. 60 Hz-es képernyőn a böngésző kihagyja azokat a képkockákat, amelyeket a képernyő nem tud megjeleníteni. Ez normális.
- **Kodek: automatikus.** A szkript AV1-et választ, ha a videokártyád hardveresen dekódolja (például NVIDIA RTX 30-as sorozat és újabb, vagy Intel Arc), máskülönben HEVC-t vagy H.264-et. Az AV1 azonos bitrátán élesebb képet ad.
- **Bitráta: hagyd a Boosteroidra.** A szkript soha nem kényszeríti. Ha a kép kockásra esik szét, a kapcsolatod a korlát.
- **Preset:** Verseny a lövöldözős játékokhoz (a legkevesebb feldolgozás), Filmes a történetközpontú játékokhoz, Kényelem a hosszú játékhoz, Tökéletes Minőség erős videokártyával. A haladó szűrők kikapcsolva maradnak, amíg be nem kapcsolod őket.
- **Teljesítmény mód** laptopokon és gyengébb videokártyákon: könnyebb szűrők és több FPS.

## Hogyan csökkentsd a bemeneti késleltetést

- Használj Ethernet-kábelt. Wi-Fi-n használd az 5 GHz-es sávot, és maradj közel a routerhez.
- Játék közben állítsd le a letöltéseket, videókat és más nehéz lapokat.
- Az Optimizer Plus már beállítja a fogadási puffert, és lövöldözős játékokban azonnal elküldi az egérmozgást, amint az egér jelzi.

## Gyors ellenőrzőlista

1. Chrome vagy Edge, bekapcsolt hardveres gyorsítással.
2. Telepített Boosteroid Optimizer Plus.
3. Felbontás Autón, vagy 4K az élesebb képért.
4. 120 FPS.
5. Automatikus kodek, a bitrátát a Boosteroid kezeli.
6. Ethernet-kábel.

> A Boosteroid Optimizer Plus ingyenes rajongói projekt. Nem a Boosteroid készíti.

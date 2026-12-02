+++
title = "Najlepšie nastavenia Boosteroid: prehliadač, rozlíšenie 4K a 120 FPS"
description = "Aký prehliadač použiť pre Boosteroid, ako zmeniť rozlíšenie alebo hrať v 4K, a nastavenia pre najostrejší obraz a najmenšie oneskorenie vstupu."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid beží v prehliadači, takže prehliadač a pár nastavení rozhodujú, aký ostrý je obraz a ako rýchlo hra reaguje. Tento návod ukazuje najlepší prehliadač, ako zmeniť rozlíšenie a aké nastavenia odporúčame. Pre nastavenia, ktoré Boosteroid nezobrazuje, používa [Boosteroid Optimizer Plus](/sk/), bezplatný skript s otvoreným kódom.

## Najlepší prehliadač pre Boosteroid

**Používajte Google Chrome alebo Microsoft Edge.** Oba dekódujú video AV1 a HEVC na grafickej karte. Oba podporujú aj WebGPU: Optimizer Plus vďaka nemu kreslí obraz v samostatnom vlákne, takže myš nikdy nezdrží video. Brave a Opera používajú rovnaké jadro a fungujú tiež.

Firefox funguje, ale nemá WebGPU, takže skript použije WebGL2. Na Macu tiež používajte Chrome alebo Edge.

V každom prehliadači nechajte zapnutú hardvérovú akceleráciu. V nastaveniach Systém prehliadača zapnite **Použiť grafickú akceleráciu, ak je k dispozícii**.

## Ako zmeniť rozlíšenie v Boosteroid

Bez skriptu webový prehrávač Boosteroid volí rozlíšenie podľa vašej obrazovky. Obrazovka 1080p dostane najviac 1080p a ultrawide obrazovky majú často čierne pruhy.

S Optimizer Plus:

1. Nainštalujte [Tampermonkey](https://www.tampermonkey.net/) a potom [nainštalujte skript](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Na nástenke Boosteroid otvorte plávajúci widget Optimizer Plus, zvoľte rozlíšenie a obnovte stránku. V hre môžete tiež otvoriť herné menu, zvoliť rozlíšenie v paneli Optimizer Plus a kliknúť na **Použiť**.
3. Správa ukáže rozlíšenie, ktoré naozaj dostávate. Ak hovorí, že stream má stále staré rozlíšenie, obnovte stránku.

Zoznam ukazuje len rozlíšenia, ktoré server Boosteroid prijíma: 16:9 a 16:10 až do 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) a 32:9 (3840×1080). **Auto** používa natívne rozlíšenie obrazovky.

### Ako hrať v 4K na Boosteroid

Zvoľte **3840×2160 (4K)**. Obrazovku 4K nepotrebujete: na obrazovke 1080p alebo 1440p prehliadač stream 4K zmenší a obraz je ostrejší ako pri streame 1080p. 4K potrebuje rýchle a stabilné pripojenie a grafickú kartu, ktorá hardvérovo dekóduje video 4K. Ak sa objaví správa „Video decoder overloaded“, zvoľte nižšie rozlíšenie alebo 60 FPS.

## Najlepšie nastavenia pre Boosteroid

- **120 FPS, aj na obrazovke 60 Hz.** Zvoľte ich v nastaveniach streamu Boosteroid; skript ich sprístupní na každej obrazovke. V našich testoch pri 35 Mb/s skrátilo 120 FPS čakanie snímky vo vyrovnávacej pamäti príjmu z 12–14 ms na 4–5 ms a nová snímka prichádzala každých 8 ms namiesto 17 ms. Na obrazovke 60 Hz prehliadač preskakuje snímky, ktoré obrazovka nemôže zobraziť. To je normálne.
- **Kodek: automaticky.** Skript zvolí AV1, keď ho grafická karta dekóduje hardvérovo (napríklad NVIDIA RTX série 30 a novšie alebo Intel Arc), inak HEVC alebo H.264. AV1 dáva pri rovnakom dátovom toku ostrejší obraz.
- **Dátový tok: nechajte na Boosteroid.** Skript ho nikdy nevynucuje. Ak sa obraz rozpadá na bloky, limitom je vaše pripojenie.
- **Preset:** Súťažný pre strieľačky (najmenej spracovania), Filmový pre príbehové hry, Komfort pre dlhé hranie, Dokonalá Kvalita so silnou grafickou kartou. Pokročilé filtre zostávajú vypnuté, kým ich nezapnete.
- **Režim výkonu** na notebookoch a slabších grafických kartách: ľahšie filtre a viac FPS.

## Ako znížiť oneskorenie vstupu

- Použite ethernetový kábel. Na Wi-Fi použite 5 GHz a zostaňte blízko routera.
- Počas hrania zastavte sťahovanie, videá a ďalšie náročné karty.
- Optimizer Plus už ladí vyrovnávaciu pamäť príjmu a v strieľačkách posiela pohyby myši, hneď ako ich myš nahlási.

## Rýchly prehľad

1. Chrome alebo Edge, hardvérová akcelerácia zapnutá.
2. Nainštalovaný Boosteroid Optimizer Plus.
3. Rozlíšenie Auto, alebo 4K pre ostrejší obraz.
4. 120 FPS.
5. Kodek automaticky, dátový tok na Boosteroid.
6. Ethernetový kábel.

> Boosteroid Optimizer Plus je bezplatný fanúšikovský projekt. Nevytvára ho Boosteroid.

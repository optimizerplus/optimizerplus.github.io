+++
title = "Nejlepší nastavení Boosteroid: prohlížeč, rozlišení 4K a 120 FPS"
description = "Jaký prohlížeč použít pro Boosteroid, jak změnit rozlišení nebo hrát ve 4K, a nastavení pro nejostřejší obraz a nejmenší zpoždění vstupu."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid běží v prohlížeči, takže prohlížeč a pár nastavení rozhodují, jak ostrý je obraz a jak rychle hra reaguje. Tento návod ukazuje nejlepší prohlížeč, jak změnit rozlišení a jaká nastavení doporučujeme. Pro nastavení, která Boosteroid nezobrazuje, používá [Boosteroid Optimizer Plus](/cs/), bezplatný skript s otevřeným kódem.

## Nejlepší prohlížeč pro Boosteroid

**Používejte Google Chrome nebo Microsoft Edge.** Oba dekódují video AV1 a HEVC na grafické kartě. Oba také podporují WebGPU: Optimizer Plus díky němu kreslí obraz v samostatném vlákně, takže myš nikdy nezdrží video. Brave a Opera používají stejné jádro a fungují také.

Firefox funguje, ale nemá WebGPU, takže skript použije WebGL2. Na Macu také používejte Chrome nebo Edge.

V každém prohlížeči nechte zapnutou hardwarovou akceleraci. V nastavení Systém prohlížeče zapněte **Použít grafickou akceleraci, je-li k dispozici**.

## Jak změnit rozlišení v Boosteroid

Bez skriptu webový přehrávač Boosteroid volí rozlišení podle vaší obrazovky. Obrazovka 1080p dostane nejvýše 1080p a ultrawide obrazovky mají často černé pruhy.

S Optimizer Plus:

1. Nainstalujte [Tampermonkey](https://www.tampermonkey.net/) a pak [nainstalujte skript](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Na nástěnce Boosteroid otevřete plovoucí widget Optimizer Plus, zvolte rozlišení a obnovte stránku. Ve hře můžete také otevřít herní menu, zvolit rozlišení v panelu Optimizer Plus a kliknout na **Použít**.
3. Zpráva ukáže rozlišení, které opravdu dostáváte. Pokud říká, že stream má stále staré rozlišení, obnovte stránku.

Seznam ukazuje jen rozlišení, která server Boosteroid přijímá: 16:9 a 16:10 až do 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) a 32:9 (3840×1080). **Auto** používá nativní rozlišení obrazovky.

### Jak hrát ve 4K na Boosteroid

Zvolte **3840×2160 (4K)**. Obrazovku 4K nepotřebujete: na obrazovce 1080p nebo 1440p prohlížeč stream 4K zmenší a obraz je ostřejší než u streamu 1080p. 4K potřebuje rychlé a stabilní připojení a grafickou kartu, která hardwarově dekóduje video 4K. Pokud se objeví zpráva „Video decoder overloaded“, zvolte nižší rozlišení nebo 60 FPS.

## Nejlepší nastavení pro Boosteroid

- **120 FPS, i na obrazovce 60 Hz.** Zvolte je v nastavení streamu Boosteroid; skript je zpřístupní na každé obrazovce. V našich testech při 35 Mb/s zkrátilo 120 FPS čekání snímku ve vyrovnávací paměti příjmu z 12–14 ms na 4–5 ms a nový snímek přicházel každých 8 ms místo 17 ms. Na obrazovce 60 Hz prohlížeč přeskakuje snímky, které obrazovka nemůže zobrazit. To je normální.
- **Kodek: automaticky.** Skript zvolí AV1, když ho grafická karta dekóduje hardwarově (například NVIDIA RTX řady 30 a novější nebo Intel Arc), jinak HEVC nebo H.264. AV1 dává při stejném datovém toku ostřejší obraz.
- **Datový tok: nechte na Boosteroid.** Skript ho nikdy nevynucuje. Pokud se obraz rozpadá na bloky, limitem je vaše připojení.
- **Preset:** Soutěžní pro střílečky (nejméně zpracování), Filmový pro příběhové hry, Komfort pro dlouhé hraní, Dokonalá Kvalita se silnou grafickou kartou. Pokročilé filtry zůstávají vypnuté, dokud je nezapnete.
- **Režim výkonu** na noteboocích a slabších grafických kartách: lehčí filtry a více FPS.

## Jak snížit zpoždění vstupu

- Použijte ethernetový kabel. Na Wi-Fi použijte 5 GHz a zůstaňte blízko routeru.
- Během hraní zastavte stahování, videa a další náročné karty.
- Optimizer Plus už ladí vyrovnávací paměť příjmu a ve střílečkách posílá pohyby myši, jakmile je myš nahlásí.

## Rychlý přehled

1. Chrome nebo Edge, hardwarová akcelerace zapnutá.
2. Nainstalovaný Boosteroid Optimizer Plus.
3. Rozlišení Auto, nebo 4K pro ostřejší obraz.
4. 120 FPS.
5. Kodek automaticky, datový tok na Boosteroid.
6. Ethernetový kabel.

> Boosteroid Optimizer Plus je bezplatný fanouškovský projekt. Nevytváří ho Boosteroid.

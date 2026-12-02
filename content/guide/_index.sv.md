+++
title = "Bästa Boosteroid-inställningarna: webbläsare, 4K-upplösning och 120 FPS"
description = "Vilken webbläsare du ska använda för Boosteroid, hur du ändrar upplösningen eller spelar i 4K, och inställningarna för skarpast bild och minst fördröjning."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid körs i webbläsaren, så webbläsaren och några inställningar avgör hur skarp bilden är och hur snabbt spelet svarar. Den här guiden visar den bästa webbläsaren, hur du ändrar upplösningen och vilka inställningar vi rekommenderar. För inställningar som Boosteroid inte visar använder den [Boosteroid Optimizer Plus](/sv/), ett gratis skript med öppen källkod.

## Bästa webbläsaren för Boosteroid

**Använd Google Chrome eller Microsoft Edge.** Båda avkodar AV1- och HEVC-video på grafikkortet. Båda stöder också WebGPU: Optimizer Plus ritar bilden med det i en egen tråd, så musen bromsar aldrig videon. Brave och Opera använder samma motor och fungerar också.

Firefox fungerar, men saknar WebGPU, så skriptet använder WebGL2 där. På Mac använder du också Chrome eller Edge.

Låt hårdvaruacceleration vara på i alla webbläsare. Slå på **Använd grafikacceleration när det är tillgängligt** i webbläsarens System-inställningar.

## Så ändrar du upplösningen på Boosteroid

Utan skript väljer Boosteroids webbspelare upplösning efter din skärm. En 1080p-skärm får högst 1080p, och ultrawide-skärmar får ofta svarta kanter.

Med Optimizer Plus:

1. Installera [Tampermonkey](https://www.tampermonkey.net/) och sedan [skriptet](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Öppna den flytande Optimizer Plus-widgeten på Boosteroids startsida, välj en upplösning och ladda om sidan. I spelet kan du också öppna spelmenyn, välja en upplösning i Optimizer Plus-panelen och klicka på **Tillämpa**.
3. Ett meddelande visar den upplösning du faktiskt får. Om det säger att strömmen fortfarande har den gamla upplösningen, ladda om sidan.

Listan visar bara upplösningar som Boosteroids server accepterar: 16:9 och 16:10 upp till 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) och 32:9 (3840×1080). **Auto** använder skärmens ursprungliga upplösning.

### Så får du 4K på Boosteroid

Välj **3840×2160 (4K)**. Du behöver ingen 4K-skärm: på en 1080p- eller 1440p-skärm skalar webbläsaren ner 4K-strömmen, och bilden blir skarpare än en 1080p-ström. 4K kräver en snabb, stabil anslutning och ett grafikkort som avkodar 4K-video i hårdvara. Om meddelandet ”Video decoder overloaded” visas, välj en lägre upplösning eller 60 FPS.

## Bästa inställningarna för Boosteroid

- **120 FPS, även på en 60 Hz-skärm.** Välj det i Boosteroids ströminställningar; skriptet gör det tillgängligt på alla skärmar. I våra tester vid 35 Mbit/s sänkte 120 FPS en bildrutas väntetid i mottagningsbufferten från 12–14 ms till 4–5 ms, och en ny bildruta kom var 8:e ms i stället för var 17:e ms. På en 60 Hz-skärm hoppar webbläsaren över bildrutor som skärmen inte kan visa. Det är normalt.
- **Codec: automatisk.** Skriptet väljer AV1 när grafikkortet avkodar det i hårdvara (till exempel NVIDIA RTX 30-serien och nyare, eller Intel Arc), annars HEVC eller H.264. AV1 ger skarpare bild vid samma bithastighet.
- **Bithastighet: låt Boosteroid sköta den.** Skriptet tvingar den aldrig. Om bilden faller sönder i block är det din anslutning som är gränsen.
- **Preset:** Tävling för skjutspel (minst bearbetning), Filmisk för storyspel, Komfort för långa sessioner, Perfekt Kvalitet med ett kraftfullt grafikkort. De avancerade filtren är av tills du slår på dem.
- **Prestandaläge** på bärbara datorer och svagare grafikkort: lättare filter och fler FPS.

## Så minskar du fördröjningen

- Använd en Ethernet-kabel. På Wi-Fi, använd 5 GHz och sitt nära routern.
- Stoppa nedladdningar, videor och andra tunga flikar medan du spelar.
- Optimizer Plus ställer redan in mottagningsbufferten och skickar i skjutspel musrörelser så snart musen rapporterar dem.

## Snabb checklista

1. Chrome eller Edge, hårdvaruacceleration på.
2. Boosteroid Optimizer Plus installerat.
3. Upplösning på Auto, eller 4K för skarpare bild.
4. 120 FPS.
5. Codec automatisk, bithastighet hos Boosteroid.
6. En Ethernet-kabel.

> Boosteroid Optimizer Plus är ett gratis fanprojekt. Det görs inte av Boosteroid.

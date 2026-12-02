+++
title = "Cele mai bune setări Boosteroid: browser, rezoluție 4K și 120 FPS"
description = "Ce browser să folosești pentru Boosteroid, cum schimbi rezoluția sau joci în 4K, și setările pentru cea mai clară imagine și cea mai mică întârziere."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid rulează în browser, deci browserul și câteva setări decid cât de clară este imaginea și cât de repede răspunde jocul. Acest ghid arată cel mai bun browser, cum schimbi rezoluția și setările pe care le recomandăm. Pentru setările pe care Boosteroid nu le afișează, folosește [Boosteroid Optimizer Plus](/ro/), un script gratuit și open source.

## Cel mai bun browser pentru Boosteroid

**Folosește Google Chrome sau Microsoft Edge.** Ambele decodează video AV1 și HEVC pe placa video. Ambele au și WebGPU: Optimizer Plus îl folosește ca să deseneze imaginea pe un fir separat, așa că mouse-ul nu blochează niciodată video-ul. Brave și Opera folosesc același motor și funcționează și ele.

Firefox funcționează, dar nu are WebGPU, așa că scriptul folosește WebGL2. Pe Mac, folosește tot Chrome sau Edge.

În orice browser, lasă accelerarea hardware pornită. În setările Sistem ale browserului, activează **Folosește accelerarea grafică atunci când este disponibilă**.

## Cum schimbi rezoluția pe Boosteroid

Fără script, playerul web Boosteroid alege rezoluția după ecranul tău. Un ecran 1080p primește cel mult 1080p, iar ecranele ultrawide au des benzi negre.

Cu Optimizer Plus:

1. Instalează [Tampermonkey](https://www.tampermonkey.net/), apoi [instalează scriptul](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Pe pagina principală Boosteroid, deschide widgetul plutitor Optimizer Plus, alege o rezoluție și reîncarcă pagina. În joc poți deschide și meniul jocului, alege o rezoluție în panoul Optimizer Plus și apăsa **Aplică**.
3. Un mesaj arată rezoluția pe care o primești de fapt. Dacă spune că streamul este încă la rezoluția veche, reîncarcă pagina.

Lista arată doar rezoluțiile acceptate de serverul Boosteroid: 16:9 și 16:10 până la 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) și 32:9 (3840×1080). **Auto** folosește rezoluția nativă a ecranului.

### Cum joci în 4K pe Boosteroid

Alege **3840×2160 (4K)**. Nu ai nevoie de un ecran 4K: pe un ecran 1080p sau 1440p, browserul micșorează streamul 4K, iar imaginea este mai clară decât un stream 1080p. 4K cere o conexiune rapidă și stabilă și o placă video care decodează video 4K hardware. Dacă apare mesajul „Video decoder overloaded”, alege o rezoluție mai mică sau 60 FPS.

## Cele mai bune setări pentru Boosteroid

- **120 FPS, chiar și pe un ecran de 60 Hz.** Alege-le în setările de stream Boosteroid; scriptul le face disponibile pe orice ecran. În testele noastre la 35 Mbps, 120 FPS a redus așteptarea unui cadru în bufferul de recepție de la 12–14 ms la 4–5 ms, iar un cadru nou sosea la fiecare 8 ms în loc de 17 ms. Pe un ecran de 60 Hz, browserul sare peste cadrele pe care ecranul nu le poate afișa. Este normal.
- **Codec: automat.** Scriptul alege AV1 când placa video îl decodează hardware (de exemplu NVIDIA RTX seria 30 și mai noi, sau Intel Arc), altfel HEVC sau H.264. AV1 dă o imagine mai clară la același bitrate.
- **Bitrate: lasă-l pe seama Boosteroid.** Scriptul nu îl forțează niciodată. Dacă imaginea se rupe în blocuri, conexiunea ta este limita.
- **Preset:** Competitiv pentru shootere (cea mai puțină procesare), Cinematic pentru jocuri cu poveste, Confort pentru sesiuni lungi, Calitate Perfectă pe o placă video puternică. Filtrele avansate rămân oprite până le pornești.
- **Mod Performanță** pe laptopuri și plăci video slabe: filtre mai ușoare și mai multe FPS.

## Cum reduci întârzierea

- Folosește un cablu Ethernet. Pe Wi-Fi, folosește 5 GHz și stai aproape de router.
- Oprește descărcările, video-urile și alte taburi grele cât timp joci.
- Optimizer Plus reglează deja bufferul de recepție și, în shootere, trimite mișcările mouse-ului imediat ce mouse-ul le raportează.

## Listă rapidă

1. Chrome sau Edge, cu accelerarea hardware pornită.
2. Boosteroid Optimizer Plus instalat.
3. Rezoluție pe Auto, sau 4K pentru o imagine mai clară.
4. 120 FPS.
5. Codec automat, bitrate lăsat pe seama Boosteroid.
6. Un cablu Ethernet.

> Boosteroid Optimizer Plus este un proiect gratuit făcut de un fan. Nu este realizat de Boosteroid.

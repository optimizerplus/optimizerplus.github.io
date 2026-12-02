+++
title = "Migliori impostazioni Boosteroid: browser, risoluzione 4K e 120 FPS"
description = "Quale browser usare per Boosteroid, come cambiare la risoluzione o giocare in 4K, e le impostazioni per l'immagine più nitida e il minor input lag."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid funziona nel browser: è il browser, insieme a poche impostazioni, a decidere quanto è nitida l'immagine e quanto risponde in fretta il gioco. Questa guida mostra il browser migliore, come cambiare la risoluzione e le impostazioni che consigliamo. Per le impostazioni che Boosteroid non mostra, usa [Boosteroid Optimizer Plus](/it/), uno script gratuito e open source.

## Il miglior browser per Boosteroid

**Usa Google Chrome o Microsoft Edge.** Entrambi decodificano i video AV1 e HEVC sulla scheda video. Entrambi supportano anche WebGPU: Optimizer Plus lo usa per disegnare l'immagine in un thread separato, così il mouse non blocca mai il video. Brave e Opera usano lo stesso motore e funzionano anche loro.

Firefox funziona, ma non ha WebGPU, quindi lo script usa WebGL2. Su Mac usa comunque Chrome o Edge.

In ogni browser lascia attiva l'accelerazione hardware. Nelle impostazioni Sistema del browser, attiva **Usa l'accelerazione grafica se disponibile**.

## Come cambiare la risoluzione su Boosteroid

Senza script, il player web di Boosteroid sceglie la risoluzione in base allo schermo. Uno schermo 1080p riceve al massimo 1080p, e gli schermi ultrawide hanno spesso bande nere.

Con Optimizer Plus:

1. Installa [Tampermonkey](https://www.tampermonkey.net/), poi [installa lo script](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Nella dashboard di Boosteroid, apri il widget flottante di Optimizer Plus, scegli una risoluzione e ricarica la pagina. In gioco puoi anche aprire il menu di gioco, scegliere una risoluzione nel pannello di Optimizer Plus e cliccare su **Applica**.
3. Un messaggio mostra la risoluzione che ricevi davvero. Se dice che lo stream è ancora alla risoluzione precedente, ricarica la pagina.

L'elenco mostra solo le risoluzioni accettate dal server Boosteroid: 16:9 e 16:10 fino al 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) e 32:9 (3840×1080). **Auto** usa la risoluzione nativa del tuo schermo.

### Come avere il 4K su Boosteroid

Scegli **3840×2160 (4K)**. Non serve uno schermo 4K: su uno schermo 1080p o 1440p il browser riduce lo stream 4K e l'immagine è più nitida di uno stream 1080p. Il 4K richiede una connessione veloce e stabile e una scheda video che decodifichi il video 4K in hardware. Se compare il messaggio "Video decoder overloaded", scegli una risoluzione più bassa o 60 FPS.

## Le migliori impostazioni per Boosteroid

- **120 FPS, anche su uno schermo a 60 Hz.** Sceglili nelle impostazioni dello stream di Boosteroid; lo script li rende disponibili su ogni schermo. Nei nostri test a 35 Mbps, i 120 FPS hanno ridotto l'attesa di ogni fotogramma nel buffer di ricezione da 12–14 ms a 4–5 ms, e un nuovo fotogramma arrivava ogni 8 ms invece che ogni 17 ms. Su uno schermo a 60 Hz il browser salta i fotogrammi che lo schermo non può mostrare. È normale.
- **Codec: automatico.** Lo script sceglie AV1 quando la tua scheda video lo decodifica in hardware (per esempio NVIDIA RTX serie 30 e successive, o Intel Arc), altrimenti HEVC o H.264. AV1 dà un'immagine più nitida a parità di bitrate.
- **Bitrate: lascialo a Boosteroid.** Lo script non lo forza mai. Se l'immagine si riempie di blocchi, il limite è la tua connessione.
- **Preset:** Competitivo per gli sparatutto (la minima elaborazione), Cinematico per i giochi narrativi, Comfort per le sessioni lunghe, Qualità Perfetta con una scheda video potente. I filtri avanzati restano spenti finché non li attivi.
- **Modalità Prestazioni** su portatili e schede video modeste: filtri più leggeri e più FPS.

## Come ridurre l'input lag

- Usa un cavo Ethernet. In Wi-Fi usa i 5 GHz e resta vicino al router.
- Ferma download, video e altre schede pesanti mentre giochi.
- Optimizer Plus regola già il buffer di ricezione e, negli sparatutto, invia i movimenti del mouse appena il mouse li segnala.

## Riepilogo rapido

1. Chrome o Edge, con l'accelerazione hardware attiva.
2. Boosteroid Optimizer Plus installato.
3. Risoluzione su Auto, oppure 4K per un'immagine più nitida.
4. 120 FPS.
5. Codec automatico, bitrate lasciato a Boosteroid.
6. Un cavo Ethernet.

> Boosteroid Optimizer Plus è un progetto gratuito di un fan. Non è realizzato da Boosteroid.

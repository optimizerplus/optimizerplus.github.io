+++
title = "Najlepsze ustawienia Boosteroid: przeglądarka, rozdzielczość 4K i 120 FPS"
description = "Jakiej przeglądarki używać do Boosteroid, jak zmienić rozdzielczość lub grać w 4K oraz ustawienia dające najostrzejszy obraz i najmniejsze opóźnienie."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid działa w przeglądarce, więc to przeglądarka i kilka ustawień decydują, jak ostry jest obraz i jak szybko reaguje gra. Ten poradnik pokazuje najlepszą przeglądarkę, sposób zmiany rozdzielczości i ustawienia, które polecamy. Do ustawień, których Boosteroid nie pokazuje, używa [Boosteroid Optimizer Plus](/pl/), darmowego skryptu open source.

## Najlepsza przeglądarka do Boosteroid

**Używaj Google Chrome albo Microsoft Edge.** Obie dekodują wideo AV1 i HEVC na karcie graficznej. Obie obsługują też WebGPU: Optimizer Plus rysuje dzięki temu obraz w osobnym wątku, więc mysz nigdy nie blokuje wideo. Brave i Opera używają tego samego silnika i też działają.

Firefox działa, ale nie ma WebGPU, więc skrypt używa WebGL2. Na Macu też używaj Chrome albo Edge.

W każdej przeglądarce zostaw włączone przyspieszenie sprzętowe. W ustawieniach System przeglądarki włącz **Użyj akceleracji graficznej, jeśli jest dostępna**.

## Jak zmienić rozdzielczość w Boosteroid

Bez skryptu odtwarzacz Boosteroid w przeglądarce wybiera rozdzielczość według ekranu. Ekran 1080p dostaje najwyżej 1080p, a ekrany ultrawide często mają czarne pasy.

Z Optimizer Plus:

1. Zainstaluj [Tampermonkey](https://www.tampermonkey.net/), a potem [zainstaluj skrypt](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Na pulpicie Boosteroid otwórz pływający widżet Optimizer Plus, wybierz rozdzielczość i odśwież stronę. W grze możesz też otworzyć menu gry, wybrać rozdzielczość w panelu Optimizer Plus i kliknąć **Zastosuj**.
3. Komunikat pokazuje rozdzielczość, którą naprawdę dostajesz. Jeśli mówi, że stream ma nadal starą rozdzielczość, odśwież stronę.

Lista pokazuje tylko rozdzielczości, które akceptuje serwer Boosteroid: 16:9 i 16:10 do 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) i 32:9 (3840×1080). **Auto** używa natywnej rozdzielczości ekranu.

### Jak grać w 4K na Boosteroid

Wybierz **3840×2160 (4K)**. Nie potrzebujesz ekranu 4K: na ekranie 1080p lub 1440p przeglądarka zmniejsza stream 4K, a obraz jest ostrzejszy niż przy streamie 1080p. 4K wymaga szybkiego, stabilnego łącza i karty graficznej, która sprzętowo dekoduje wideo 4K. Jeśli pojawi się komunikat „Video decoder overloaded”, wybierz niższą rozdzielczość albo 60 FPS.

## Najlepsze ustawienia Boosteroid

- **120 FPS, nawet na ekranie 60 Hz.** Wybierz je w ustawieniach streamu Boosteroid; skrypt udostępnia je na każdym ekranie. W naszych testach przy 35 Mb/s 120 FPS skróciło czas oczekiwania klatki w buforze odbioru z 12–14 ms do 4–5 ms, a nowa klatka przychodziła co 8 ms zamiast co 17 ms. Na ekranie 60 Hz przeglądarka pomija klatki, których ekran nie może pokazać. To normalne.
- **Kodek: automatyczny.** Skrypt wybiera AV1, gdy karta graficzna dekoduje go sprzętowo (na przykład NVIDIA RTX serii 30 i nowsze albo Intel Arc), w innym przypadku HEVC lub H.264. AV1 daje ostrzejszy obraz przy tym samym bitrate.
- **Bitrate: zostaw Boosteroid.** Skrypt nigdy go nie wymusza. Jeśli obraz rozpada się na bloki, ograniczeniem jest łącze.
- **Preset:** Rywalizacja do strzelanek (najmniej przetwarzania), Kinowy do gier fabularnych, Komfort na długie sesje, Perfekcyjna Jakość z mocną kartą graficzną. Zaawansowane filtry są wyłączone, dopóki ich nie włączysz.
- **Tryb wydajności** na laptopach i słabszych kartach graficznych: lżejsze filtry i więcej FPS.

## Jak zmniejszyć opóźnienie

- Używaj kabla Ethernet. Na Wi-Fi używaj 5 GHz i siedź blisko routera.
- Zatrzymaj pobieranie, filmy i inne ciężkie karty podczas gry.
- Optimizer Plus już dostraja bufor odbioru, a w strzelankach wysyła ruchy myszy, gdy tylko mysz je zgłosi.

## Szybka lista kontrolna

1. Chrome albo Edge, przyspieszenie sprzętowe włączone.
2. Zainstalowany Boosteroid Optimizer Plus.
3. Rozdzielczość na Auto albo 4K dla ostrzejszego obrazu.
4. 120 FPS.
5. Kodek automatyczny, bitrate po stronie Boosteroid.
6. Kabel Ethernet.

> Boosteroid Optimizer Plus to darmowy projekt fana. Nie jest tworzony przez Boosteroid.

+++
title = "En iyi Boosteroid ayarları: tarayıcı, 4K çözünürlük ve 120 FPS"
description = "Boosteroid için hangi tarayıcı kullanılmalı, çözünürlük nasıl değiştirilir veya 4K nasıl açılır, ve en net görüntü ile en düşük gecikme için ayarlar."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid tarayıcıda çalışır. Bu yüzden görüntünün ne kadar net olduğunu ve oyunun ne kadar hızlı tepki verdiğini tarayıcı ve birkaç ayar belirler. Bu rehber en iyi tarayıcıyı, çözünürlüğün nasıl değiştirileceğini ve önerdiğimiz ayarları gösterir. Boosteroid'in göstermediği ayarlar için ücretsiz ve açık kaynaklı [Boosteroid Optimizer Plus](/tr/) betiğini kullanır.

## Boosteroid için en iyi tarayıcı

**Google Chrome veya Microsoft Edge kullanın.** İkisi de AV1 ve HEVC videoyu ekran kartında çözer. İkisi de WebGPU destekler: Optimizer Plus görüntüyü bununla ayrı bir iş parçacığında çizer, böylece fare videoyu asla durdurmaz. Brave ve Opera aynı motoru kullanır ve onlar da çalışır.

Firefox çalışır ama WebGPU yoktur, bu yüzden betik WebGL2 kullanır. Mac'te de Chrome veya Edge kullanın.

Her tarayıcıda donanım hızlandırmayı açık tutun. Tarayıcının Sistem ayarlarında **Kullanılabilir olduğunda grafik hızlandırmayı kullan** seçeneğini açın.

## Boosteroid'de çözünürlük nasıl değiştirilir

Betik olmadan Boosteroid web oynatıcısı çözünürlüğü ekranınıza göre seçer. 1080p ekran en fazla 1080p alır, ultra geniş ekranlarda ise çoğu zaman siyah şeritler kalır.

Optimizer Plus ile:

1. [Tampermonkey](https://www.tampermonkey.net/) kurun, ardından [betiği kurun](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Boosteroid ana sayfasında yüzen Optimizer Plus widget'ını açın, bir çözünürlük seçin ve sayfayı yenileyin. Oyun içinde oyun menüsünü açıp Optimizer Plus panelinden çözünürlük seçebilir ve **Uygula**'ya tıklayabilirsiniz.
3. Bir mesaj gerçekten aldığınız çözünürlüğü gösterir. Akışın hâlâ eski çözünürlükte olduğunu söylüyorsa sayfayı yenileyin.

Liste yalnızca Boosteroid sunucusunun kabul ettiği çözünürlükleri gösterir: 4K'ya (3840×2160) kadar 16:9 ve 16:10, ultra geniş 21:9 (2560×1080, 3440×1440) ve 32:9 (3840×1080). **Auto** ekranınızın yerel çözünürlüğünü kullanır.

### Boosteroid'de 4K nasıl açılır

**3840×2160 (4K)** seçin. 4K ekran gerekmez: 1080p veya 1440p ekranda tarayıcı 4K akışı küçültür ve görüntü 1080p akıştan daha net olur. 4K için hızlı ve kararlı bir bağlantı ve 4K videoyu donanımla çözen bir ekran kartı gerekir. "Video decoder overloaded" mesajı çıkarsa daha düşük bir çözünürlük veya 60 FPS seçin.

## Boosteroid için en iyi ayarlar

- **60 Hz ekranda bile 120 FPS.** Boosteroid akış ayarlarından seçin; betik bunu her ekranda kullanılabilir yapar. 35 Mbps'deki testlerimizde 120 FPS, bir karenin alım tamponunda bekleme süresini 12–14 ms'den 4–5 ms'ye indirdi ve yeni kare 17 ms yerine her 8 ms'de geldi. 60 Hz ekranda tarayıcı, ekranın gösteremediği kareleri atlar. Bu normaldir.
- **Codec: otomatik.** Betik, ekran kartınız AV1'i donanımla çözüyorsa AV1'i (örneğin NVIDIA RTX 30 serisi ve sonrası ya da Intel Arc), yoksa HEVC veya H.264'ü seçer. AV1 aynı bit hızında daha net görüntü verir.
- **Bit hızı: Boosteroid'e bırakın.** Betik bunu asla zorlamaz. Görüntü bloklara bölünüyorsa sınır bağlantınızdır.
- **Preset:** Nişancı oyunları için Rekabetçi (en az işleme), hikâye oyunları için Sinematik, uzun oturumlar için Konfor, güçlü ekran kartında Mükemmel Kalite. Gelişmiş filtreler siz açana kadar kapalı kalır.
- **Performans Modu** dizüstü bilgisayarlarda ve zayıf ekran kartlarında: daha hafif filtreler ve daha fazla FPS.

## Gecikme nasıl azaltılır

- Ethernet kablosu kullanın. Wi-Fi'de 5 GHz kullanın ve modeme yakın durun.
- Oynarken indirmeleri, videoları ve diğer ağır sekmeleri durdurun.
- Optimizer Plus alım tamponunu zaten ayarlar ve nişancı oyunlarında fare hareketlerini fare bildirir bildirmez gönderir.

## Hızlı kontrol listesi

1. Chrome veya Edge, donanım hızlandırma açık.
2. Boosteroid Optimizer Plus kurulu.
3. Çözünürlük Auto, ya da daha net görüntü için 4K.
4. 120 FPS.
5. Codec otomatik, bit hızı Boosteroid'de.
6. Ethernet kablosu.

> Boosteroid Optimizer Plus ücretsiz bir hayran projesidir. Boosteroid tarafından yapılmamıştır.

# Plane ShootEmUp — Oyun Özellikleri

> Koddan çıkarılmış taslak (2026-10-23). Ekle, çıkar, değiştir; ardından oyunu bu listeye göre sırayla inceleyeceğim.
> Sayılar ve isimler koddaki güncel değerlerdir (2026-10-23 denge düzeltmeleri dahil).

## 1. Tür ve Oyun Yapısı
- 3D arcade shoot 'em up: WW1/WW2 uçakları + Darius tarzı mekanik / mitolojik boss'lar.
- Aşamalı yapı: her aşamada dalgalar → orta boss → düşman üssü → ana boss → aşama sonu.
- Kampanya 5 aşama; sonunda zafer, ardından isteğe bağlı Sonsuz Savaş.
- Boss gelince "boss fazı": açık denizde, sürekli ilerleyen bir koridorda boss ile bire bir savaş.
- Vampire Survivors / sürü roguelite ya da raylı uzay shooter mekaniği yok (bilinçli karar).

## 2. Uçuş ve Kontroller
- Battlefront 2 benzeri çevik arcade uçuş; her uçağın kendi hız, dönüş ve ivme değerleri.
- 3 kontrol şeması:
  - **Fare:** fare yönlendirir (sanal çubuk ya da doğrudan/FPS modu), W/S gaz, A/D yana kayma, Shift/Ctrl yukarı/aşağı kayma, sağ tık yakınlaştırma.
  - **Arcade:** A/D otomatik yatışlı dönüş, Q/E yatış, W/S yunuslama.
  - **Klasik:** A/D yatış, Q/E dümen, W/S yunuslama.
- Nişan modu: Otomatik (imleç burnun önünde, öndeki en yakın düşmana ateş) ya da Fare; oto-nişan gücü 0,5.
- Gamepad desteği: uçuş ve tüm menüler (hangar ve mağazada dpad / sol çubuk en yakın düğmeye, A seç, B geri).
- Diğer tuşlar: Space / sol tık ateş, F güdümlü füze, B bomba ya da kahramanın özel yeteneği, kahramanın yana kaçışı (Fare şemasında Q/E, Arcade/Klasik'te Z/X), T oto-düzeltme, C kamera, orta tık imleci ortala, H kontrol panelini gizle, ESC duraklat / mağaza.
- Boss fazında gaz yok: yalnız sağ-sol (A/D) ve yukarı-aşağı (W/S) hareket; nişan ±45° ile sınırlı.

## 3. Uçaklar ve Kahramanlar (12)
| Uçak | Özellik | Açılma |
|---|---|---|
| Çift Kanatlı (WW1) | Sağlam, dengeli, yavaş | Baştan |
| Avcı (WW2) | Hızlı, atik | Baştan |
| Planör | Çok hafif, süzülür, hantal döner | Baştan |
| Atmaca | Hafif jet, çevik, kırılgan, silahlar %20 hızlı | Şahin-X'i yen |
| Kartal | Ağır jet, çok slot ve can | Zırhlı Yengeç'i yen |
| Yavru Köpekbalığı | En çevik, en az can, silahlar %45 hızlı | Çelik Köpekbalığı'nı yen |
| Uzay Jeti | Çok çevik, ince zırh, silahlar %20 hızlı | İblis'i yen |
| Roket | Çok hızlı ve dayanıklı, geniş döner, silahlar %45 hızlı | Melek'i yen |
| Hayalet | Uçan kanat, kararlı, geniş silah yuvası | 60.000 skor |
| Ay Savaşçısı (kahraman) | Değnek, yıldız büyüleri, özel: AY IŞIĞI; çok çevik, narin | Yıldız Büyücüsü'nü yen |
| Ki Kahramanı (kahraman) | Ki ateşi, özel: KAMEHAMEHA; en hızlı ivme | Ki Savaşçısı'nı yen |
| İmparator (kahraman) | Parmaklardan yıldırım, özel: YILDIRIM FIRTINASI; yavaş, dayanıklı | İblis'i yen |

- Kahramanlar insan figürü: dik duruş, kanat/motor yok, büyüyle uçar, anime sesleri, büyü parıltısı.
- Kahramanlara özel: B ile özel yetenek, Q/E (Arcade/Klasik'te Z/X) ile yana kaçış (Yıldız Adımı / Anlık Işınlanma / Karanlık Adım, kısa dokunulmazlık), omuzda uçan küçük (chibi) yardımcılar (taret yerine).
- Kahramanlar boss'a ek hasar verir (Ay ×1,45, Ki ×1,7, İmparator ×1,5): füze/taret eksiklerini kapatır.

## 4. Hangar ve Donanım
- Uçak seçimi; her uçağın donanımı ayrı ve kalıcı.
- Parçalar (kahramanlarda büyü adlarıyla):
  - Motor 4: Standart, Turbo, Hafif, Jet (güç kapasitesi 8–17).
  - Kanat 4: Standart, Uzun, Kısa, Delta.
  - Gövde 3: Hafif (12 can), Çelik Zırh (18), Ağır Zırh (28).
  - Uçak silahları 9: Makineli Tüfek, Ağır Top, Çift Namlu, Lazer Topu, Darbeli Lazer, Portal Lazeri, Saçma Topu, Plazma Topu, Ray Tüfeği.
  - Kahraman silahları 6: Yıldız Değneği, Ay Işını (Ay); Ki Topu, Ki Yağmuru (Ki); Güç Yıldırımı, Karanlık Küre (İmparator).
  - Kalkan 2: Kalkan Jeneratörü (+4, yenilenir), Güçlü Jeneratör (+8).
  - Füze 3: Güdümlü, Ağır, Sürü (rampa başına mühimmat, zamanla yenilenir).
  - Taret 2: Otomatik, Ağır (en yakın düşmana kendiliğinden ateş).
  - Boya 11 (Orijinal, Çöl, Kış, Kızıl Baron, Gece, Orman, Altın…).
- Güç kapasitesi ve ağırlık: parçalar motor gücünü harcar, ağırlık çevikliği düşürür.
- Yuvalar (silah, kalkan, füze, taret) boss yenerek ya da skorla açılır.
- Önerilen ateş gücü: aşamanın değerinin altında uyarı çıkar ama başlatılabilir; silahsız savaşa çıkılamaz.
- Yarıda kalan oyuna hangardan devam edilebilir.

## 5. Savaş Mekaniği
- Silah ısınması: sürekli ateşte ısınır, aşırı ısınınca kısa süre susar.
- Güç seviyesi (P güçlendirmesi): hasar ve paralel mermi hattı artar; ekstra canla geri dönünce düşer.
- Bomba: ekrandaki düşman mermilerini temizler, yakındaki düşmanlara ağır hasar verir.
- Seri öldürme (kombo): seri arttıkça skor çarpanı (en çok ×3).
- Düşman uzuv hasarı: kanat / kuyruk / motor vurulabilir; kanadı kopan uçak hemen ölmüş sayılır, yanarak takla atıp düşer, parçaları kopar.
- Vuruş geri bildirimi: kıvılcım, flaş, duman/alev hasar halleri, vuruş ve öldürme işaretleri, puan yazıları ("+puan KANAT", "ÇAKILDI").
- Oyuncu kalkanı (yenilenir) + gövde canı; savuşturma şansı; ekstra can (mağazadan) ile yeniden doğuş.
- Ölünce oyun biter (ekstra can yoksa): sonuç ekranı, tekrar oyna / hangara dön.

## 6. Düşmanlar
- Hava: Sürü avcısı, Avcı (dogfight), Ağır bombardıman (formasyonla düz geçiş), Kamikaze, Nişancı, As pilot (tek, sert, garanti güç düşürür).
- Yer: uçaksavar taretleri, binalar, komuta merkezi (üs); deniz geçişinde savaş gemileri.
- Organik dönüş (yavaş başlar, hızlanır, yavaşlayarak biter); arkadan ateş etmez (oyuncu görmediği uçaktan vurulmaz).
- Nişan alınca uyarı sesi ve göstergesi; nişan hatası zorluğa bağlı.
- Düşman canı oyuncunun ateş gücüne göre ölçeklenir (güçlü donanım düşmanı buharlaştırmaz); aşama başına +%12.
- Aynı anda az ama sert düşman (1–2 avcı, Ace Combat temposu).
- Tema düşmanları: Cehennem Kapısı'nda iblis, Gökyüzü Tapınağı'nda melek görünümü.
- Altın renkli (ödül taşıyan) düşmanlar güçlendirme düşürür.

## 7. Aşamalar ve Dünya
| Aşama | Ad | Orta boss | Ana boss | Üs |
|---|---|---|---|---|
| 1 | Sabah Devriyesi | Şahin-X | Çelik Köpekbalığı | Kıyı Üssü |
| 2 | Fırtına Hattı | Zırhlı Yengeç | Mekanik Ahtapot | Ada Üssü |
| 3 | Kızıl Hat | Hava Zırhlısı | Kızıl Ejderha | Kızıl Kale |
| 4 | Cehennem Kapısı | İblis | Ki Savaşçısı | Cehennem Kalesi |
| 5 | Gökyüzü Tapınağı | Melek | Yıldız Büyücüsü | Gökyüzü Tapınağı |

- Senaryolu dalgalar; orta boss savaşırken dalgalar bekler.
- Düşman üssü: komuta merkezi yıkılınca uçaksavarlar susar ve komutan (ana boss) gelir; yıkılmazsa süre sonunda yine gelir.
- Bazı aşamalarda "denizi geç": üsse denizden yaklaşılır, yolda savaş gemileri.
- Her aşamanın atmosferi (gökyüzü renkleri, ışık), müziği ve teması farklı.
- Komutan telsizi: dalga başına kısa mesaj; ilk oyunlarda öğretici ipuçları.

## 8. Boss'lar (12)
- Kodla üretilen mekanik / mitolojik gövdeler; her biri imza saldırısı + 1–2 özel saldırı:
  - Şahin-X: Füze Kilidi, yelpaze, kanat topu yaylımı
  - Çelik Köpekbalığı: ısırık dalışı, su halkası
  - Zırhlı Yengeç: kıskaç, kıskaç yelpazesi, kıskaç süpürmesi
  - Mekanik Ahtapot: dokunaç tokadı, mürekkep halkası, dokunaç yaylımı
  - Hava Zırhlısı: bomba halısı, bomba yağmuru, taret yaylımı
  - Kızıl Ejderha: ateş nefesi, ağız ışını, ateş sarmalı
  - İblis: çukurlar, cehennem sarmalı
  - Melek: kutsal ışık, tüy yelpazesi
  - Ki Savaşçısı: ki dalgası, ki patlaması, hamle
  - Yıldız Büyücüsü: yıldız çarkı, değnek ışını, yıldız yağmuru
  - Çelik Kartal: fırtına kanadı, pençe dalışı
  - Taş Dev: takip eden yumruklar, çekirdek ışını, kaya yağmuru
  - Hepsinde: perde duvarı (boşluktan geç)
- Tüm tehlikeler uyarılı ve kaçılabilir: kilit/uyarı çizgisi, hedef halkası, HUD ipucu ("BOŞLUK" okları, "RÜZGÂRA KARŞI KAY" gibi).
- Uzuvlar: silah uzuvları kopar ve o silah susar; taşıyıcı uzuvlar (kanat, yüzgeç) hasar alınca boss yavaşlar; kopan uzuv ödül düşürür.
- Gövde koruması: gerekli silah uzuvları kopana kadar gövde hasar almaz (mermi seker, payının bir kısmı hedef uzva gider).
- Aşama sonu boss'larında kopan uzuvlar faz atlatır.
- Ölüm: R-Type gibi uçlardan başlayıp aşama aşama patlar; ekrandaki mermiler temizlenir.
- Boss tam karşıda, çoğunlukla sabit durur; vur-kaç hamleleri hızlı.

## 9. Güçlendirmeler, Ekonomi ve Mağaza
- Güçlendirmeler 8: GÜÇ, KALKAN, FÜZE, BOMBA, ONARIM, AŞIRI YÜK (12 sn ateş hızı +%50), HURDA, İHA (iki yardımcı drone).
- Güçlendirmeler parlar, mıknatısla oyuncuya akar, süre sonunda kaybolur.
- Hurda: düşmanlardan (türe ve aşamaya göre, donanımdan bağımsız) ve seriden kazanılır; mağaza parası.
- Mağaza (ESC ya da aşama sonu): 4 kategoride 26 yükseltme, seviyeli ve artan fiyatlı (seviye başına ×1,6; tamamı ~10.500 hurda):
  - Silah: kritik mermi, atış hızı, mermi hızı, delici mermi, ısı dayanımı, soğutucu, hızlı devreye alma.
  - Kalkan/gövde: kalkan kapasitesi, yenilenme hızı, yenilenme gecikmesi, zırh plakası, savuşturma.
  - Füze/taret: füze hasarı, mühimmat, yenilenme, yönlendirme, taret ateş hızı, taret menzili.
  - Uçuş/ekonomi: motor itkisi, yatış çevikliği, hurda çarpanı, seri bonusu, indirim, mıknatıs, şans/ganimet, ekstra can.
  - Sarf malzemeleri: Acil Onarım, Kalkan Şarjı, Füze dolumu.
- Aşamalar arası kısmi onarım, kalkan ve füze dolumu.

## 10. İlerleme, Açılanlar ve Madalyalar
- Uçaklar ve donanım yuvaları boss yenerek ya da skorla açılır (kalıcı).
- Rekor skor, oynama ve zafer sayısı kalıcı.
- 13 madalya: İlk Zafer, Kusursuz Uçuş, Kombo Ustası, Yüz Bin, Çeyrek Milyon, Çelik Sinir (zor mod), Boss Avcısı (Boss Rush), Sonsuz Yolcu, Hava Hâkimi (500 düşman), Kamikaze Avcısı, Nişancı Avcısı, Gemi Batırıcı, Dev Avcısı (25 boss). Hangarda madalya paneli.

## 11. Oyun Modları ve Zorluk
- **Kampanya:** 5 aşama.
- **Sonsuz Savaş:** zaferden sonra aynı oyuna devam; aşamalar tekrar eder, dalgalar kalabalıklaşır, boss'lar her turda güçlenir (Kartal ve Taş Dev araya girer).
- **Boss Rush:** hangardan seçilir; yalnız boss'lar, 6 tur (son tur Çelik Kartal + Taş Dev).
- **Zorluk:** Kolay / Normal / Zor; düşman canı, nişan hatası, ateş sıklığı, boss hızı/hasarı/uyarı süresi ve skor çarpanı değişir.

## 12. Arayüz (HUD) ve Menüler
- HUD: can ve kalkan çubukları, skor ve rekor, aşama başlığı, güç/bomba/füze göstergeleri, hurda, üs hedefi ve mesafesi, radar, ufuk göstergesi, hedef kutuları ve mesafe, boss can çubuğu ve uzuv çubukları, duyuru şeridi, tehdit okları, hasar yönü yayları, kontrol yardım paneli.
- Menüler: hangar, duraklat menüsü, ayarlar, mağaza, aşama sonu ekranı (puan dökümü, sonraki aşama, mağaza, hangara dön), sonuç ekranı (tekrar oyna, hangara dön, Sonsuz Savaş'a devam).
- Ayarlar: ana ses, müzik, fare hassasiyeti, kamera sarsıntısı, kamera mesafesi, fare Y ekseni, kontrol şeması, fare modu, nişan modu, zorluk, hız efekti.

## 13. Görsel ve Ses
- Prosedürel müzik: her aşamanın kendi tonu, temposu ve bölümleri; ayrı boss parçası.
- Prosedürel efekt sesleri, motor sesi, kahraman sesleri (anime tarzı ünlemler).
- Motor alevi ve duman, pervaneler, namlu ateşi, patlamalar, kahraman büyü parıltısı.
- Hız hissi: ekran çizgileri + bulanıklık (kapatılabilir), boss fazında bulut ve köpük şeritleri.
- Kamera sarsıntısı, ekran kararması geçişleri, kameraya çok yaklaşan nesnelerin küçülmesi (ekranı kaplamasın).

## 14. Test ve Geliştirici Araçları (yalnız editör / development build)
- Atomic Console (` ya da F1) ve hileler; R/P ile yeniden doğma, 1–8 ile savaşta uçak değiştirme.
- Paralel bot koşucusu (Multiplayer Play Mode): dalga, boss, akış (tam oyun, Boss Rush, Sonsuz Savaş) ve ölüm senaryoları.
- Build duman testi: development build'i otomatik oynatıp ekran görüntüsü, hata ve performans ölçümü.
- Yayın build'inde test araçları kapalı.

# Professor Layton and the Curious Village Türkçe Yama

Nintendo DS oyunu **Professor Layton and the Curious Village** (ABD) için ticari olmayan, tam Türkçe hayran çevirisi.

**Sürüm:** v1.1, 23.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

| | |
|---|---|
| ![Professor Layton: Türkçe bulmaca metni](img/ekran-1.webp) | ![Professor Layton: Luke ve Layton, Reinhold Malikanesi'ne gitmelidir.](img/ekran-2.webp) |
| ![Professor Layton: köy haritası, Reinhold Malikanesi'ne git!](img/ekran-3.webp) | ![Professor Layton: Türkçe bulmaca dizini](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Professor Layton and the Curious Village (USA) |
| Diğer adı | ... (USA, Australia), aynı dosya |
| Oyun kodu | A5FE |
| Dosya boyutu | 67.108.864 bayt (64 MB) |
| SHA-1 | `dd2841e98b0301831c617e401d8400f7adc394b0` |

Yama **yalnızca bu sürümde** çalışır. Avrupa sürümü (A5FP), Japonca sürüm ya da önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `68ae7c0379319ff26f232a5ce0dea43344aafc53`

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/professor-layton/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `Professor Layton and the Curious Village (USA).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `Professor Layton (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Professor Layton and the Curious Village (USA).nds" "Professor Layton TR v1.1.xdelta" "Professor Layton (TR).nds"
```

### v1.0'dan güncelleme
v1.0'ı kurduysanız küçük güncelleme yamasını o ROM'a uygulayabilirsiniz: `Professor Layton TR v1.0 - v1.1 (güncelleme).xdelta`. Yalnız v1.0 Türkçe ROM'a uygulanır (SHA-1 `80d3836c8c90c4ccf455cb5aac1b2eee041ac0f6`). Emin değilseniz temiz ROM'a tam yamayı uygulayın.

## Neler çevrildi

- Tüm konuşmalar, bulmaca soruları, ipuçları ve çözümler
- Gizemler, günlük, Han, Ekstralar, menüler ve kayıt ekranı
- Bulmaca düğmeleri, bulmacalardaki yazılı resimler, öğreticiler, bavul, başlık ekranı ve "Şimdiye Kadar Olanlar"
- Sözcük oyununa dayanan bulmacalar Türkçede yeniden kuruldu, cevaplar Türkçe yazılıyor
- Fonta Türkçe harfler eklendi

Kişi adları ve "Picarat" aynen bırakıldı.

**Yazılı cevaplar:** Harfle cevap verilen bulmacalarda harfleri büyük harfle yazın. Oyunun yazı tanıyıcısı yalnız İngiliz alfabesini bilir; cevaplar buna göre seçildi, hiçbirinde Ç, Ğ, Ö, Ş, Ü yoktur. İ gereken yerde I yazın. I harfini tek çizgi olarak yazarsanız oyun L okuyabilir; üstüne ve altına kısa çizgi koyun.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denenmedi |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- 76 numaralı bulmacanın cevabı İngilizce. Kelime oyunu resimlere bağlı olduğu için Türkçeleştirilemedi, soru metninde kelimelerin anlamı açıklanıyor.
- Bazı küçük resimlerde İngilizce yazı kaldı: Wi-Fi gazete ekranları ve Bulmaca Dizini'ndeki küçük bulmaca resimleri.
- Ara videoların sesi İngilizce; konuşmalar Türkçe altyazılı.

## Test

melonDS ile oyunun başı oynandı: başlık, açılış, ilk bulmacalar (1, 2, 4, 6, 7), bavul, günlük, gizemler, bulmaca dizini, kayıt. v1.1'de değişen 115, 117 ve 140 numaralı bulmacalar deneme sürümünde açılıp Türkçe cevaplarıyla çözüldü. Altyazılı 11 ara video ekransız emülatörde tek tek açılıp baştan sona izlendi; hikâyedeki yerlerinde ve gerçek DS'te görülmedi.

Oyun içinde henüz görülmeyenler: sonraki bölümler ve onlardaki bulmacalar. Gerçek konsolda (flaş kart), DSi'de ve 3DS'te denenmedi. İlerleyen bölümlerden gelen bildirimler özellikle değerli.

## Kayıt dosyası

İngilizce sürümde başladığınız oyuna devam edebilirsiniz. Kayıt ROM'un içinde değil, yanındaki `.sav` dosyasında durur: `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Professor Layton (TR).sav`).

Emülatör kayıt anları (save state) kullanmayın; oyunun kendi kayıt noktasını kullanın.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük bir yama çıkarsa o yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar. Güncellemeden önce oyunun içinden kaydedin; yeni ROM'a eskisinin adını verin ya da `.sav` dosyasının adını yeni ROM'un adına çevirin.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer, kabul edilmeyen bir cevap ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu (bulmacaysa numarasıyla) belirterek yazın.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.1** (23.12.2026): üç bulmacanın cevabı ve küçük resimler Türkçe, ara videolar Türkçe altyazılı, not kalemi düzeldi
- **v1.0** (10.12.2026): ilk sürüm

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Professor Layton and the Curious Village ve tüm içeriği LEVEL-5 ve Nintendo'ya aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.1 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.1 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v0.9 (test sürümü) | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Pokémon Black | v0.3.3 (beta) | [pokemon-black-tr](https://github.com/tetsu859/pokemon-black-tr) |

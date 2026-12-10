# Klavye

*[English](README.md)*

**Hiçbir izin istemeyen, internet izni bile olmayan hafif bir Android Türkçe Q klavyesi.**

<p>
  <img src="docs/oneri.png" width="49%" alt="Metin alanının altında açık Klavye: Türkçe karakter kullanmadan 'cok' yazılmış, öneri şeridinde 'çok' çıkıyor">
  <img src="docs/uzun-basma.png" width="49%" alt="x tuşuna uzun basınca ₺ $ £ € ¢ ¥ penceresi açılıyor, öneri şeridinde 'yür' için öneriler var">
</p>

Solda: Türkçe karakter kullanmadan `cok` yazıldı, öneri şeridinin ortasında `çok` var. Sağda: `x` tuşuna uzun basınca para birimi sembolleri açılıyor. Ekran görüntüleri 0.2.0 sürümünden, Android 15 emülatöründe alındı.

Klavye, Kotlin ile sıfırdan yazılmış native bir Android giriş yöntemidir. Tuş yerleri, tuş genişlikleri, sayı satırı ve uzun basma karakterleri SwiftKey'in Türkçe Q düzenini izler; SwiftKey kullananlara tanıdık gelir. Ama küçük ve gizliliğe saygılı olacak şekilde yazıldı:

- **İzin yok.** Release APK hiçbir izin tanımlamaz, dolayısıyla klavye ağa çıkamaz. Yazdıkların, öğrendiği kelimeler ve pano geçmişin cihazda kalır.
- **Yaklaşık 410 KB.** Release APK'nın boyutu bu; 60.000 kelimelik Türkçe sözlük dahil.
- **Üçüncü taraf kütüphane yok.** AndroidX bile yok. Yalnız Android framework ve Kotlin standart kütüphanesi kullanılır.

**[Son APK'yı indir](https://github.com/SelmanBoray/Klavye/releases/latest)** (Android 8.0+)

## Neden

Yazarın telefonunda SwiftKey sık sık donup "uygulama yanıt vermiyor" hatası veriyordu, klavye bazen hiç açılmıyordu. Amaç aynı düzeni ağırlığı olmadan elde etmekti: hesap yok, bulut yok, telemetri yok, yalnız klavye.

## Özellikler

- **Uzun basınca semboller ve şapkalı harfler**: `a` için `@ â`, `i` için `÷ î`, `x` için `₺ $ £ € ¢ ¥`. `123` tuşunun arkasında iki sembol sayfası var.
- **Kelime önerileri**, 60.000 kelimelik Türkçe sıklık sözlüğünden. Türkçe karakter kullanmadan yazabilirsin: `cok` yazınca `çok` önerilir.
- **Yazdıkça öğrenir.** Kullandığın kelimeleri ve hangi kelimenin hangisinden sonra geldiğini hatırlar, bununla sonraki kelimeyi tahmin eder.
- **Emoji paneli**, son kullanılan emojilerle.
- **Pano geçmişi**: emoji tuşuna uzun bas. Son 20 öğe bellekte bir saat tutulur; sabitlediklerin cihazda saklanır.
- **Kelime kelime silme**: silme tuşuna basılı tut.
- **Shift** küçük, büyük, caps lock arasında döner. Metin alanı boşalınca (ör. mesaj gönderilince) caps lock kendiliğinden kapanır. Uygulama istediğinde cümle başı otomatik büyük harf olur.
- Her tuşta kısa **önizleme balonu** ve koyu tema.

### Gizlilik ayrıntıları

- Uygulama `INTERNET` dahil hiçbir izin tanımlamaz.
- Şifre alanlarında öneri ve öğrenme kapalıdır.
- Bir uygulama klavyeden öğrenmemesini istediğinde (ör. tarayıcının gizli sekmesi, `IME_FLAG_NO_PERSONALIZED_LEARNING` ile) Klavye öğrenmez.
- Android yedeklemesi kapalıdır (`allowBackup="false"`); öğrenilen kelimeler bulut yedeğine kopyalanmaz.

## Kurulum

1. Telefonda [son sürümden](https://github.com/SelmanBoray/Klavye/releases/latest) `Klavye-<sürüm>.apk` dosyasını indir.
2. Dosyayı aç; Android bilinmeyen kaynaktan yükleme izni isteyince, dosyayı açan uygulamaya izin ver. Xiaomi/HyperOS ek bir güvenlik uyarısı gösterebilir.
3. **Klavye** uygulamasını aç. Kurulum ekranındaki bir düğme klavyeyi sistem ayarlarında etkinleştirir, diğeri varsayılan klavye yapar.

**İndirmeyi doğrulama (isteğe bağlı).** APK'nın imza sertifikasının SHA-256 parmak izi:

```
4D:08:B2:E0:1D:49:65:C7:27:7D:99:85:EF:47:B3:D7:FA:E8:54:44:2E:A3:A2:F4:52:AC:05:A3:EF:BB:D8:5C
```

`apksigner verify --print-certs Klavye-<sürüm>.apk` ile kontrol edilebilir. Güncellemeler aynı anahtarla imzalanır; yeni sürüm eskisinin üstüne kurulur.

## Nasıl yapıldı

Uygulama yaklaşık 5.400 satır Kotlin (artı yaklaşık 650 satır test). Klavye özel bir `View` üzerine çiziliyor; XML layout dosyası yok.

| Yol (`app/src/main/java/com/selman/klavye/` altında) | Ne yapar |
| --- | --- |
| `KlavyeService.kt` | `InputMethodService`: alan türünü tanıma, düzenleme, shift ve öneri akışı |
| `layout/` | Düzen tanımları. Tuş genişlikleri klavye genişliğinin yüzdesi olarak |
| `view/` | Klavye çizimi, öneri satırı, tuş önizlemesi ve uzun basma pencereleri |
| `suggest/` | Öneri motoru ve cihaz üstünde öğrenme |
| `input/` | Shift durum makinesi ve kelime yardımcıları |
| `emoji/`, `clipboard/`, `setup/` | Emoji paneli, pano geçmişi, kurulum ekranı |

Göz atmaya değer birkaç ayrıntı:

- **Android bağımlılığı olmayan öneri motoru.** [`SuggestionEngine.kt`](app/src/main/java/com/selman/klavye/suggest/SuggestionEngine.kt) saf Kotlin, bu yüzden JVM'de birim testiyle sınanıyor. Sözlük, kelime başına nesne olmadan tek bir `CharArray` içine paketleniyor, şapkasız/noktasız biçime (ç→c, ğ→g, ı→i, ...) göre sıralanıyor ve her önek için iki ikili aramayla taranıyor. Skor; sözlük sıklığını, kelimeyi ne kadar kullandığını ve kelime çifti (bigram) sayılarını birleştiriyor.
- **Uygulamayla daha az gidip gelme.** Servis imleç öncesi metnin kendi kopyasını tutuyor; editörden yalnız klavye dışında bir şey değişince (imleç taşınınca, uygulama alanı temizleyince) yeniden okuyor.
- **Baştan küçük.** Kütüphane yok; release derlemede R8 ile kod ve kaynak küçültme açık.
- **Yeniden üretilebilir veri.** [`tools/build_dict.py`](tools/build_dict.py) sözlüğü kaynak listesinden üretir; [`tools/gen_emoji.py`](tools/gen_emoji.py) emoji tablosunu Unicode'un `emoji-test.txt` (15.1) dosyasından üretir.

## Kaynaktan derleme

Gereksinimler: JDK 17 veya üstü ve Android SDK (compile SDK 36). Gradle wrapper depoda var.

```
./gradlew assembleRelease
```

Windows'ta `gradlew.bat assembleRelease`. Çıktı: `app/build/outputs/apk/release/app-release.apk`. Kurmak için:

```
adb install -r app/build/outputs/apk/release/app-release.apk
```

Kendi anahtarınla imzalamak için `~/.gradle/gradle.properties` dosyasına şunları ekle:

```
KLAVYE_STORE_FILE=/yol/anahtar.jks
KLAVYE_STORE_PASSWORD=...
KLAVYE_KEY_ALIAS=...
KLAVYE_KEY_PASSWORD=...
```

Bunlar yoksa release APK debug anahtarıyla imzalanır. Kendi telefonunda denemek için yeterli, ama yayımlanan APK'nın üstüne kurulamaz; önce onu kaldırmak gerekir.

Birim testleri (JVM: shift mantığı, kelime yardımcıları, öneri motoru; 79 test):

```
./gradlew testReleaseUnitTest
```

## Sınırlar

- Otomatik düzeltme ve kaydırarak yazma bilerek yok.
- Ayar ekranı yok; tek tema koyu tema.
- Yalnız Türkçe.
- Yalnız Redmi Note 13 Pro 4G (HyperOS 3, Android 16) üzerinde denendi. Cihazında sorun çıkarsa issue açabilirsin.

## Lisans

Kod [MIT Lisansı](LICENSE) ile yayımlanmıştır.

Sözlük [`app/src/main/assets/dict/tr.txt`](app/src/main/assets/dict/tr.txt), Hermit Dave'in [FrequencyWords](https://github.com/hermitdave/FrequencyWords) projesinden (OpenSubtitles 2018 tabanlı) türetilmiştir ve CC BY-SA 4.0 lisanslıdır. Ayrıntı: [`KAYNAK.txt`](app/src/main/assets/dict/KAYNAK.txt).

Bu proje Microsoft veya SwiftKey ile bağlantılı değildir, onlar tarafından desteklenmez. SwiftKey, Microsoft'un ticari markasıdır; ad yalnızca klavye düzenini tanımlamak için geçer. Klavye SwiftKey'e ait kod, görsel ya da dosya içermez.

## Google Play kapalı test hazırlığı + gizlilik sertleştirme

Uygulamayı Play kapalı test kanalına yüklenebilir hâle getirir ve "cihazdan sadece şifreli yedek çıkar" iddiasını kodla tutarlı yapar.

### Değişiklikler

#### 1. Release imzası (`android/app/build.gradle.kts`, `android/key.properties.example`)
Release build, git'e girmeyen `android/key.properties` içindeki upload keystore ile imzalanır. Dosya yoksa build yine çalışır ama debug anahtarıyla imzalanır ve Gradle bir uyarı basar.
- ✅ Artı: Play, debug imzalı paketleri kabul etmez; bu değişiklik zorunlu.
- ❌ Eksi: Keystore ve şifreleri güvenli yerde yedeklenmeli. Kaybolursa upload anahtarı Play Console'dan sıfırlatılabilir (Play App Signing açık olduğu için uygulama kaybolmaz).
- ⚠️ Yan etki: Upload anahtarının **ve** Play App Signing anahtarının SHA-1 değerleri Google Cloud'daki Android OAuth istemcisine eklenmezse, Play'den kurulan sürümde Google ile giriş (Drive yedeği) çalışmaz.

#### 2. Target/compile SDK en az 36
`maxOf(flutter.targetSdkVersion, 36)`: Flutter'ın varsayılanı zaten 36 veya üstüyse hiçbir şey değişmez.
- ✅ Artı: Play'in API 36 şartını garanti eder.
- ⚠️ Yan etki: Android 16 davranış değişiklikleri (edge-to-edge, predictive back). Android 15/16 cihazda tüm ekranlar kontrol edilmeli.

#### 3. Android Auto Backup kapatıldı (`allowBackup="false"`)
- ✅ Artı: Şifresiz SQLite veritabanı ve SharedPreferences, Android'in bulut yedeğine gitmez. Buluttaki tek kopya, uygulamanın parolayla şifrelenmiş yedeğidir.
- ❌ Eksi: Uygulama içi yedeği kullanmamış bir kullanıcı, telefonu sıfırlarsa veya kaybederse portföyünü geri alamaz.
- ⚠️ Yan etki: Android 12+ cihazlarda kablo veya Wi-Fi ile **doğrudan cihazdan cihaza aktarım** çalışmaya devam eder; bu aktarım buluta uğramaz. Bu da telefon değiştirmenin en yaygın yolunu korur. Ticker tercihleri de artık otomatik yedeklenmez.

#### 4. Cleartext HTTP sadece debug sürümünde
`usesCleartextTraffic` ana manifest'ten kaldırıldı, sadece `src/debug/AndroidManifest.xml` içinde açık.
- ✅ Artı: Release sürümü sadece HTTPS kullanır; Data safety formundaki "aktarımda şifreli" beyanıyla tutarlı.
- ⚠️ Yan etki: `http://` adresli bir backend'e bağlanan release/profile build'leri çalışmaz.

#### 5. Fontlar uygulamaya gömüldü (`assets/google_fonts/`, `lib/main.dart`)
Inter (400–900) ve IBM Plex Sans (400–700) statik TTF dosyaları eklendi. Dosyalar Google Fonts'un variable fontlarından üretildi ve Latin + Latin Extended (Türkçe dahil), noktalama, para birimi (₺ € $), ok ve şekil karakterleriyle sınırlandı. `GoogleFonts.config.allowRuntimeFetching = false` ayarlandı ve OFL lisansları `LicenseRegistry`'ye kaydedildi.
- ✅ Artı: Uygulama Google'ın font sunucularına hiç bağlanmaz (IP adresi gitmez); ilk açılış çevrimdışıyken de doğru fontla çalışır.
- ❌ Eksi: Uygulama yaklaşık 1,6 MB büyür.
- ⚠️ Yan etki: Alt küme dışındaki bir karakter (örneğin Kiril) sistem fontuyla görünür. IBM Plex Sans'ta 700 üstü ağırlık olmadığı için w800/w900 isteyen Plex stilleri Bold'a düşer (önceden de aynıydı).

#### 6. Kimlik temizliği
`pubspec.yaml` açıklaması ve `web/manifest.json` içindeki ad ve açıklama, Flutter şablon metinlerinden Yastık6'ya çevrildi.

### Kod değişikliği gerektirmeyen kararlar
- **Data safety → "Veri toplanmıyor / paylaşılmıyor".** Gerekçe: portföy cihazda kalıyor; yedek uçtan uca şifreli ve kullanıcının kendi Drive `appDataFolder` klasörüne gidiyor; Google hesabı e-postası sadece ekranda gösteriliyor ve geliştiriciye gönderilmiyor. Risk: İnceleme Google Sign-In'i toplama sayarsa form düzeltme talebi gelebilir; o durumda "E-posta adresi / Kullanıcı ID'si, Hesap yönetimi, isteğe bağlı" olarak güncellenir.
- **Uygulama ikonu bu PR'da yok.** Mevcut logo yatay bir yazı logosu; kare bir ikon tasarımı ayrı bir iş olarak yapılacak (`flutter_launcher_icons` ile).

### Nasıl test edilir
1. `flutter pub get && flutter analyze && flutter test`
2. `cp android/key.properties.example android/key.properties`, değerleri doldur, sonra `flutter build appbundle --release`
3. Hedef SDK'yı ve imzayı kontrol et: Play Console → App bundle explorer, ya da `bundletool dump manifest --bundle build/app/outputs/bundle/release/app-release.aab | grep -E "targetSdk|allowBackup|usesCleartext"`
4. Uçak modunda, temiz kurulumla uygulamayı aç: başlıklar Inter, gövde metni IBM Plex Sans ile görünmeli; konsolda google_fonts hatası olmamalı.
5. Ayarlar → Uygulama → Lisanslar ekranında `google_fonts` girişini gör.
6. Release build'de Drive yedeği al ve geri yükle (OAuth istemcisine SHA-1 eklendikten sonra).

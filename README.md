# Multi Control

Bridge ile Windows bilgisayarını ve Android telefonunu aynı Wi-Fi ağında birlikte kullan. Telefonu ikinci ekrana dönüştür, PC’yi dokunarak yönet, ses çıkışını seç, dosya ve pano metni aktar. Uygulama iki cihazda da **Bridge** adıyla görünür.

## Windows 1.7.1 ve Android 1.7

[Windows 11 x64 kurulumunu indir](https://github.com/atakanarici-hub/Multi-Control/releases/download/v1.7.1/Multi-Control-Windows-1.7.1-Setup.exe) · [Android APK’sını indir](https://github.com/atakanarici-hub/Multi-Control/releases/download/v1.7.1/Multi-Control-Android-1.7.apk)

Windows 11 x64 ve kablosuz hata ayıklama destekli Android 11 veya üzeri gerekir. Galaxy S21 FE ile denendi. Windows yükleyicisi kod imzalama sertifikası taşımıyor. İndirdiğin dosyanın SHA-256 değerini [sürüm sayfasındaki](https://github.com/atakanarici-hub/Multi-Control/releases/tag/v1.7.1) değerle karşılaştırabilirsin.

## İlk bağlantı

1. PC’de önceki Bridge açıksa sistem tepsisinden **Bridge’den çık** seçeneğine tıkla. EXE’yi çalıştır ve Bridge’i aç. Başlangıçta çalışmayı kurulumda veya tepsi menüsünde seçebilirsin.
2. APK’yı telefonda açıp kur. İstersen bu adımı atlayıp eşleştirmeden sonra PC’de **Telefon paneli → APK yükle / güncelle** seçeneğini kullan. Windows kurulumu aynı APK’yı içerir.
3. İki cihazı aynı güvenilir Wi-Fi ağına bağla. Telefonda **Ayarlar → Telefon hakkında → Yazılım bilgileri → Yapım numarası** satırına yedi kez dokun. Menü adları üreticiye göre değişebilir.
4. **Geliştirici seçenekleri → Kablosuz hata ayıklama → Eşleştirme koduyla cihaz eşleştir** bölümünü aç. Bu izin bilgisayara telefon üzerinde geniş yetki verir. Yalnızca kendi bilgisayarını eşleştir ve kodu paylaşma.
5. Açılan penceredeki IP:port ve altı haneli kodu PC’de Bridge’in ilk bölümüne girip **Eşleştir** seçeneğine tıkla.
6. Telefonda bir önceki sayfaya dön. Oradaki IP:port bilgisini Bridge’in ikinci bölümüne girip **Bağlan** seçeneğine tıkla. İki port genellikle farklıdır. Telefonda Bridge’i aç.
7. Sonraki açılışlarda Bridge kayıtlı telefonu arar. Bağlantı bekleniyorsa aynı ağda olduğunu ve kablosuz hata ayıklamanın açık olduğunu kontrol et. PC’de **Yeniden bağlan** seçeneğini kullan. Ağ otomatik keşfi engelliyorsa güncel bağlantı adresini tekrar gir.

## İsteğe bağlı özellikler

- **İkinci ekran** için kurulumda seçili gelen sürücü seçeneğini açık bırak ve Windows yönetici isteğini onayla. Ekran kısa süre yanıp sönebilir. Yeni sürücü kurulumunda ayar dosyası yoksa S21 FE için 1560 × 720, 1872 × 864 ve 2340 × 1080 modları eklenir. Mevcut sürücü ve ayarlar korunur. Gerekirse Başlat → Multi Control → İkinci ekran sürücüsünü kur ile yeniden dene. Ana ekran yansıtma için sürücü gerekmez.
- **Telefon mikrofonu** için Windows’ta Bridge → Telefon paneli → **VB-CABLE indir ve aç** seçeneğine tıkla. İnternet bağlantısı gerekir. Bridge resmi paketi indirir, doğrular ve açar. Üreticinin penceresinde Install Driver seçip bilgisayarı yeniden başlat. Bridge’de CABLE Input, görüşme uygulamasında CABLE Output seç. [VB-CABLE](https://vb-audio.com/Cable/) bağış desteklidir ve kendi kurulumuyla sunulur. Zaten kuruluysa bu adımı atla.
- Kamera desteği Windows ve telefonun desteklediği özelliklere bağlıdır. Windows’un bağlı kamera özelliği için Windows’a Bağlantı eşleştirmesi ayrıca gerekir.

## Kapatma ve kaldırma

Çarpı uygulamayı sistem tepsisine gizler. Tamamen kapatmak için tepsiden **Bridge’den çık** seçeneğini kullan. Windows Ayarları’ndan Multi Control’ü, telefondan Bridge’i kaldırabilirsin. Eşleştirme yetkisini iptal etmek için telefonda kablosuz hata ayıklama menüsünden bilgisayarı unut.

## Bileşenler

Windows paketi [scrcpy 5.2 ve ADB](https://github.com/Genymobile/scrcpy/releases/tag/v5.2) ile [NAudio 1.10.0](https://github.com/naudio/NAudio/tree/v1.10.0) içerir. Lisans bildirimleri kurulum klasöründedir. [Virtual Display Driver 26.12.3](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases/tag/26.12.3) ve [NefCon 1.14.0](https://github.com/nefarius/nefcon/releases/tag/v1.14.0) Windows paketine dahildir. Bridge kaldırıldığında sistem sürücüleri korunur.

# Multi Control

Telefonu ve bilgisayarı aynı Wi-Fi ağında kablosuz kullan. PC ekranını telefondan yönetebilir, telefonu ikinci ekrana dönüştürebilir, ses, dosya ve pano metni aktarabilirsin. Uygulama iki cihazda da **Bridge** adıyla açılır.

**[Windows 10 ve 11 için indir (64 bit)](https://github.com/atakanarici-hub/Multi-Control/releases/download/v1.8.0/Multi-Control-Windows-1.8.0-Setup.exe)** · [Android APK’sını indir](https://github.com/atakanarici-hub/Multi-Control/releases/download/v1.8.0/Multi-Control-Android-1.8.apk)

Windows 10 22H2 veya Windows 11 yüklü bir x64 bilgisayar ve kablosuz hata ayıklamayı destekleyen Android 11 veya daha yeni bir telefon gerekir. Windows kurulumu APK’yı da içerir.

**[Windows 10 22H2 için ikinci ekran düzeltmesini indir](https://github.com/atakanarici-hub/Multi-Control/releases/download/v1.8.0/Multi-Control-Win10-1.8.0-Display-Fix.exe)** — Tam kurulum paketidir. Bridge’i sistem tepsisinden kapat, paketi çalıştır ve ikinci ekran sürücüsünü seçili bırak. Yönetici onayından sonra gerekirse bilgisayarı yeniden başlat. Android 1.8 aynı kalır.

## Güncelleme

1.7.x kullanıyorsan önce sistem tepsisinden **Bridge’den çık** ile kapatıp yukarıdaki Windows kurulumunu bir kez çalıştır. Ardından **Telefon paneli → APK güncelle** ile telefonu güncelle. Yeniden eşleştirme gerekmez.

1.8.0 ve sonraki sürümlerde Bridge açılışta ve 12 saatte bir güncelleme arar. Bildirime veya **Güncellemeleri denetle** düğmesine tıkla. Onay verdiğinde kurulum dosyası indirilir ve doğrulanır. Açık paylaşımlar kapanır.

## İlk bağlantı

1. Windows kurulumunu çalıştır ve Bridge’i aç. Güncelleme yapıyorsan önce sistem tepsisinden **Bridge’den çık** seçeneğini kullan.
2. Telefonu ve PC’yi aynı güvenilir Wi-Fi ağına bağla. Telefonda **Ayarlar → Telefon hakkında** bölümünde **Yapım numarası** satırına yedi kez dokun. Bu satır **Yazılım bilgileri** altında olabilir.
3. **Geliştirici seçenekleri → Kablosuz hata ayıklama → Eşleştirme koduyla cihaz eşleştir** yolunu aç. Bu işlem bilgisayara telefon üzerinde geniş yetki verir. Yalnızca kendi bilgisayarını eşleştir.
4. Açılan penceredeki adresi (IP:port) ve altı haneli kodu PC’de ilk bölüme girip **Eşleştir**’e tıkla.
5. Telefonda bir önceki sayfaya dön. Buradaki **IP adresi ve bağlantı noktası** değerini PC’de ikinci bölüme girip **Bağlan**’a tıkla. İki ekrandaki portlar genellikle farklıdır.
6. Telefonda Bridge henüz kurulu değilse PC’de **Telefon paneli → APK yükle / güncelle** seçeneğini kullan. Ardından telefonda Bridge’i aç.

Bridge sonraki açılışlarda telefonu otomatik arar. Bağlantı bekleniyorsa kablosuz hata ayıklamanın açık olduğunu kontrol et ve PC’de **Yeniden bağlan**’ı seç. Gerekirse 5. adımı güncel adresle tekrarla.

## Özellikler

- **İkinci ekran** için kurulumda ekran sürücüsünü seçili bırak ve yönetici isteğini onayla. Telefonda **Bilgisayar ekranı** bölümünden konumu ve çözünürlüğü seç. Yalnızca ekran yansıtacaksan sürücü gerekmez.
- **Telefon mikrofonu** için PC’de **Telefon paneli → VB-CABLE indir ve aç** seçeneğini kullan. **Install Driver** düğmesine tıkla ve PC’yi yeniden başlat. Bridge’de **CABLE Input**, görüşme uygulamasında **CABLE Output** seç.
- **Ses merkezi** bölümünde **Telefon** seçildiğinde Bridge varsayılan PC çıkışını sessize alır. Aktarım bittiğinde önceki sessiz ayarını geri yükler.
- **Web kamerası** için telefonda **Araçlar → Bridge Camera** altında ön veya arka kamerayı seç. Kamera iznini ver ve telefonu yatay tut. Kamerayı başlattıktan sonra 64 bit DirectShow destekleyen görüşme uygulamanda **Bridge Camera** seç. Kamera listesi yenilenmezse görüşme uygulamasını yeniden aç. Telefondan çıkınca yayın durur.
- **İkinci ekran açılmıyorsa** PC’de **Ekran paylaşımı → Ekranı onar** düğmesine bas ve yönetici onayı ver. Paylaşım kapalıyken sanal ekranın etkin olmaması normaldir. Gerekirse telefondan 1280 × 720 çözünürlüğünü seç.

Pencereyi kapatınca Bridge sistem tepsisinde çalışmaya devam eder. Tamamen kapatmak için tepsi simgesine sağ tıklayıp **Bridge’den çık**’ı seç.

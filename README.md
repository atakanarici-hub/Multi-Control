# Multi Control

Telefonu ve bilgisayarı aynı Wi-Fi ağında kablosuz kullan. PC ekranını telefondan yönetebilir, telefonu ikinci ekrana dönüştürebilir, ses, dosya ve pano metni aktarabilirsin. Uygulama iki cihazda da **Bridge** adıyla açılır.

**[Windows 10 ve 11 için indir (64 bit)](https://github.com/atakanarici-hub/Multi-Control/releases/download/v1.8.3/Multi-Control-Windows-1.8.3-Setup.exe)** · [Android APK’sını indir](https://github.com/atakanarici-hub/Multi-Control/releases/download/v1.8.3/Multi-Control-Android-1.8.3.apk)

Windows 10 22H2 veya Windows 11 yüklü bir x64 bilgisayar ve kablosuz hata ayıklamayı destekleyen Android 11 veya daha yeni bir telefon gerekir. Windows kurulumu APK’yı da içerir.

Kurulum Windows sürümünü otomatik algılar ve uygun sanal ekran sürücüsünü seçer. İkinci ekranı kullanmak istiyorsan sürücü seçeneğini açık bırak.

## Güncelleme

1.7.x kullanıyorsan önce sistem tepsisinden **Bridge’den çık** ile kapatıp yukarıdaki Windows kurulumunu bir kez çalıştır. Ardından **Telefon paneli → APK güncelle** ile telefonu güncelle. Yeniden eşleştirme gerekmez.

1.8.0 ve sonraki sürümlerde Bridge açılışta ve 12 saatte bir güncelleme arar. Bildirime veya **Güncellemeleri denetle** düğmesine tıkla. Onay verdiğinde kurulum dosyası indirilir ve doğrulanır. Açık paylaşımlar kapanır.

## İlk bağlantı

1. Windows kurulumunu çalıştır ve Bridge’i aç. Güncelleme yapıyorsan önce sistem tepsisinden **Bridge’den çık** seçeneğini kullan.
2. Telefonu ve PC’yi aynı güvenilir Wi-Fi ağına bağla. Telefonda **Ayarlar → Telefon hakkında** bölümünde **Yapım numarası** satırına yedi kez dokun. Bu satır **Yazılım bilgileri** altında olabilir.
3. Telefonda **Geliştirici seçenekleri → Kablosuz hata ayıklama** özelliğini aç. Yalnızca kendi bilgisayarını eşleştir. Bu işlem bilgisayara telefon üzerinde geniş yetki verir.
4. PC’de **QR koduyla eşleştir**’e tıkla. Telefonda **Kablosuz hata ayıklama → QR koduyla cihaz eşleştir** seçeneğinden iki dakika içinde kodu tara. Telefonun normal kamera uygulamasını kullanma.
5. Telefonda Bridge henüz kurulu değilse PC’de **Telefon paneli → APK yükle / güncelle** seçeneğini kullan. Ardından telefonda Bridge’i aç.

**Elle eşleştirme** için telefonda **Eşleştirme koduyla cihaz eşleştir** seçeneğini aç. PC’de **Bağlantı ayarları** bölümüne açılan penceredeki IP:port ve altı haneli kodu girip **Eşleştir**’e tıkla. Ardından telefonun bir önceki sayfasındaki IP:port değerini ikinci bölüme girip **Bağlan**’ı seç. İki port genellikle farklıdır.

Bridge sonraki açılışlarda telefonu otomatik arar. Bağlantı bekleniyorsa kablosuz hata ayıklamanın açık olduğunu kontrol et ve PC’de **Yeniden bağlan**’ı seç. Eşleştirme tamamlandıysa gerekirse yalnızca güncel bağlantı adresini gir.

## Özellikler

- **İkinci ekran** için kurulumda ekran sürücüsünü seçili bırak ve yönetici isteğini onayla. Telefonda **Bilgisayar ekranı** bölümünden konumu ve çözünürlüğü seç. Paylaşım sırasında sağ üstteki **Çözünürlük** düğmesinden oturumu kapatmadan yeni boyutu seçebilirsin. Bu özellik için PC ve Android sürümleri en az 1.8.3 olmalı. Yalnızca ekran yansıtacaksan sürücü gerekmez.
- **Telefon mikrofonu** için PC’de **Telefon paneli → VB-CABLE indir ve aç** seçeneğini kullan. **Install Driver** düğmesine tıkla ve PC’yi yeniden başlat. Bridge’de **CABLE Input**, görüşme uygulamasında **CABLE Output** seç.
- **Ses merkezi** bölümünde **Telefon** seçildiğinde Bridge varsayılan PC çıkışını sessize alır. Aktarım bittiğinde önceki sessiz ayarını geri yükler.
- **Web kamerası** için telefonda **Araçlar → Bridge Camera** altında ön veya arka kamerayı seç. Kamera iznini ver ve telefonu yatay tut. Kamerayı başlattıktan sonra 64 bit DirectShow destekleyen görüşme uygulamanda **Bridge Camera** seç. Kamera listesi yenilenmezse görüşme uygulamasını yeniden aç. Telefondan çıkınca yayın durur.
- **İkinci ekran açılmıyorsa** PC’de **Ekran paylaşımı → Ekranı onar** düğmesine bas ve yönetici onayı ver. Paylaşım kapalıyken sanal ekranın etkin olmaması normaldir. Gerekirse telefondan 1280 × 720 çözünürlüğünü seç.

Pencereyi kapatınca Bridge sistem tepsisinde çalışmaya devam eder. Tamamen kapatmak için tepsi simgesine sağ tıklayıp **Bridge’den çık**’ı seç.


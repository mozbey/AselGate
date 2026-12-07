# AselGate iGate (ESP32-C3)

ESP32-C3 tabanlı APRS iGate. Aselsan 4000 serisi telsizin veri çıkışını dinler, APRS paketlerini
APRS-IS'e iletir. Bu depoda cihazın derlenmiş yazılımı, devre şeması ve cihaz web arayüzü
görüntüleri bulunur.

Tablet ya da bilgisayarda çalışan ekran uygulaması ayrı bir depodadır:
[AselGate Ekran](https://github.com/mozbey/AselGateEkran).

> Bu proje amatör telsiz (APRS) kullanıcıları içindir. APRS-IS'e yayın yapmak için geçerli bir
> amatör telsiz lisansı ve çağrı işareti gerekir.

TA7W öncülüğünden Aselsan 4000 serisi telsizlere yapılan yeni yazılım güncellemesinin ardından
gelen APRS IGATE özelliğini kullanabilmek için hazırladığım devre şeması ve yazılımı sizlerle
paylaşıyorum.

Kaynak kodu bu depoda yer almaz. Derlenmiş firmware bu depodaki web yükleyici ile ve
[sürüm sayfasında](https://github.com/mozbey/AselGate/releases) verilir.

**Web yükleyici (tarayıcıdan, COM seçerek): https://mozbey.github.io/AselGate/**

## Donanım

- **Kart:** ESP32-C3 (ESP32-C3 Super Mini, 4 MB flash). Bu sürüm yalnızca ESP32-C3 için derlenmiştir.
- **Telsizden gelen veri (Rev D):** ASELSAN 4021 E telsizin DB15 Pin 7 (Tx veri) çıkışı, MAX3232 üzerinden
  ESP32 **GPIO5** (UART1 RX) girişine bağlanır.
- **Telsize giden veri (Rev D):** ESP32 **GPIO6** (UART1 TX) → MAX3232 → telsiz DB15 Pin 15. Bu hat GPS'ten
  gelen `$GPRMC` cümlelerini ve (destekleyen telsiz firmware'iyle) `TX:` komutlarını taşır.
- **GPS (Rev D):** NEO-6M TX çıkışı ESP32 **GPIO7**'ye bağlanır (eskiden doğrudan MAX3232'ye). Konum ESP32'de
  çözülür, yalnız `$GPRMC` telsize aktarılır.
- **Devre şemaları:** Rev D [`devre-semasi/AselGate-RevD.pdf`](devre-semasi/AselGate-RevD.pdf) (güncel),
  Rev C [`devre-semasi/AselGate-v4.pdf`](devre-semasi/AselGate-v4.pdf) (eski). Rev C kablolamasında GPIO6/GPIO7
  bağlı değildir; bu pinlere bağlı özellikler (GPS, telsize gönderme) çalışmaz, iGate'in alma/APRS-IS tarafı çalışır.

## Özellikler (v1.16.1)

- APRS iGate: telsizden gelen paketler APRS-IS'e iletilir; konum, durum, telemetri, mesaj ve bülten APRS-IS'e gönderilir.
- GPS (NEO-6M): konum kaynağı seçilebilir (elle girilen / GPS); uydu bilgisi tablete verilir.
- Telsizden yayın (`TX:`): elle gönderilen mesaj/bülten/ACİL DURUM/konum, APRS-IS→RF mesaj geçidi, periyodik
  RF konum işaretçisi, Bluetooth LE KISS ile gönderme (PIN'li eşleştirme, varsayılan kapalı).
  **Bu özellikler telsizde `TX:` komutlu firmware ister** ([ASELSAN_4000 PR #1](https://github.com/barisdinc/ASELSAN_4000/pull/1));
  yayımlanmış AT V0-36'da bu komut yoktur, orada yalnızca APRS-IS tarafı çalışır.
- ACİL DURUM (Mic-E Emergency). Telegram bildirimleri ve komutları, tablet (AselGate Ekran) API'si, Wi-Fi/kurulum ağı,
  ağdan güncelleme.

Yeni özellikler gerçek telsizde, MAX3232 ile ve telefon uygulamasıyla henüz denenmemiştir.

## Kurulum / güncelleme (web üzerinden)

1. **Chrome** veya **Edge** ile https://mozbey.github.io/AselGate/ adresini açın (Firefox/Safari ve telefon tarayıcıları
   Web Serial'i desteklemez).
2. Kartı USB ile bilgisayara bağlayın, sayfada **Bağlan (COM seç)** ile portu seçin. Sayfa çipin ESP32-C3 ve flash'ın
   en az 4 MB olduğunu denetler, başka karta yüklemeyi reddeder.
3. En son sürüm otomatik gelir (`firmware/manifest.json`). **Yüklemeyi başlat**'a basın. Dosyaların boyutu, SHA-256 ve
   MD5 değerleri yüklemeden önce, flash içeriği yüklemeden sonra doğrulanır.
4. Varsayılan olarak **kayıtlı ayarlar (Wi-Fi, çağrı işareti, passcode) korunur**. "Temiz kurulum" seçeneği tüm flash'ı siler.
5. Bağlanamazsa kartın **BOOT** düğmesini basılı tutarak USB'yi takın. Aynı portu kullanan başka programları kapatın.

Yükleme dosyaları `firmware/` klasöründeki dört `.bin` dosyasıdır: `bootloader.bin` (0x0), `bolum-tablosu.bin` (0x8000),
`boot_app0.bin` (0xE000) ve `AselGate-vX.Y.Z-uygulama.bin` (0x10000). Ayar bölgesi (NVS, 0x9000) hiçbirinde yoktur.
Sayfa her açıldığında en son sürümü yükler (toplam yaklaşık 1,6 MB).

### Komut satırıyla (alternatif)

Sürüm sayfasındaki `AselGate-vX.Y.Z-ESP32C3-tam.bin` dosyası ile:
`pip install esptool` ve
`esptool --chip esp32c3 --port COMx write-flash 0x0 AselGate-vX.Y.Z-ESP32C3-tam.bin`
(`COMx` yerine Aygıt Yöneticisi'ndeki port, örneğin `COM5`). Bu işlem kayıtlı ayarları siler.
`-uygulama.bin` yalnızca ağ üzerinden güncelleme içindir.

## Telsiz tarafı ayarı (ASELSAN 4000 Serisi)

Kurulum ve bağlantıların tamamı yapıldıktan sonra telsizde:

1. Telsiz menülerinden **APRS IG\*** seçeneğini açın (OKEY ile onaylayın).
2. Menülerden **APRS MENÜSÜ**'ne girin.
3. Cihazın **sağ üstten ikinci tuşuna** basın.
4. Ekranda **"APRS AKT"** yazısını görmeniz gerekir. Bu yazı görünmüyorsa telsiz APRS verisi
   göndermiyordur ve AselGate paket alamaz.

## İlk kullanım

1. Telefon ya da bilgisayarla **AselGate** adlı Wi-Fi ağına bağlanın. Şifre: `12345678`.
2. Tarayıcıdan http://192.168.50.1 adresini açın.
3. "Wi-Fi" bölümünden kendi ağınızı ekleyin.
4. "Ayarlar" bölümünden çağrı işaretinizi, passcode'unuzu ve konumunuzu girin, kaydedin.
5. Cihaz ağa bağlanınca http://AselGate.local adresinden de erişebilirsiniz.

## Web arayüzü

Cihazın web arayüzü (`http://AselGate.local` ya da cihazın IP adresi) durum, canlı paket akışı,
duyulan istasyonlar ve 24 saatlik istatistiği gösterir.

**Durum:** APRS-IS bağlantısı, sunucu, telsizden alınan ve APRS-IS'e iletilen paket sayıları.

![iGate durum](ekran-goruntuleri/web/durum.png)

**Canlı paket akışı:** Telsizden gelen paketler, iGate'in APRS-IS'e gönderdikleri ve atladıkları.

![Canlı paket akışı](ekran-goruntuleri/web/canli-paket.png)

**Duyulan istasyonlar:** Çağrı işareti, son duyulma, paket sayısı, mesafe ve yön.

![Duyulan istasyonlar](ekran-goruntuleri/web/duyulan-istasyonlar.png)

**Saatlik istatistik:** Son 24 saatte alınan, iletilen ve atlanan paketler.

![Saatlik istatistik](ekran-goruntuleri/web/saatlik-istatistik.png)

> Ayarlar ve Wi-Fi bölümleri, şifre ve konum bilgisi içerdiği için buraya eklenmemiştir. Durum
> ekranındaki Wi-Fi adı ve kayıtlı konum karartılmıştır.

## Dikkat edilecekler

- **Varsayılan Wi-Fi şifresi (12345678) herkeste aynıdır.** Bu şifre arayüzden değiştirilemez,
  değiştirmek için yazılımın yeniden derlenmesi gerekir. Cihazı yalnızca kendi ağınızda ya da
  güvenilir bir yerde çalıştırın.
- **Yazılım kendi durum metnini ve telemetri başlığını taşır** ("ASELSAN iGate - yAtolye /TA2BI").
  Kendi istasyonunuzu kullanacaksanız bunu kendi çağrı işaretinizle yeniden derlemeniz gerekir.
- Passcode yanlışsa cihaz yalnızca alır, APRS-IS'e yayın yapamaz.
- APRS-IS'e yayın için geçerli bir amatör telsiz lisansı ve çağrı işareti gerekir.

## Sürümler

- **v1.16.1** (ESP32-C3): web yükleyici ve [sürüm sayfası](https://github.com/mozbey/AselGate/releases/tag/firmware-v1.16.1).
  `-tam.bin` komut satırıyla ilk kurulum için, `-uygulama.bin` ağ üzerinden güncelleme için.
- **v1.11.2**: [sürüm sayfası](https://github.com/mozbey/AselGate/releases/tag/firmware-v1.11.2).

## Lisans

Lisans henüz belirlenmedi.

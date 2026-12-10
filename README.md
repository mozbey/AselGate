# AselGate iGate (ESP32-C3)

Aselsan 4000 serisi telsizler için APRS TX/RX iGATE ESP32 C3 programı, devre şeması vb.

ESP32-C3 tabanlı APRS iGate. Aselsan 4000 serisi telsizin veri çıkışını dinler, APRS paketlerini
APRS-IS'e iletir; APRS-IS'ten gelen mesajları ve konumları telsizden yayınlar. Bu depoda cihazın
derlenmiş yazılımı, devre şeması ve cihaz web arayüzü görüntüleri bulunur.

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
  çözülür, yalnız `$GPRMC` telsize aktarılır (saniyede en çok bir cümle).
- **Devre şemaları:** Rev D [`devre-semasi/AselGate-RevD.pdf`](devre-semasi/AselGate-RevD.pdf) (güncel),
  Rev C [`devre-semasi/AselGate-v4.pdf`](devre-semasi/AselGate-v4.pdf) (eski). Rev C kablolamasında GPIO6/GPIO7
  bağlı değildir; bu pinlere bağlı özellikler (GPS, telsize gönderme) çalışmaz, iGate'in alma/APRS-IS tarafı çalışır.

## Özellikler (v1.18.4)

**Telsizden APRS-IS'e (RX iGate)**
- Telsizden gelen paketler APRS-IS'e iletilir (tekrar, `TCPIP`/`NOGATE`/`RFONLY` ve q-yapısı süzgeçleri; bağlantı
  yokken duyulan paketler kısa süre saklanır ve bağlantı gelince gönderilir).
- Konum, durum, telemetri (5 kanal seçilebilir), mesaj ve bülten APRS-IS'e gönderilir. Durum metni:
  `Aselsan Tx/Rx iGate (AselGate) TA2BI / yAtolye`.
- Engellenen çağrı işaretleri listesi (Ayarlar): bu istasyonlar iki yönde de geçmez.
- GPS (NEO-6M): konum kaynağı seçilebilir (elle girilen / GPS); uydu bilgisi tablete verilir.

**APRS-IS'ten telsize (TX iGate)** — telsizde `TX:` komutlu firmware ister (aşağıya bakın)
- **Mesaj geçidi:** bölgedeki istasyonlara APRS-IS üzerinden gelen mesajlar telsizden yayınlanır; yayınlanan mesaja
  iGate'in çağrı işaretiyle `(via ÇAĞRI)` etiketi eklenir (Ayarlar'dan değiştirilebilir). Hız sınırı ve tekrar engeli vardır.
- **Sanal konum yayını:** APRSdroid, aprs.fi gibi internet istemcilerinin konumları iGate bölgesindeyse telsizden yayınlanır.
- **Periyodik konum + durum işaretçisi** telsizden yayınlanır (varsayılan 30 dk).
- Elle gönderim (web/tablet): mesaj (numaralı, `ack` takibiyle), bülten, konum, ACİL DURUM. Bluetooth LE KISS ile
  gönderme (PIN'li eşleştirme, varsayılan kapalı).
- **APRS-IS → Telsiz (RF) iletilen istasyonlar** listesi (web arayüzü ve `/api/isrf`).
- Telsiz kuyruğu öncelikli çalışır: elle gönderim > IS→RF mesaj > periyodik konum > sanal konum.

**İzleme ve arayüz**
- Web arayüzü: durum, canlı paket akışı, duyulan istasyonlar (hangi dijipiter üzerinden duyulduğu dahil),
  24 saatlik istatistik, ayarlar, Wi-Fi.
- Telegram bildirimleri ve komutları, tablet (AselGate Ekran) API'si, Bluetooth LE KISS dinleme, USB seri kopya,
  Wi-Fi/kurulum ağı, ağdan güncelleme (OTA).

**Telsiz önkoşulu:** `TX:` komutu yayımlanmış AT V0-36'da yoktur; yalnızca
[ASELSAN_4000 PR #1](https://github.com/barisdinc/ASELSAN_4000/pull/1) firmware'inde bulunur. `TX:` olmayan telsizde
yalnızca APRS-IS tarafı (RX iGate) çalışır, telsizden yayın özellikleri çalışmaz.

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

Telsizden yayın (TX) için telsiz **APRS ekranında** olmalı ve EEPROM'da kendi çağrı işaretiniz yazılı olmalıdır.

## İlk kullanım

1. Telefon ya da bilgisayarla **AselGate** adlı Wi-Fi ağına bağlanın. Şifre: `12345678`.
2. Tarayıcıdan http://192.168.50.1 adresini açın.
3. "Wi-Fi" bölümünden kendi ağınızı ekleyin.
4. "Ayarlar" bölümünden çağrı işaretinizi, passcode'unuzu ve konumunuzu girin, kaydedin.
5. Cihaz ağa bağlanınca http://AselGate.local adresinden de erişebilirsiniz.

## Web arayüzü

Cihazın web arayüzü (`http://AselGate.local` ya da cihazın IP adresi) durum, canlı paket akışı,
duyulan istasyonlar, APRS-IS'ten telsize iletilen istasyonlar ve 24 saatlik istatistiği gösterir.

**Durum:** APRS-IS bağlantısı, sunucu, telsizden alınan ve APRS-IS'e iletilen paket sayıları.

![iGate durum](ekran-goruntuleri/web/durum.png)

**Canlı paket akışı:** Telsizden gelen paketler, iGate'in APRS-IS'e gönderdikleri ve atladıkları.

![Canlı paket akışı](ekran-goruntuleri/web/canli-paket.png)

**Duyulan istasyonlar:** Çağrı işareti, son duyulma, hangi dijipiter üzerinden duyulduğu ("Üzerinden"; dijipitersiz ise
"doğrudan"), paket sayısı, mesafe ve yön.

![Duyulan istasyonlar](ekran-goruntuleri/web/duyulan-istasyonlar.png)

**APRS-IS → Telsiz (RF) iletilen istasyonlar:** APRS-IS'ten alınıp telsizden yayınlanmak üzere kuyruğa alınan
mesajların ve sanal konumların kaynak çağrı işaretleri, son alıcı ve sayılar.

![APRS-IS'ten telsize iletilen istasyonlar](ekran-goruntuleri/web/iletilen-istasyonlar.png)

**Saatlik istatistik:** Son 24 saatte alınan, iletilen ve atlanan paketler.

![Saatlik istatistik](ekran-goruntuleri/web/saatlik-istatistik.png)

> Ayarlar ve Wi-Fi bölümleri, şifre ve konum bilgisi içerdiği için buraya eklenmemiştir. Durum
> ekranındaki Wi-Fi adı ve kayıtlı konum karartılmıştır.

## Dikkat edilecekler

- **Varsayılan Wi-Fi şifresi (12345678) herkeste aynıdır.** Bu şifre arayüzden değiştirilemez,
  değiştirmek için yazılımın yeniden derlenmesi gerekir. Cihazı yalnızca kendi ağınızda ya da
  güvenilir bir yerde çalıştırın. Web arayüzü için ayrıca bir şifre tanımlayabilirsiniz (Ayarlar → Güvenlik).
- **Yazılım kendi durum metnini ve telemetri başlığını taşır** ("Aselsan Tx/Rx iGate (AselGate) TA2BI / yAtolye").
  Kendi istasyonunuzu kullanacaksanız bunu kendi çağrı işaretinizle yeniden derlemeniz gerekir.
- Passcode yanlışsa cihaz yalnızca alır, APRS-IS'e yayın yapamaz.
- APRS-IS'e yayın için geçerli bir amatör telsiz lisansı ve çağrı işareti gerekir.

## Sürümler

- **v1.18.4** (ESP32-C3): web yükleyici ve [sürüm sayfası](https://github.com/mozbey/AselGate/releases/tag/firmware-v1.18.4). BLE KISS cihaz adı (`AselGate-KISS`) artık telefonlarda ve APRS uygulamalarında görünür (ad tarama yanıtına eklendi). BLE açıkken ESP32-C3'te Telegram için bellek kalmaz (BLE ~63 KB, Telegram TLS ~47 KB); ikisinden biri seçilir.
  `-tam.bin` komut satırıyla ilk kurulum için, `-uygulama.bin` ağ üzerinden güncelleme için.
- **v1.18.2** (ESP32-C3): web yükleyici ve [sürüm sayfası](https://github.com/mozbey/AselGate/releases/tag/firmware-v1.18.2). Web panosunda "Telsizden yayın (TX:)" hücresi yatay tablo.
  `-tam.bin` komut satırıyla ilk kurulum için, `-uygulama.bin` ağ üzerinden güncelleme için.
- **v1.18.1** (ESP32-C3): web yükleyici ve [sürüm sayfası](https://github.com/mozbey/AselGate/releases/tag/firmware-v1.18.1).
- **v1.11.2**: [sürüm sayfası](https://github.com/mozbey/AselGate/releases/tag/firmware-v1.11.2).

## Lisans (açık kaynak değildir)

AselGate'in kaynak kodu yayımlanmamıştır. Derlenmiş firmware, web yükleyici, devre şemaları ve belgeler
[Kullanım Lisansı](LICENSE) ile sunulur:

- **Serbest:** İndirip kendi cihazınıza yükleyebilir, istediğiniz amaçla (kişisel, amatör telsiz, dernek, iş yeri)
  kurup kullanabilirsiniz; cihaz sayısı sınırsızdır. Devre şemasına göre kendi cihazınızı yapabilirsiniz.
- **Paylaşım:** Dosyaları değiştirmeden, `LICENSE` dosyası ve "AselGate - Murat ÖZ (TA2BI)" atfıyla ücretsiz paylaşabilirsiniz.
- **Yasak (yazılı izin olmadan):** Satmak, değiştirmek, türev üretmek, tersine mühendislik yapmak, kaynak kodu yayımlamak,
  yazar bilgisini kaldırmak.

`vendor/esptool-js` kendi lisansıyla (Apache-2.0) gelir.

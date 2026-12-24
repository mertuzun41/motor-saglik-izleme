**Türkçe** | [English](README.en.md)

# Kestirimci Motor Sağlık İzleme Sistemi

ESP32-S3 tabanlı kartla motor hızı, akım, açısal hareket ve sıcaklık verilerini izleyen; motoru PWM ile kontrol eden ve ölçümleri yerel web arayüzüne aktaran prototip.

**Durum:** Özgün PCB üretildi; donanım-yazılım entegrasyonu, sensör, motor kontrolü ve koruma testleri gerçekleştirildi.

## Amaç ve Kapsam

Motorun çalışma durumunu eşik tabanlı olarak izleyerek anormal akım, yalpalama ve sıcaklık koşullarını belirlemek amaçlanmıştır. Yayımlanan yazılım dinamik eşikler ve ardışık hata sayımı kullanmaktadır; arızaya kalan süreyi hesaplayan bir tahmin modeli içermez.

INA219 donanımda akım/gerilim ölçümü için yer almaktadır. Mevcut yazılımın web veri paketinde RPM, PWM, akım, yalpalama, sıcaklık, eşikler ve durum bilgisi bulunur; gerilim verisi yayımlanmamaktadır.

## Sistem Akışı

Sensörler ve enkoder → ESP32-S3 → eşik değerlendirmesi / PWM kontrolü → WebSocket → web arayüzü.

| Bileşen | Görev |
|---|---|
| ESP32-S3 | Sensör okuma, motor kontrolü ve web sunucusu |
| MPU6050 | X/Y açısal hız verilerinden yalpalama göstergesi |
| INA219 | Akım ölçümü |
| DS18B20 | Sıcaklık ölçümü |
| TB6612FNG | Motor sürme |
| Enkoder | RPM hesabı; yazılımdaki ölçek 360 sayım/devir |

## Yayımlanan Yazılımdaki Pinler

| Bağlantı | ESP32-S3 GPIO |
|---|---|
| I²C SDA / SCL | 8 / 9 |
| DS18B20 | 1 |
| TB6612 STBY / PWM / IN1 / IN2 | 4 / 5 / 6 / 7 |
| Enkoder A / B | 10 / 11 |
| Yeşil / sarı / kırmızı LED | 12 / 13 / 14 |

Bu tablo yazılımdaki pin atamalarını gösterir. Farklı bir kart revizyonunda bağlantılar şematik ile karşılaştırılmalıdır.

## Veri Toplama ve Koruma

- 20 kHz, 8 bit motor PWM kontrolü
- 1 saniyelik güncelleme aralığı
- 10 akım örneğinin ortalaması
- MPU6050 X/Y açısal hızlarından alınan 30 örnekte en büyük bileşke değer
- PWM'e bağlı akım ve yalpalama eşikleri
- Sınır aşımının beş ardışık ölçüm sürmesi durumunda PWM'in sıfırlanması
- Normal, uyarı ve koruma durumları için LED ve web göstergeleri

Prototipte sıcaklık eşiği 30 °C olarak tanımlanmıştır. Bu eşik laboratuvar koruma denemelerine aittir; farklı motorlar için çalışma sınırı olarak genellenmemelidir.

## Kurulum

1. [Yazılımı](motor_saglik_kod.ino) Arduino IDE'de açın. Sketch klasörü ve dosya adı `motor_saglik_kod` olmalıdır.
2. ESP32-S3 kartını seçin. Kod `ledcSetup` ve `ledcAttachPin` kullandığından Arduino-ESP32 2.x API'sine göre yazılmıştır; 3.x için LEDC uyarlaması gerekir.
3. Kodun kullandığı bağımlılıkları kurun: Adafruit INA219, OneWire, DallasTemperature, AsyncTCP ve ESPAsyncWebServer. Wire, WiFi ve LittleFS ESP32 çekirdeğiyle gelir. Kullanılan harici kütüphanelerin test edilmiş sürümleri mevcut depoda kayıtlı değildir.
4. Grafik için Chart.js dosyasını LittleFS kökünde `/chart.min.js` adıyla bulundurun ve dosya sistemini karta yükleyin.
5. Yazılımı yükledikten sonra bilgisayar veya telefonu ESP32'nin oluşturduğu `Muh_Tas1` ağına bağlayın. Örnek ağ parolası kodun Wi-Fi bölümünde tanımlıdır.
6. Tarayıcıda `http://192.168.4.1` adresini açın. Seri monitör 115200 baud ile ağ ve IP bilgilerini gösterir.

**Depodaki kurulum eksiği:** Yazılım `/chart.min.js` dosyasını çağırmaktadır; bu dosya mevcut GitHub içeriğinde bulunmamaktadır. Yeni bir kurulumda grafik bağımlılığı ayrıca tamamlanmalıdır. Kart üzerindeki mevcut LittleFS içeriği bu depodan doğrulanamaz.

[Arduino-ESP32 2.x → 3.x geçiş bilgisi](https://docs.espressif.com/projects/arduino-esp32/en/latest/migration_guides/2.x_to_3.0.html) | [Chart.js entegrasyonu](https://www.chartjs.org/docs/latest/getting-started/integration.html)

## Prototip Ölçümü

Portfolyoda yer alan örnek çalışma noktası:

| Parametre | Değer |
|---|---:|
| PWM | 255 / 255 (tam güç) |
| Hız | Yaklaşık 625 RPM |
| Akım | Yaklaşık 165 mA |
| Yalpalama göstergesi | Yaklaşık 1,4 °/s |
| Sıcaklık | Yaklaşık 22 °C |
| Sistem durumu | Normal |

Bu tablo tek bir prototip çalışma noktasını gösterir. Farklı motorların arıza tespit doğruluğu veya uzun süreli güvenilirliği hakkında bir başarı oranı sunmaz.

## Kişisel Katkım

Sistem mimarisini, bileşen seçimini, şematik ve PCB tasarımını gerçekleştirdim. ESP32-S3 yazılımını; sensör okuma, enkoderle hız hesabı, motor kontrolü, eşik değerlendirmesi ve koruma işlevleriyle geliştirdim. WebSocket haberleşmesini ve canlı grafikler içeren arayüzü hazırladım; üretilen kartın entegrasyon ve prototip testlerini gerçekleştirdim.

## Depo İçeriği

| Dosya | İçerik |
|---|---|
| [motor_saglik_kod.ino](motor_saglik_kod.ino) | Gömülü yazılım ve web arayüzü |
| [Muhtas_1.PrjPcb](Muhtas_1.PrjPcb) | Altium proje dosyası |
| [Sheet2.SchDoc](Sheet2.SchDoc) | Şematik kaynak |
| [PCB1.PcbDoc](PCB1.PcbDoc) | PCB kaynak |
| CAMtastic dosyaları | Mevcut CAM çıktıları |

## Görseller

### Şematik
![Şematik](sematik.png)

### PCB Tasarımı
<table>
<tr><td><img src="pcb_2d.png" width="400" alt="PCB 2D görünümü"></td><td><img src="pcb_3d.png" width="400" alt="PCB 3D görünümü"></td></tr>
</table>

### Üretilen Kart
<table>
<tr><td><img src="motorsaglik_kart1.jpeg" width="400" alt="Üretilen kart"></td><td><img src="motorsaglik_kart2.jpeg" width="400" alt="Kartın diğer görünümü"></td></tr>
</table>

### Web Arayüzü
![Web arayüzü](motor_web.png)

[Mert Uzun - Proje Portfolyosu](https://github.com/mertuzun41/Projeler) | [LinkedIn](https://www.linkedin.com/in/mertuzun41/)


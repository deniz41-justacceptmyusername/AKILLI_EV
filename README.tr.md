# ESP32 Tabanlı Akıllı Ev Kontrol Kartı

[English](README.md) · [Proteus projesi](akilli_ev.pdsprj) · [Orijinal PCB görüntüsü](docs/pcb.png) · [Donanım notları](docs/hardware.md)

![Elle çizilen ESP32 kontrol kartı: tek bakır katman, tel köprü ve 0 Ω direnç yok](docs/cover.png)

Proje yönergesinde tel köprüye izin veriliyordu. Ben kartın tamamını **tek bakır katmanda, jumper ve 0 Ω direnç kullanmadan** çözmek istedim. Elemanları Proteus’ta elle yerleştirdim ve tüm yolları otomatik yönlendirici kullanmadan çizdim.

## Yollara nasıl yer açtım?

Kartın karşılıklı iki kenarında 12’şer pinli klemensler var. Dört röleyi soldaki klemensin yanına dizerek kontak hatlarını o bölgede tuttum. Böylece kartın ortasında ESP32 ile ULN2003A arasındaki kontrol hatlarına yer kaldı.

En sıkışık bölge sürücü entegresinin hemen altı. Burada bazı yolları delikli montajlı elemanların bacakları arasından geçirdim. İkinci bir katmana çıkmadan, eleman gövdelerinin altındaki boşluğu kullandım. [Orijinal çizimi yakından incele →](docs/pcb.png)

| Bölüm | Donanım |
| --- | --- |
| Kontrol ve ekran | 30 pinli ESP32 DevKit, 0,96 inç I²C OLED, üç buton |
| Sensör bağlantıları | LDR, MQ-2, PIR ve DS18B20 |
| Çıkışlar | Dört adet 12 V röle, üç MOSFET kanalı, fan ve buzzer bağlantıları |
| AC dimmer | Sıfır geçiş algılama ve optotriyak sürücü |

## Projeyi açmak için

Depoyu indirip [`akilli_ev.pdsprj`](akilli_ev.pdsprj) dosyasını Proteus’ta aç. Yolları takip etmek için **PCB Layout → Bottom Copper** görünümüne geç. Kapakta aynı çizimin renkleri değiştirilmiş bir görünümü var.

Devre, verilen referans şemaya dayanıyor. Bu çalışmadaki katkım eleman yerleşimi ve PCB yollarının çizimi. [Donanım notlarında](docs/hardware.md) tasarım kısıtları ve referanstan farklı elemanlar yer alıyor.

**Durum:** Bu depo PCB tasarımını içeriyor. Yazılım veya fiziksel test sonucu yok. AC bölümünün şebeke geriliminde güvenli çalıştığı doğrulanmadı.

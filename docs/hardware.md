# Hardware notes · Donanım notları

[English](../README.md) · [Türkçe](../README.tr.md) · [Proteus layout screenshot](pcb.png)

## Reading the layout / Yerleşimi okuma

| Area / Bölge | In the Proteus project / Projedeki elemanlar |
| --- | --- |
| Left edge / Sol kenar | 12-pin terminal, RL1–RL4 · G5CLE-1-DC12 |
| Top / Üst | ULN2003A · relay and auxiliary drivers / röle ve yardımcı çıkış sürücüleri |
| Upper right / Sağ üst | Q1–Q3 · three MOSFETs / üç MOSFET |
| Lower right / Sağ alt | 30-pin ESP32 DevKit · 128 × 64 I²C OLED header / ekran bağlantısı |
| Supply / Besleme | 12 V input / giriş · 7805 regulator / regülatör |
| Dimmer | PC814 · MOC3023 · BTA06-600C |

## Reference vs. implementation / Referans ve uygulama

The design brief specifies a 3,750 × 3,750 mil outline (95.25 × 95.25 mm) and allows wire jumpers. The outline is a **design target**, not a measurement of a fabricated board.

Yönergede kart ölçüsü 3.750 × 3.750 mil (95,25 × 95,25 mm) olarak belirlenmiş ve tel köprüye izin verilmiş. Bu ölçü, üretilmiş bir kartın ölçümü değil, **tasarım hedefi**.

The [reference schematic](https://drive.google.com/file/d/1XmRVavY28a0B_R2bH3lq1sC_FiJcRtgF/view) defines the circuit. Component references and models are not identical in the layout project. For example, Q1–Q3 use the `2N6782` model in the project, while the reference lists `RFD14N05LSM9A`. Check the actual part’s pinout and on-resistance at the available gate voltage before selecting hardware.

Devrenin temeli verilen [referans şeması](https://drive.google.com/file/d/1XmRVavY28a0B_R2bH3lq1sC_FiJcRtgF/view). Eleman numaraları ve modelleri birebir aynı değil. Örneğin Q1–Q3 için projede `2N6782`, referansta `RFD14N05LSM9A` geçiyor. Parça seçiminde bacak dizilimi ve mevcut kapı gerilimindeki iletim direnci ayrıca kontrol edilmeli.

## Before fabrication / Üretim öncesi

- Check connectivity and design rules in Proteus, including terminal orientation, clearances and track widths. / Proteus’ta bağlantıları, klemens yönlerini, açıklıkları ve yol genişliklerini kontrol edin.
- Verify the OLED header order against the actual module. The [display drawing](https://drive.google.com/file/d/1PkNWfsug_qTMHWgF2ZxD0Nc2CKluATnO/view) includes a bottom view. / OLED pin sırasını gerçek modülle karşılaştırın. [Ekran çiziminde](https://drive.google.com/file/d/1PkNWfsug_qTMHWgF2ZxD0Nc2CKluATnO/view) alttan görünüş bulunuyor.
- No mains safety validation is provided. Do not energize the AC section without a qualified isolation and protection review. / Şebeke güvenliği doğrulanmadı. Yetkin bir kişi yalıtımı ve korumaları incelemeden AC bölümüne enerji vermeyin.

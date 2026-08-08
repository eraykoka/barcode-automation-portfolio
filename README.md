# Automated Barcode & Operations Tool

<p align="center">
  <strong>Depo stok eşleştirme ve barkod operasyon otomasyonu</strong><br/>
  Stok takibi · barkod işleme · eşleştirme asistanı · hata azaltma
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Warehouse%20Ops-0d1117?style=for-the-badge" alt="Warehouse" />
  <img src="https://img.shields.io/badge/Type-Internal%20Automation-2ea44f?style=for-the-badge" alt="Automation" />
  <img src="https://img.shields.io/badge/Source-Proprietary-c81e28?style=for-the-badge" alt="Proprietary" />
</p>

> **Portfolio showcase.** Bu repo ürünün çözdüğü operasyonel problemi, akışı ve mühendislik sonucunu anlatır.  
> Proprietary iş kuralları, müşteri verisi ve production script’ler **yayınlanmaz**.

---

## Problem

Depo ve saha operasyonlarında stok hareketleri, barkod okutma ve eşleştirme çoğu zaman Excel + manuel kontrole dayanır:

- Satır kayması / yanlış SKU eşleşmesi
- Tekrarlayan kopyala-yapıştır
- Kontrol süresi uzadıkça hata maliyeti artması
- Farklı ekiplerde tutarsız süreç

## Solution

Operatörün günlük işini bozmadan:

1. Kaynak veriyi (hareket / stok listesi) alır  
2. Barkod ve ürün kimliklerini normalize eder  
3. Eşleştirme kurallarını uygular  
4. Sonuç + istisna listesini üretir  

Manuel kontrol sadece **istisnalara** kalır.

---

## Recruiter 2-minute scan

| Signal | Evidence |
|--------|----------|
| Domain empathy | Gerçek depo/operasyon dilinde problem framing |
| Automation judgment | İnsanı çıkarmak değil; hata yüzeyini küçültmek |
| Integration mindset | Spreadsheet / Apps Script / Node köprüleri |
| Delivery | İç kullanım için çalışan özel araç |
| IP discipline | Bu repoda kaynak yok — yalnızca vitrin |

---

## Capabilities (user voice)

- Barkod / SKU normalize ve doğrulama
- Stok hareketi ↔ ürün eşleştirme
- İstisna (exception) raporu
- Tekrarlanabilir batch / asistan akışı
- Operatör dostu çıktı (kontrol edilebilir tablo)

---

## Technology overview (high-level)

| Katman | Açıklama |
|--------|----------|
| Automation | Google Apps Script + Node.js köprüleri |
| Data | Tablo / spreadsheet tabanlı operasyon verisi |
| UX | Operatörün bildiği yüzeyde minimum sürtünme |
| Quality | İstisna odaklı doğrulama |

Algoritma detayları, müşteri şemaları ve production secret’lar açıklanmaz.

---

## Architecture (public)

```text
┌──────────────────┐     ┌────────────────────┐
│  Ops data input  │────▶│  Normalize / match │
│  (sheets / files)│     │  + barcode rules   │
└──────────────────┘     └─────────┬──────────┘
                                   │
                     ┌─────────────┴─────────────┐
                     ▼                           ▼
              ┌────────────┐              ┌────────────┐
              │ Matched OK │              │ Exceptions │
              └────────────┘              └────────────┘
```

---

## Outcome

- Operasyonel hata yüzeyinde azalma
- Kontrol süresinin kısalması
- Tekrarlanabilir, dokümante edilebilir süreç

---

## License

All rights reserved. Portfolio text only.

## Contact

GitHub: [@erayakbayy](https://github.com/erayakbayy)

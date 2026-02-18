# 📊 Veri Ambarı & İş Zekası Danışmanlık Metodolojisi

> **DWH Methodology** — Kurumsal Veri Ambarı ve İş Zekası projelerinde uçtan uca teslimat çerçevesi, şablonlar ve kalite standartları.

---

## 📋 İçindekiler

- [Genel Bakış](#genel-bakış)
- [Metodoloji Fazları](#metodoloji-fazları)
- [Doküman ve Şablonlar](#doküman-ve-şablonlar)
- [Standartlar ve Referans Çerçeveler](#standartlar-ve-referans-çerçeveler)
- [Kalite Güvence](#kalite-güvence)
- [Kullanım Kılavuzu](#kullanım-kılavuzu)

---

## Genel Bakış

Bu metodoloji çerçevesi, veri ambarı (DW) ve iş zekası (BI) danışmanlık projelerinde **öngörülebilir teslimat**, **ölçülebilir kalite** ve **müşteri memnuniyeti** odaklı bir çalışma biçimini tanımlamaktadır.

Metodoloji; **DAMA-DMBOK**, **Agile/Scrum** prensipleri ve sektör standartları (**TOGAF**, **BABOK**) temel alınarak özgün proje deneyimleriyle şekillendirilmiştir.

### Temel Prensipler

| # | Prensip | Açıklama |
|---|---------|----------|
| 1 | **İş Değeri Odaklılık** | Her teknik karar, ölçülebilir iş değeri yaratma kriterine göre değerlendirilir |
| 2 | **Veriye Dayalı Karar** | Veri kalitesi ve güvenilirliği her şeyin önünde gelir |
| 3 | **Şeffaf İletişim** | Paydaşlar her hafta ilerleme, risk ve engeller hakkında bilgilendirilir |
| 4 | **Yeniden Kullanılabilirlik** | Bileşenler, dönüşümler ve raporlar yeniden kullanım gözetilerek tasarlanır |
| 5 | **Dokümantasyon Zorunluluğu** | Belgesi olmayan hiçbir geliştirme tamamlanmış sayılmaz |

---

## Metodoloji Fazları

```
F-1 → F-2 → F-3 → F-4 → F-5
Keşif  Kaynak  Mimari  Geliştirme  Canlıya
& İş   & Veri  & Tasarım & Test      Alma
Analizi Analizi
```

### F-1 · Keşif & İş Analizi `(2–4 Hafta)`

Müşteri kurumun stratejik hedeflerini, mevcut durumunu ve DW/BI projesinden beklentilerini anlamayı amaçlar.

**Faaliyetler:**
- Paydaş analizi ve RACI matrisi oluşturma
- AS-IS süreç haritalama (BPMN 2.0)
- Gereksinim elicitasyonu (BRQ-XXX formatı)

**Çıktılar:**
- İş Gereksinimleri Dokümanı (BRD)
- Paydaş Analiz Raporu & RACI Matrisi
- AS-IS Süreç Haritaları
- Gereksinim İzlenebilirlik Matrisi (RTM)

---

### F-2 · Kaynak & Veri Analizi `(3–5 Hafta)`

Kaynak sistemlerin teknik incelemesi, veri kalitesi değerlendirmesi ve DW hedef modeline uygunluk analizi.

**Kalite Boyutları:**

| Boyut | Kabul Kriteri |
|-------|---------------|
| Tamlık (Completeness) | Kritik alanlarda `< %2 NULL` |
| Doğruluk (Accuracy) | Sapma oranı `< %1` |
| Tutarlılık (Consistency) | İçsel çelişki yok |
| Güncellik (Timeliness) | SLA'ya uygun gecikme |
| Teklik (Uniqueness) | Doğal anahtarda duplicate yok |
| Geçerlilik (Validity) | Format uyumsuzluğu `< %0.5` |

**Çıktılar:**
- Kaynak Sistem Analiz Raporu
- Kaynak Sistem Envanteri
- Veri Kalitesi Değerlendirme Raporu
- Veri Haritalama (Mapping) Tablosu

---

### F-3 · Mimari & Tasarım `(2–4 Hafta)`

Proje gereksinimlerine göre en uygun DW mimarisinin seçimi ve tasarımı.

**Mimari Katmanlar:**

```
┌─────────────────────────────────────┐
│          Sunum Katmanı              │  Power BI, Tableau, Metabase
│     (BI Araçları, Dashboardlar)     │
├─────────────────────────────────────┤
│           Mart Katmanı              │  Konu Bazlı Veri Piyasaları
├─────────────────────────────────────┤
│          DW Çekirdeği               │  Star / Snowflake Schema
├─────────────────────────────────────┤
│          Staging Area               │  Ham Veri Deposu
├─────────────────────────────────────┤
│       Entegrasyon Katmanı           │  ETL/ELT, CDC, API Gateway
├─────────────────────────────────────┤
│          Kaynak Katman              │  ERP, CRM, Dosya, API
└─────────────────────────────────────┘
```

---

### F-4 · Geliştirme & Test `(8–16 Hafta)`

2 haftalık sprint döngüleriyle agile geliştirme ve kapsamlı test stratejisi.

**Kodlama Standartları:** `fct_` `dim_` `stg_` `sp_` `vw_` prefix isimlendirmesi, Git versiyon kontrolü, kod inceleme süreci.

**Test Tipleri:** Birim Test → Entegrasyon Testi → Veri Kalite Testi → Performans Testi → UAT

---

### F-5 · Canlıya Alma & Transfer `(2–3 Hafta)`

Go-Live hazırlık, bilgi transferi ve standart **3 aylık hypercare** dönemi.

---

## Doküman ve Şablonlar

Bu repoda yer alan tüm proje şablonları:

### 📄 Word Dokümanları

| Doküman | Açıklama |
|---------|----------|
| [`DW_BI_Metodoloji_Kilavuzu_v1.0.docx`](DW_BI_Metodoloji_Kilavuzu_v1.0.docx) | Ana metodoloji kılavuzu — tüm fazlar, standartlar ve kalite kriterleri |
| [`Is_Gereksinimleri_Dokumani_Sablon.docx`](Is_Gereksinimleri_Dokumani_Sablon.docx) | BRD şablonu — fonksiyonel & fonksiyonel olmayan gereksinimler, KPI tanımları |
| [`Kaynak_Analiz_Raporu_Sablon.docx`](Kaynak_Analiz_Raporu_Sablon.docx) | Kaynak sistem analiz raporu — profil kartı, kalite sonuçları, ETL stratejisi |

### 📊 Excel Şablonları

| Şablon | Faz | Açıklama |
|--------|-----|----------|
| [`Gereksinim_Izlenebilirlik_RTM.xlsx`](Gereksinim_Izlenebilirlik_RTM.xlsx) | F-1, F-4 | Requirement Traceability Matrix — BRQ kodlarından test sonuçlarına izleme |
| [`Paydas_Analizi_RACI_Matrisi.xlsx`](Paydas_Analizi_RACI_Matrisi.xlsx) | F-1 | Paydaş rolleri ve sorumluluk matrisi |
| [`Kaynak_Sistem_Envanter.xlsx`](Kaynak_Sistem_Envanter.xlsx) | F-2 | Tüm kaynak sistemlerin teknik profil kataloğu |
| [`Veri_Kalitesi_Degerlendirme.xlsx`](Veri_Kalitesi_Degerlendirme.xlsx) | F-2 | 6 kalite boyutunda detaylı ölçüm ve değerlendirme |
| [`Veri_Haritalama_Mapping.xlsx`](Veri_Haritalama_Mapping.xlsx) | F-2, F-3 | Kaynak → Hedef alan haritalaması ve dönüşüm kuralları |
| [`Risk_Kayit_Defteri.xlsx`](Risk_Kayit_Defteri.xlsx) | Tüm Fazlar | Risk envanteri, olasılık/etki matrisi, azaltma stratejileri |
| [`Test_Senaryolari.xlsx`](Test_Senaryolari.xlsx) | F-4 | Test senaryoları, test adımları ve kabul kriterleri |
| [`Proje_Takvimi_Plani.xlsx`](Proje_Takvimi_Plani.xlsx) | F-4, F-5 | Sprint planı ve proje takvimi |

---

## Standartlar ve Referans Çerçeveler

| Standart / Çerçeve | Kullanım Alanı | İlgili Faz |
|-------------------|---------------|-----------|
| **BABOK v3** | İş analizi teknikleri ve çıktı standartları | F-1, F-2 |
| **DAMA-DMBOK** | Veri yönetimi, veri kalitesi ve metadata | F-2, F-3, F-4 |
| **TOGAF ADM** | Kurumsal mimari ve geçiş planlaması | F-3 |
| **Kimball DW Metodolojisi** | Boyutsal modelleme ve ETL tasarımı | F-3, F-4 |
| **Scrum / Agile** | Sprint planlama, teslimat ritmi | F-4 |
| **ITIL** | Servis geçişi ve operasyon desteği | F-5 |

---

## Kalite Güvence

### Faz Kapısı (Gate Review) Süreci

Her faz geçişinde çıktı kalite kriterleri karşılanmadan sonraki faza geçilemez. Kapı toplantıları müşteri onayıyla kapatılır.

```
[Faz Tamamlandı] → [Kapı Toplantısı] → [Kalite Kriterleri Karşılandı?]
                                              ↓ Evet          ↓ Hayır
                                       [Sonraki Faz]    [Revizyon + Tekrar]
```

### İletişim Ritmi

| Toplantı | Sıklık | Çıktı |
|----------|--------|-------|
| Haftalık Durum | Haftalık | Durum Raporu + Aksiyon Listesi |
| Sprint Demo | 2 Haftada bir | Demo Notları + Sprint Onayı |
| Yönetici Brifingi | Aylık | Executive Dashboard |
| Risk Gözden Geçirme | Aylık | Güncellenmiş Risk Kaydı |

---

## Kullanım Kılavuzu

### Yeni Proje Başlatırken

1. **F-1 başlangıcında** → `Is_Gereksinimleri_Dokumani_Sablon.docx` ve `Paydas_Analizi_RACI_Matrisi.xlsx` dosyalarını proje klasörüne kopyalayın
2. **F-2 başlangıcında** → `Kaynak_Analiz_Raporu_Sablon.docx`, `Kaynak_Sistem_Envanter.xlsx`, `Veri_Kalitesi_Degerlendirme.xlsx` ve `Veri_Haritalama_Mapping.xlsx` dosyalarını hazırlayın
3. **Proje başından itibaren** → `Risk_Kayit_Defteri.xlsx` ve `Gereksinim_Izlenebilirlik_RTM.xlsx` aktif tutun
4. **F-4 başlangıcında** → `Test_Senaryolari.xlsx` ve `Proje_Takvimi_Plani.xlsx` dosyalarını doldurun

### Doküman İsimlendirme Kuralı

```
[PROJE_KODU]_[DOKÜMAN_TÜRÜ]_[VERSİYON]_[TARİH]

Örnek: TCDD_BRD_v1.2_20250215
```

### Versiyon Numaralandırma

- **X.Y** formatı kullanılır
- **X** → Ana versiyon (büyük değişiklikler)
- **Y** → Minor güncelleme (küçük düzeltmeler)

---

## Lisans

Bu metodoloji çerçevesi ve şablonlar iç kullanım amaçlı hazırlanmıştır.

---

*Versiyon 1.0 · Şubat 2025*

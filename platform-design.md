# Günlük İş Arayanlar ve İşverenleri Buluşturan Platform Tasarımı

## 1. Amaç ve Kapsam
Bu platform, **günlük iş arayanlar** ile **günlük/ kısa süreli işverenleri** hızlı, güvenli ve şeffaf biçimde bir araya getirmeyi hedefler. Temel odak, hızlı eşleşme, işin net tanımı ve güvenli ödeme akışıyla güven inşa etmektir.

## 2. Hedef Kitle ve Kullanıcı Profilleri
### İş Arayanlar
- Günlük/haftalık iş arayanlar (ör. garsonluk, taşıma, temizlik, depo, etkinlik işleri).
- Kısa vadeli gelir ihtiyacı olanlar.
- Farklı lokasyonlarda esnek çalışmak isteyenler.

### İşverenler
- Restoran, kafe, mağaza, depo, etkinlik ajansı, ofis ve bireysel işverenler.
- Kısa sürede personel ihtiyacı olanlar.
- Yoğun dönemlerde ek iş gücü arayanlar.

## 3. Değer Önerisi
### İş Arayanlar İçin
- Yakındaki işleri hızlı keşfetme.
- Net ücret, süre ve iş tanımı.
- Güvenli ödeme ve puanlama sistemi.

### İşverenler İçin
- Hızlı ve doğrulanmış iş gücü.
- Aranabilir profil, referans ve puanlama.
- İş ilanı yayınlama, aday yönetimi ve çalışma takibi.

## 4. Temel Özellikler (MVP)
### 4.1 İş Arayan Uygulaması
- **Kayıt & Profil**: Kimlik doğrulama, temel bilgiler, beceriler, konum, uygunluk saatleri.
- **İş Bul**: Konuma göre filtreleme (mesafe, ücret, saat, tür).
- **Hızlı Başvuru**: Tek tıkla başvuru + kısa mesaj.
- **Takvim & Uygunluk**: Çakışma önleme.
- **Ödeme Takibi**: Günlük kazanç, bekleyen/ödeme durumu.
- **Puanlama & Yorum**: İşverenleri değerlendir.

### 4.2 İşveren Paneli
- **İlan Oluştur**: İş tanımı, ücret, süre, konum, gerekli beceriler.
- **Aday Yönetimi**: Başvuranları listeleme, kabul/ret.
- **Hızlı Teklif**: Uygun profillere doğrudan teklif.
- **Çalışma Takibi**: Başlangıç/bitiş onayı.
- **Ödeme**: Güvenli escrow ödeme.
- **Puanlama & Yorum**: İş arayanları değerlendir.

## 5. Kullanıcı Akışları
### İş Arayan Akışı (Özet)
1. Kayıt → Profil oluşturma → Konum ve uygunluk ayarı
2. İlanları keşfetme → Başvuru
3. Teklif kabul → İşe başlama → Çalışma tamamlama
4. Ücretin onaylanması → Ödeme → Puanlama

### İşveren Akışı (Özet)
1. Kayıt → İş ilanı oluşturma
2. Başvuruları inceleme → Aday seçme
3. İş başlatma → İş bitiş onayı
4. Ödeme → Puanlama

## 6. Bilgi Mimarisi
### Ana Navigasyon
- **Keşfet** (İş Arayan)
- **İlanlarım** (İşveren)
- **Takvim**
- **Mesajlar**
- **Profil**

### Filtreler
- Konum (km)
- Ücret aralığı
- Çalışma saatleri
- İş türü
- Deneyim seviyesi

## 7. Güven & Doğrulama
- Kimlik doğrulama (KYC)
- Telefon doğrulama
- Profil doğrulama rozetleri
- Karşılıklı puanlama sistemi
- Güvenli ödeme/escrow

## 8. Monetizasyon
- İşverenlerden hizmet bedeli (komisyon)
- Öne çıkarılmış ilan ücretleri
- İş arayanlar için opsiyonel premium görünürlük

## 9. Ölçeklenebilirlik ve Gelecek Özellikler
- Kurumsal panel (toplu ilan yönetimi)
- AI destekli eşleşme önerileri
- İş gücü rezervasyon/planlama
- Sigorta ve mikro sigorta entegrasyonu

## 10. Basit Wireframe (Metin Tabanlı)
```
[Keşfet]
- İş Kartı
  - Başlık
  - Konum, Ücret, Süre
  - “Başvur” butonu

[İlan Detayı]
- İş tanımı
- Ücret ve süre
- İşveren puanı
- “Başvur” butonu

[Profil]
- Beceriler
- Puan ve yorumlar
- Uygunluk takvimi
```

## 11. KPI’lar
- Günlük ilan sayısı
- Başvuru → kabul oranı
- İş tamamlanma oranı
- Ortalama eşleşme süresi
- Kullanıcı memnuniyet puanı

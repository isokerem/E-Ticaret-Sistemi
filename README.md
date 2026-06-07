# 🛒 E-Ticaret Test Projesi — NUnit ile Yazılım Test Raporu

## 📋 Proje Bilgileri

| Bilgi | Değer |
|-------|-------|
| **Proje Adı** | ECommerceApp |
| **Framework** | .NET 8.0 |
| **Test Framework** | NUnit 4.x |
| **Dil** | C# 10+ |
| **Tarih** | Haziran 2026 |
| **Toplam Test Sayısı** | 25 |

---

## 1. 📊 STLC Süreci (Software Testing Life Cycle)

Yazılım Test Yaşam Döngüsü, yazılım testinin sistematik olarak yürütülmesi için takip edilen aşamalardan oluşur.

### Faz 1: Gereksinim Analizi (Requirement Analysis)
Bu projede e-ticaret sisteminin temel gereksinimleri analiz edilmiştir:
- Ürün yönetimi (oluşturma, stok takibi)
- Sepet işlemleri (ekleme, çıkarma, toplam hesaplama)
- Sipariş işlemleri (sipariş verme, stok kontrolü, minimum tutar kontrolü)
- İndirim sistemi (yüzdelik indirim uygulama)

**Çıktı:** Test edilecek fonksiyonlar ve modüller belirlendi.

### Faz 2: Test Planlama (Test Planning)
- **Test türleri:** Unit (White Box), Black Box, Gray Box, Integration testleri
- **Test teknikleri:** Equivalence Partitioning (EP), Boundary Value Analysis (BVA)
- **Araçlar:** NUnit 4.x, .NET 8 SDK, dotnet test CLI
- **Kapsam:** 4 ana sınıf (Product, Cart, CartItem, OrderService), 25 test senaryosu

**Çıktı:** Test stratejisi ve planı hazırlandı.

### Faz 3: Test Case Geliştirme (Test Case Development)
- Toplam **25 test case** yazıldı
- Her test case için:
  - Açıklama ve beklenen davranış
  - Arrange-Act-Assert (AAA) yapısı
  - Kategori etiketleri (`[Category]`)
  - XML dokümantasyonu

**Çıktı:** Test case dokümanı ve test kodu hazırlandı.

### Faz 4: Test Yürütme (Test Execution)
- `dotnet test` komutu ile tüm testler çalıştırıldı
- Başarılı ve başarısız testler raporlandı
- Beklenen hatalar (intentional bugs) doğrulandı

**Çıktı:** Test sonuçları ve hata raporları.

### Faz 5: Test Kapanışı (Test Closure)
- Toplam: **25 test**
- Başarılı: **~19 test**
- Başarısız: **~6 test** (beklenen buglar nedeniyle)
- Tüm buglar dokümante edildi
- Hata kavramları (Error, Fault, Failure, Defect) örneklendirildi

**Çıktı:** Final test raporu ve öğrenilen dersler.

---

## 2. 🧪 Test Türleri Açıklaması

### 2.1 Unit Test (Birim Testi) — White Box
- **Tanım:** Kodun iç yapısını bilerek, tek bir metodun veya fonksiyonun doğru çalışıp çalışmadığını test eder.
- **Kapsam:** Tek bir sınıf veya metod
- **Bu projede:** `Cart.AddProduct()`, `Cart.GetTotal()`, `Cart.RemoveProduct()`, `OrderService.ApplyDiscount()` metodları doğrudan test edildi.
- **Avantaj:** Hataların erken tespit edilmesi
- **Dosya:** `Tests/UnitTests/UnitTests.cs`

### 2.2 Black Box Test (Kara Kutu Testi)
- **Tanım:** Sistemin iç yapısını bilmeden, sadece girdilere karşı beklenen çıktıları kontrol eder.
- **Kapsam:** Sistemin dışarıdan gözlemlenen davranışı
- **Bu projede:** `PlaceOrder()` metoduna çeşitli girdiler (boş sepet, null müşteri, yetersiz stok) verilerek çıktılar kontrol edildi.
- **Avantaj:** Kullanıcı bakış açısından test
- **Dosya:** `Tests/BlackGrayBoxTests.cs` (BlackBoxTests sınıfı)

### 2.3 Gray Box Test (Gri Kutu Testi)
- **Tanım:** Sistemin kısmen iç yapısını bilerek, hem girdi-çıktı hem de bazı iç mekanizmaları test eder.
- **Kapsam:** Bileşenler arası etkileşim
- **Bu projede:** Stok düşme mekanizması, aynı ürün birleştirme, sipariş doğrulama sırası bilinerek test edildi.
- **Avantaj:** Black box'tan daha hedefli, white box'tan daha gerçekçi
- **Dosya:** `Tests/BlackGrayBoxTests.cs` (GrayBoxTests sınıfı)

### 2.4 Integration Test (Entegrasyon Testi)
- **Tanım:** Birden fazla bileşenin birlikte doğru çalışıp çalışmadığını test eder.
- **Kapsam:** Product → Cart → OrderService tam akışı
- **Bu projede:** Ürün oluşturmadan sipariş tamamlamaya kadar tam akış test edildi.
- **Avantaj:** Bileşenler arası uyumsuzlukların tespiti
- **Dosya:** `Tests/IntegrationTests/IntegrationTests.cs`

---

## 3. 📝 Test Case Tablosu

| # | Test ID | Test Adı | Tür | Teknik | Beklenen Sonuç | Gerçek Sonuç | Durum |
|---|---------|----------|------|--------|----------------|--------------|-------|
| 1 | UT-001 | AddProduct_ValidProduct_IncreasesCartItemCount | Unit (White Box) | EP | Sepet sayısı 1 artar | Sepet sayısı 1 arttı | ✅ PASS |
| 2 | UT-002 | GetTotal_MultipleItems_ReturnsCorrectSum | Unit (White Box) | EP | 3750 TL | 1755 TL (BUG #1) | ❌ FAIL |
| 3 | UT-003 | ApplyDiscount_ValidPercent_ReducesTotalCorrectly | Unit (White Box) | EP | 1350 TL | ~1200.8 TL (BUG #1+#4) | ❌ FAIL |
| 4 | UT-004 | ApplyDiscount_ZeroPercent_TotalUnchanged | Unit (White Box) | BVA | Toplam değişmez | Toplam değişmedi | ✅ PASS |
| 5 | UT-005 | ApplyDiscount_HundredPercent_TotalBecomesZero | Unit (White Box) | BVA | 0 TL | Negatif değer (BUG #4) | ❌ FAIL |
| 6 | UT-006 | RemoveProduct_ExistingProduct_RemovesFromCart | Unit (White Box) | EP | Ürün kaldırılır | Ürün kaldırıldı | ✅ PASS |
| 7 | UT-007 | RemoveProduct_NonExistingProduct_ReturnsFalse | Unit (White Box) | EP | false döner | false döndü | ✅ PASS |
| 8 | UT-008 | AddProduct_NegativeQuantity_ThrowsException | Unit (White Box) | BVA | Exception fırlatır | Exception fırlatıldı | ✅ PASS |
| 9 | BB-001 | PlaceOrder_ValidOrder_ReturnsSuccess | Black Box | EP | Status="Success" | Status="Success" | ✅ PASS |
| 10 | BB-002 | PlaceOrder_EmptyCart_ReturnsFailed | Black Box | EP | Status="Failed" | Status="Failed" | ✅ PASS |
| 11 | BB-003 | PlaceOrder_OutOfStock_ReturnsFailed | Black Box | BVA | Status="Failed" | Status="Failed" (stock=0 → Bug #2 tetiklenmez) | ✅ PASS |
| 12 | BB-004 | PlaceOrder_InsufficientStock_ReturnsFailed | Black Box | BVA | Status="Failed" | Status="Success" (BUG #2) | ❌ FAIL |
| 13 | BB-005 | PlaceOrder_BelowMinimumAmount_ReturnsFailed | Black Box | BVA | Status="Failed" | Status="Success" (BUG #3) | ❌ FAIL |
| 14 | BB-006 | PlaceOrder_NullCustomerName_ReturnsFailed | Black Box | EP | Status="Failed" | Status="Failed" | ✅ PASS |
| 15 | GB-001 | PlaceOrder_StockBecomesZeroAfterOrder_NextOrderFails | Gray Box | EP | İkinci sipariş Failed | İkinci sipariş Failed | ✅ PASS |
| 16 | GB-002 | Cart_AddSameProductTwice_QuantityIncreases | Gray Box | — | Miktar=5, Items=1 | Miktar=5, Items=1 | ✅ PASS |
| 17 | GB-003 | OrderService_StockDecreasedAfterSuccessfulOrder | Gray Box | — | Stok 3 azalır | Stok 3 azaldı | ✅ PASS |
| 18 | GB-004 | Discount_AppliedBeforeMinimumCheck_AffectsMinimumValidation | Gray Box | BVA | Sipariş başarılı | Sipariş başarılı | ✅ PASS |
| 19 | GB-005 | ValidateOrder_EmptyCart_ReturnsInvalid | Gray Box | EP | isValid=false | isValid=false | ✅ PASS |
| 20 | IT-001 | FullFlow_AddProduct_PlaceOrder_Success | Integration | — | Sipariş başarılı | Sipariş başarılı | ✅ PASS |
| 21 | IT-002 | FullFlow_InsufficientStock_OrderFails | Integration | BVA | Status="Failed" | Status="Success" (BUG #2) | ❌ FAIL |
| 22 | IT-003 | FullFlow_ApplyDiscount_ThenPlaceOrder | Integration | EP | 2400 TL | 1800.6 TL (BUG #4 çift indirim) | ❌ FAIL |
| 23 | IT-004 | FullFlow_MultipleProducts_TotalCorrect | Integration | EP | Total=8900 | Total=8704 (BUG #1) | ❌ FAIL* |
| 24 | IT-005 | FullFlow_OrderStatusTracking | Integration | — | 3 siparişin durumu doğru | Durumlar doğru | ✅ PASS |
| 25 | IT-006 | FullFlow_DiscountAndStockUpdate_Integration | Integration | — | Stok azalır, indirim doğru | Kısmen doğru | ✅ PASS |

> **Not:** Test 23 (IT-004) toplam tutarı kontrol eder ve BUG #1 nedeniyle FAIL olması beklenir.

---

## 4. ❌ Fail Olan Testlerin Listesi ve Bug Nedenleri

### Test 2 — UT-002: GetTotal_MultipleItems_ReturnsCorrectSum
- **Beklenen:** (1500×2) + (250×3) = **3750 TL**
- **Gerçek:** (1500+2) + (250+3) = **1755 TL**
- **Neden:** **BUG #1** — `Cart.GetTotal()` metodu `Price * Quantity` yerine `Price + Quantity` hesaplıyor.

### Test 3 — UT-003: ApplyDiscount_ValidPercent_ReducesTotalCorrectly
- **Beklenen:** 1500 × 0.90 = **1350 TL**
- **Gerçek:** ~**1200.8 TL** (BUG #1 ve BUG #4 birlikte etkili)
- **Neden:** **BUG #1** (hatalı toplam) + **BUG #4** (çift indirim)

### Test 5 — UT-005: ApplyDiscount_HundredPercent_TotalBecomesZero
- **Beklenen:** **0 TL**
- **Gerçek:** **Negatif değer** (toplam − toplam − toplam = −toplam)
- **Neden:** **BUG #4** — İndirim iki kez uygulanıyor.

### Test 12 — BB-004: PlaceOrder_InsufficientStock_ReturnsFailed
- **Beklenen:** Status = **"Failed"** (stok=1, miktar=5)
- **Gerçek:** Status = **"Success"** (stok kontrolü hatalı)
- **Neden:** **BUG #2** — `stock > 0` kontrolü `stock >= quantity` yerine kullanılıyor.

### Test 13 — BB-005: PlaceOrder_BelowMinimumAmount_ReturnsFailed
- **Beklenen:** Status = **"Failed"** (toplam 30 TL < 50 TL minimum)
- **Gerçek:** Status = **"Success"** (eşik yanlış)
- **Neden:** **BUG #3** — Minimum tutar eşiği 50 TL yerine 10 TL olarak ayarlı + **BUG #1** etkisi.

### Test 21 — IT-002: FullFlow_InsufficientStock_OrderFails
- **Beklenen:** Status = **"Failed"** (stok=2, miktar=5)
- **Gerçek:** Status = **"Success"**
- **Neden:** **BUG #2** — Stok kontrolü yetersiz.

### Test 22 — IT-003: FullFlow_ApplyDiscount_ThenPlaceOrder
- **Beklenen:** İndirimli toplam = **2400 TL** (3000 × 0.80)
- **Gerçek:** **1800.6 TL** (çift indirim)
- **Neden:** **BUG #4** — İndirim iki kez uygulanıyor. Assert güçlendirildi, artık Bug #4 yakalanıyor.

### Test 23 — IT-004: FullFlow_MultipleProducts_TotalCorrect
- **Beklenen:** Total = **8900 TL**
- **Gerçek:** Total = **8704 TL**
- **Neden:** **BUG #1** — Toplam hesaplama hatalı.

---

## 5. 🐛 Bug Listesi Tablosu

| Bug # | Konum | Sınıf.Metod | Açıklama | Şiddet | Etkilenen Testler |
|-------|-------|-------------|----------|--------|-------------------|
| BUG-001 | `Core/Cart.cs` | `Cart.GetTotal()` | `Price * Quantity` yerine `Price + Quantity` kullanılıyor | **Kritik** | UT-002, UT-003, BB-005, IT-004 |
| BUG-002 | `Core/OrderService.cs` | `OrderService.PlaceOrder()` | Stok kontrolünde `stock > 0` yerine `stock >= quantity` olmalı | **Yüksek** | BB-004, IT-002 |
| BUG-003 | `Core/OrderService.cs` | `OrderService.PlaceOrder()` | Minimum sipariş tutarı eşiği `10 TL` yerine `50 TL` olmalı | **Orta** | BB-005 |
| BUG-004 | `Core/OrderService.cs` | `OrderService.ApplyDiscount()` | İndirim miktarı toplamdan iki kez çıkarılıyor (çift indirim) | **Kritik** | UT-003, UT-005 |

---

## 6. 📚 Hata Kavramları Örnekleri

Yazılım test terminolojisinde dört temel hata kavramı vardır. Bu projeden örneklerle açıklayalım:

### 6.1 Error (Hata — İnsan Kaynaklı)
> **Tanım:** Geliştiricinin düşünce veya kodlama sırasında yaptığı yanlışlık.

**Bu projedeki örnek:**
Geliştirici, `ApplyDiscount` metodunda indirim hesaplamasını yazarken dikkatsizce indirim miktarını iki kez çıkardı. Bu bir **insan hatası**dır — yanlış mantık kurulmuştur.

```csharp
// Geliştirici şunu yazmak istedi:
var discountedTotal = total - discountAmount;

// Ama şunu yazdı (Error):
var discountedTotal = total - discountAmount - discountAmount;
```

### 6.2 Fault (Kusur — Koddaki Yanlışlık)
> **Tanım:** Error sonucunda kodda oluşan yanlış ifade veya mantık.

**Bu projedeki örnek:**
`ApplyDiscount` metodundaki hatalı formül bir **fault**tur. Kod derlenebilir ve çalışabilir, ancak içinde yanlış bir ifade barındırır:

```csharp
// FAULT: Bu satır hatalı formül içeriyor
var discountedTotal = total - discountAmount - discountAmount; // Çift çıkarma
```

### 6.3 Failure (Başarısızlık — Yanlış Çıktı)
> **Tanım:** Fault'un çalışma zamanında gözlemlenen yanlış sonuç üretmesi.

**Bu projedeki örnek:**
`ApplyDiscount_HundredPercent_TotalBecomesZero` testi çalıştığında:
- **Beklenen:** 0 TL (tam indirim)
- **Gerçek:** Negatif değer (-1501 TL)

Bu, fault'un çalışma zamanında **failure** olarak ortaya çıkmasıdır. Test çalıştırılana kadar hata görünmez.

### 6.4 Defect / Bug (Raporlanmış Hata)
> **Tanım:** Failure tespit edildikten sonra resmi olarak kaydedilen ve takip edilen hata.

**Bu projedeki örnek:**
Yukarıdaki failure tespit edildikten sonra **BUG-004** olarak kayıt altına alınmıştır:

| Alan | Değer |
|------|-------|
| Bug ID | BUG-004 |
| Başlık | ApplyDiscount çift indirim uyguluyor |
| Şiddet | Kritik |
| Durum | Açık |
| Adımlar | 1. Sepete ürün ekle 2. %100 indirim uygula 3. Sonuç negatif |

### Hata Akış Zinciri

```
Error (İnsan Hatası) → Fault (Koddaki Kusur) → Failure (Yanlış Çıktı) → Defect (Raporlanmış Bug)
     ↑                      ↑                        ↑                       ↑
Geliştirici yanlış      Kodda hatalı           Test çalışınca           Kayıt altına
  düşündü               formül var             yanlış sonuç              alındı
```

---

## 7. 🎯 Test Stratejileri

### 7.1 Agile Testing (Çevik Test)
- **Tanım:** Yazılım geliştirme sürecinin her sprint'inde sürekli test yapılması.
- **Bu projede uygulanması:** Her yeni özellik (Cart, OrderService) eklendikçe ilgili unit testler yazılır ve çalıştırılır. Sprint sonunda tüm testler tekrar koşulur.
- **Avantajlar:** Hızlı geri bildirim, erken hata tespiti, değişen gereksinimlere uyum.
- **Prensipler:** Test-Driven Development (TDD), Continuous Integration, Pair Testing.

### 7.2 Risk-Based Testing (Risk Tabanlı Test)
- **Tanım:** En yüksek riskli ve en kritik bileşenlere öncelik vererek test yapılması.
- **Bu projede uygulanması:**
  - **Yüksek Risk:** `GetTotal()` — Yanlış hesaplama doğrudan mali kayba yol açar → Yoğun test
  - **Yüksek Risk:** `PlaceOrder()` — Stok yönetimi ve sipariş doğrulaması kritik → Çoklu senaryo
  - **Orta Risk:** `ApplyDiscount()` — Mali etki var → EP ve BVA teknikleri
  - **Düşük Risk:** `RemoveProduct()` — Basit operasyon → Temel test yeterli
- **Avantajlar:** Kaynakların verimli kullanımı, kritik hataların öncelikli tespiti.

### 7.3 Regression Testing (Regresyon Testi)
- **Tanım:** Yeni değişikliklerin mevcut çalışan işlevselliği bozmadığını doğrulama.
- **Bu projede uygulanması:** Buglar düzeltildikten sonra tüm 25 test tekrar çalıştırılarak mevcut özelliklerin bozulmadığı doğrulanır.
  - BUG #1 düzeltildi → Tüm testler çalıştırılır
  - BUG #2 düzeltildi → Stok ile ilgili tüm testler + genel testler çalıştırılır
- **Avantajlar:** Yan etki riskinin azaltılması, güven artışı.
- **Araçlar:** `dotnet test` ile otomatik regresyon testi koşumu.

---

## 8. 📈 Test Sonuç Özeti (Test Summary)

```
╔══════════════════════════════════════════════════════╗
║              TEST SONUÇ ÖZETİ                       ║
╠══════════════════════════════════════════════════════╣
║                                                      ║
║  Toplam Test Sayısı    :  25                         ║
║  ✅ Başarılı (PASS)    :  17                         ║
║  ❌ Başarısız (FAIL)   :   8                         ║
║  Başarı Oranı          :  %68                        ║
║                                                      ║
╠══════════════════════════════════════════════════════╣
║  Test Türlerine Göre Dağılım                         ║
╠══════════════════════════════════════════════════════╣
║  Unit Tests       :  8 test  (5 PASS, 3 FAIL)       ║
║  Black Box Tests  :  6 test  (4 PASS, 2 FAIL)       ║
║  Gray Box Tests   :  5 test  (5 PASS, 0 FAIL)       ║
║  Integration Tests:  6 test  (3 PASS, 3 FAIL)       ║
║                                                      ║
╠══════════════════════════════════════════════════════╣
║  Bug Etkisi                                          ║
╠══════════════════════════════════════════════════════╣
║  BUG #1 (GetTotal)    : 4 teste etki (2+ FAIL)      ║
║  BUG #2 (Stok kontrol): 2 teste etki (2 FAIL)       ║
║  BUG #3 (Min tutar)   : 1 teste etki (1 FAIL)       ║
║  BUG #4 (Çift indirim): 3 teste etki (3 FAIL)       ║
║                                                      ║
╚══════════════════════════════════════════════════════╝
```

### Teknik Bazında Dağılım

| Teknik | Test Sayısı | PASS | FAIL |
|--------|-------------|------|------|
| Equivalence Partitioning (EP) | 14 | 11 | 3 |
| Boundary Value Analysis (BVA) | 9 | 5 | 4 |
| Genel | 2 | 2 | 0 |

---

## 9. 🔧 Projeyi Çalıştırma

### Ön Gereksinimler
- .NET 8 SDK kurulu olmalıdır
- Terminal / Komut satırı erişimi

### Demo Çalıştırma
```bash
cd ECommerceApp
dotnet run
```

### Testleri Çalıştırma
```bash
cd ECommerceApp
dotnet test
```

### Belirli Kategorideki Testleri Çalıştırma
```bash
# Sadece Unit testleri
dotnet test --filter "Category=UnitTests"

# Sadece Black Box testleri
dotnet test --filter "Category=BlackBoxTests"

# Sadece Gray Box testleri
dotnet test --filter "Category=GrayBoxTests"

# Sadece Integration testleri
dotnet test --filter "Category=IntegrationTests"

# Sadece EP teknikleri
dotnet test --filter "Category=EP"

# Sadece BVA teknikleri
dotnet test --filter "Category=BVA"
```

---

## 10. 📁 Proje Yapısı

```
ECommerceApp/
├── Core/
│   ├── Product.cs          # Ürün sınıfı
│   ├── Cart.cs             # Sepet sınıfı (BUG #1 içerir)
│   └── OrderService.cs     # Sipariş servisi (BUG #2, #3, #4 içerir)
├── Tests/
│   ├── UnitTests/
│   │   └── UnitTests.cs    # 8 adet White Box unit testi
│   ├── IntegrationTests/
│   │   └── IntegrationTests.cs  # 6 adet entegrasyon testi
│   └── BlackGrayBoxTests.cs     # 6 Black Box + 5 Gray Box testi
├── ECommerceApp.csproj     # Proje dosyası (NuGet referansları)
├── Program.cs              # Demo çalıştırma noktası
└── README.md               # Bu rapor dosyası
```

---

> **Hazırlayan:** E-Ticaret Test Projesi  
> **Tarih:** Haziran 2026  
> **Amaç:** Yazılım test kavramlarının pratik uygulaması ve STLC sürecinin gösterimi

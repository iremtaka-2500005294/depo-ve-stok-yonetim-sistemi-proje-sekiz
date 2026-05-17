# Depo ve Stok Yönetim Sistemi — Kod Açıklaması

## Genel Bakış

Proje iki ana modülden oluşmaktadır:

| Dosya | Sorumluluk |
|---|---|
| `depo_sistemi.py` | İş mantığı (OOP sınıfları, veri modeli, kalıcı depolama) |
| `gui.py` | Tkinter tabanlı grafik arayüz, kullanıcı yönetimi, ekran bileşenleri |

Uygulama, **Müdür** ve **Müşteri** olmak üzere iki farklı kullanıcı rolünü destekleyen rol tabanlı bir depo/stok yönetim sistemidir.

---

## 1. `depo_sistemi.py` — İş Mantığı Modülü

### 1.1 `Kategori` Sınıfı

Ürünlerin gruplandığı kategori nesnelerini temsil eder.

**Özellikler:**
- `kategori_id` — Otomatik artan benzersiz kimlik (`_id_sayaci` sınıf değişkeniyle yönetilir)
- `ad` — Kategori adı (örn. "Elektronik", "Giyim")
- `aciklama` — İsteğe bağlı açıklama metni

**Not:** `_id_sayaci` sınıf değişkeni, her yeni `Kategori` nesnesi oluşturulduğunda bir artırılır; böylece her kategoriye benzersiz bir ID atanır. Aynı ID mekanizması `Tedarikci`, `Urun` ve `Siparis` sınıflarında da kullanılmaktadır.

---

### 1.2 `Tedarikci` Sınıfı

Ürünleri temin eden tedarikçileri temsil eder.

**Özellikler:**
- `tedarikci_id` — Otomatik artan benzersiz kimlik
- `ad` — Tedarikçi adı
- `telefon` — İletişim numarası
- `aktif` — Tedarikçinin aktif/pasif durumu (varsayılan: `True`)

**Metodlar:**
- `devre_disi_birak()` — `aktif` değerini `False` yaparak tedarikçiyi pasife alır. Silmek yerine pasife alma, geçmiş sipariş kayıtlarının bozulmamasını sağlar.

---

### 1.3 `Urun` Sınıfı

Sistemdeki her ürünü temsil eden ana veri sınıfıdır.

**Özellikler:**
- `urun_id` — Otomatik artan benzersiz kimlik
- `ad` — Ürün adı
- `stok` — Güncel stok adedi
- `fiyat` — Birim fiyat (TL)
- `kategori` — İlişkili `Kategori` nesnesi (opsiyonel)
- `tedarikci` — İlişkili `Tedarikci` nesnesi (opsiyonel)

**Sınıf sabiti `DURUM_RENKLERI`:** Stok durumu etiketlerine karşılık gelen HEX renk kodları. GUI'deki renk göstergeleri bu sözlükten beslenir.

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `stok_arttir(miktar)` | Stoka miktar ekler; negatif/sıfır değerde `ValueError` fırlatır |
| `stok_azalt(miktar)` | Stoktan miktar düşer; yetersiz stokta `ValueError` fırlatır |
| `stok_durumu()` | Stok miktarına göre "Kritik / Düşük / Normal / Yüksek" döndürür |
| `toplam_deger()` | `stok × fiyat` hesaplar, 2 ondalık basamağa yuvarlar |
| `ozet()` | Ürünün tüm bilgilerini içeren bir `dict` döndürür (tablo gösterimi için kullanılır) |

**Stok durumu eşikleri:**
- `0` → Kritik
- `1–10` → Düşük
- `11–50` → Normal
- `51+` → Yüksek

---

### 1.4 `Siparis` Sınıfı

Müşteri veya müdür tarafından oluşturulan sipariş nesnelerini temsil eder.

**Özellikler:**
- `siparis_id` — Otomatik artan benzersiz kimlik
- `urun` — Sipariş edilen `Urun` nesnesi
- `adet` — Sipariş adedi
- `tarih` — Sipariş tarihi (varsayılan: bugün)
- `durum` — `"Beklemede"`, `"Onaylandı"` veya `"İptal"` değerlerinden biri
- `kullanici` — Siparişi oluşturan kullanıcı adı

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `siparis_olustur()` | Siparişi onaylar, stoktan düşer, özet dict döndürür |
| `iptal_et()` | Yalnızca "Beklemede" durumundaki siparişi iptal eder |
| `durum_guncelle(yeni_durum)` | Durum geçişini uygular ve stoka yansıtır |
| `toplam_tutar()` | `adet × fiyat` hesaplar |

**Durum geçiş kuralları ve stok etkisi:**

```
Beklemede → Onaylandı : Stoktan düşer
Beklemede → İptal     : Stok değişmez
Onaylandı → İptal     : Stok geri eklenir
İptal     → Onaylandı : Stoktan düşer
İptal     → Beklemede : Stok değişmez
```

---

### 1.5 `Depo` Sınıfı

Tüm depo operasyonlarını merkezi olarak yöneten ana konteyner sınıfıdır. Ürünler, siparişler, kategoriler ve tedarikçiler bu sınıf üzerinden yönetilir.

**Özellikler:**
- `urunler` — `{urun_id: Urun}` formatında sözlük
- `siparisler` — `Siparis` nesnelerinin listesi
- `kategoriler` — `Kategori` nesnelerinin listesi
- `tedarikciler` — `Tedarikci` nesnelerinin listesi
- `kategori_esikler` — `{kategori_id: esik_degeri}` formatında sözlük; kritik stok uyarılarında kullanılır
- `dosya_yolu` — Kalıcı depolama için JSON dosya yolu (varsayılan: `depo_verisi.json`)

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `kategori_ekle(ad, aciklama)` | Yeni kategori oluşturur ve listeye ekler |
| `tedarikci_ekle(ad, telefon)` | Yeni tedarikçi oluşturur ve listeye ekler |
| `urun_ekle(ad, stok, fiyat, ...)` | Yeni ürün oluşturur ve `urunler` sözlüğüne ekler |
| `urun_bul(urun_id)` | ID ile ürün arar; bulunamazsa `None` döndürür |
| `urun_sil(urun_id)` | Ürünü sözlükten kaldırır |
| `tum_urunler()` | Tüm ürünlerin listesini döndürür |
| `siparis_ver(urun_id, adet, durum, kullanici)` | Yeni sipariş oluşturur; isteğe bağlı durum anında uygulanır |
| `kritik_stok_listesi()` | Kategoriye özel eşiğin altındaki ürünleri döndürür |
| `kategori_esigi_ayarla(kategori_id, esik)` | Bir kategorinin kritik eşik değerini günceller |
| `toplam_envanter_degeri()` | Tüm ürünlerin toplam stok değerini TL cinsinden hesaplar |
| `en_degerli_urun()` | Toplam değeri en yüksek ürünü döndürür |
| `kaydet()` | Tüm veriyi JSON formatında diske yazar |
| `yukle()` | JSON dosyasından veriyi belleğe yükler; dosya yoksa `False` döndürür |

**Kalıcı Depolama (`kaydet` / `yukle`):**  
`kaydet()` metodu çalıştığında sınıf sayaçları (`_id_sayaci`), kategori eşikleri, kategoriler, tedarikçiler, ürünler ve siparişler tek bir JSON nesnesine serileştirilir ve `depo_verisi.json` dosyasına yazılır.

`yukle()` ise bu dosyayı okurken ilişkisel bütünlüğü korur: önce kategoriler ve tedarikçiler bir `id → nesne` haritasına alınır, ardından ürünler ve siparişler bu haritayı kullanarak doğru nesnelere bağlanır. Bu yöntemle `Urun.kategori` gibi alanlar yüklemeden sonra da geçerli Python nesnelerine işaret eder.

---

### 1.6 `AuditLog` Sınıfı

Sistemde gerçekleştirilen her stok ve sipariş değişikliğini kimin, ne zaman yaptığını izleyen denetim günlüğü sınıfıdır.

**Her kayıt şu alanları içerir:**

| Alan | Açıklama |
|---|---|
| `zaman` | ISO-8601 zaman damgası |
| `kullanici` | İşlemi gerçekleştiren kullanıcı adı |
| `eylem` | Eylem kodu (örn. `STOK_ARTIR`, `URUN_EKLE`) |
| `eylem_label` | Kullanıcı dostu Türkçe eylem açıklaması |
| `urun_adi` | Etkilenen ürünün adı |
| `detay` | Serbest metin açıklaması |
| `onceki_deger` | İşlem öncesi stok miktarı |
| `sonraki_deger` | İşlem sonrası stok miktarı |

**Desteklenen eylem kodları:** `STOK_ARTIR`, `STOK_AZALT`, `STOK_SET`, `URUN_EKLE`, `URUN_SIL`, `SIPARIS_OLUSTUR`, `SIPARIS_DURUM`, `TEDARIKCI_EKLE`, `ESIK_DEGISTI`

**Metodlar:**

| Metod | Açıklama |
|---|---|
| `kaydet(kullanici, eylem, urun_adi, ...)` | Yeni kayıt oluşturur; belleğe ve diske yazar |
| `tumunu_getir()` | Tüm kayıtları en yeniden eskiye sıralı döndürür |
| `kullaniciya_gore(kullanici)` | Belirli bir kullanıcının kayıtlarını filtreler |
| `urune_gore(urun_adi)` | Ürün adına göre filtreler (kısmi eşleşme destekler) |
| `son_n(n)` | En son `n` kaydı döndürür (varsayılan: 50) |

**Disk Formatı:** Kayıtlar NDJSON (Newline Delimited JSON) formatında `audit_log.json` dosyasına ekleme modunda (`"a"`) yazılır. Disk hatası uygulamayı durdurmaz (`OSError` yakalanır ve sessizce geçilir).

---

## 2. `gui.py` — Grafik Arayüz Modülü

### 2.1 Renk Paleti ve Yazı Tipi Sabitleri

`RENKLER` sözlüğü, koyu tema için kullanılan 14 rengi HEX kodlarıyla tanımlar. `YAZI` sözlüğü, `Consolas` monospace yazı tipinin farklı boyut ve ağırlıklarını adlandırır. Bu iki sözlük, tüm bileşenler tarafından merkezi kaynak olarak kullanılır; tasarım değişikliği gerektiğinde tek bir yerden güncellenir.

**Renk mantığı:**
- Turuncu (`#f97316`) — Ana vurgu rengi, başlık ve aktif öğeler
- Kırmızı (`#ef4444`) — Silme, kritik uyarı, hata
- Yeşil (`#22c55e`) — Kaydet, başarı, yüksek stok
- Mavi (`#3b82f6`) — Bilgi, ürün ekleme
- Mor (`#a855f7`) — Müdür rolü
- Camgöbeği (`#06b6d4`) — Müşteri rolü

---

### 2.2 Kullanıcı Yönetimi Fonksiyonları

Modül seviyesinde tanımlanmış fonksiyonlar kullanıcı kimlik doğrulamasını ve kayıt işlemlerini yönetir.

| Fonksiyon | Açıklama |
|---|---|
| `sifre_hashle(sifre)` | SHA-256 ile şifreyi hash'ler; düz metin asla diske yazılmaz |
| `kullanicilari_yukle()` | `kullanicilar.json` dosyasını okur; yoksa boş dict döndürür |
| `kullanicilari_kaydet(veri)` | Kullanıcı sözlüğünü JSON olarak kaydeder |
| `kullanici_kayit(kullanici_adi, sifre)` | Yeni müşteri hesabı oluşturur; doğrulama kurallarını uygular |
| `kullanici_giris(kullanici_adi, sifre)` | Giriş doğrular; `(rol, hata_mesaji)` demeti döndürür |

**Doğrulama kuralları (kayıt):**
- Kullanıcı adı en az 3 karakter
- Şifre en az 4 karakter
- Müdür adı kullanılamaz (çakışma önleme)
- Aynı kullanıcı adı ikinci kez kaydedilemez

**Müdür girişi sabit kodlanmıştır:** Kullanıcı adı `"selin arslanpençesi"`, şifre `"1903"`. Müdür veritabanında yer almaz; doğrulama fonksiyonunda ayrı bir koşulla ele alınır.

---

### 2.3 Yardımcı Giriş Bileşenleri

`_sayi_giris_olustur()` ve `_metin_giris_olustur()` fonksiyonları, temayı uygulayan `tk.Entry` widgetları üretir.

- `_sayi_giris_olustur()` — Tkinter'in `validatecommand` mekanizmasıyla anlık tuş doğrulaması yapar; geçersiz karakter girildiğinde tuş etkisiz hale gelir. `ondalik=True` ile ondalıklı sayılara da izin verebilir.
- `_metin_giris_olustur()` — Genel metin girişi; `show="•"` ile şifre alanına dönüştürülebilir.

---

### 2.4 `GirisEkrani` Sınıfı

Uygulama başlatıldığında gösterilen ilk ekrandır. Hem giriş hem de yeni kullanıcı kaydı bu ekran üzerinden yapılır.

**Çalışma prensibi:**
- İki sekme butonu (`GİRİŞ YAP` / `KAYIT OL`) modlar arasında geçiş sağlar.
- `_mod_degistir()` aktif sekmeyi vurgular ve `_form_olustur()` aracılığıyla form alanlarını yeniden çizer.
- Başarılı girişte ekran yok edilir ve yapıcıya (`__init__`) iletilen `callback(kullanici_adi, rol)` çağrılır; bu callback ana uygulamayı başlatır.
- Enter tuşu giriş/kayıt işlemini tetikler.

---

### 2.5 `DepoUygulamasi` Sınıfı

Ana uygulama sınıfıdır. `Depo` ve `AuditLog` nesnelerini barındırır; GUI bileşenlerini koordine eder.

**Başlatma akışı:**
1. `Depo` ve `AuditLog` nesneleri oluşturulur.
2. `_ilk_veri_yukle()` — JSON dosyası varsa veriler yüklenir; yoksa örnek kategoriler, tedarikçiler ve ürünler oluşturulup kaydedilir.
3. Pencere ayarları ve global Treeview stili uygulanır.
4. `GirisEkrani` gösterilir; kullanıcı giriş yapar.
5. `_giris_tamamlandi()` callback'i tetiklenince ana arayüz oluşturulur.

**Arayüz düzeni:**

```
┌─────────────────────────────────────────────┐
│  Sol Panel (240px)  │  Sağ Alan (kalan)     │
│  ─ Logo             │  ─ Üst Bar            │
│  ─ Kullanıcı kartı  │  ─ Notebook (sekmeler)│
│  ─ İstatistikler    │    • Ürün Envanteri   │
│  ─ Menü butonları   │    • Siparişler       │
│  ─ Çıkış            │    • İşlem Kayıtları  │
└─────────────────────────────────────────────┘
```

**Sol panel içeriği:**
- **İstatistik kartları:** Toplam ürün sayısı, kritik stok sayısı, toplam envanter değeri (TL) ve toplam sipariş sayısı. `_istatistik_guncelle()` her değişiklikte yeniden çizilir.
- **Menü butonları:** Role göre değişir. Müdür; ürün ekleme, stok artır/azalt, eşik ayarla, ürün sil ve kaydet butonlarını görür. Müşteri yalnızca sipariş verme butonunu görür.
- **Hover efekti:** Her menü butonu `<Enter>` / `<Leave>` olaylarıyla renk değiştirir.

**Rol tabanlı yetki özeti:**

| Özellik | Müdür | Müşteri |
|---|---|---|
| Ürün listesi görme | ✓ | ✓ |
| Sipariş verme | ✓ | ✓ |
| İşlem kayıtları | Tüm kayıtlar | Yalnızca kendi kayıtları |
| Ürün ekleme/silme | ✓ | ✗ |
| Stok güncelleme | ✓ | ✗ |
| Eşik ayarlama | ✓ | ✗ |
| Kaydet butonu | ✓ | ✗ |

---

### 2.6 Sekmeler (Notebook)

**Ürün Envanteri Sekmesi:**  
Tüm ürünler `ttk.Treeview` bileşeninde listelenir. Sütunlar: ID, Ürün Adı, Stok, Fiyat, Toplam Değer, Durum, Kategori, Tedarikçi. Satır arka plan rengi stok durumuna göre (Kritik/Düşük/Normal/Yüksek) renklendirilir. Üstte arama kutusu anlık filtreleme sağlar.

**Siparişler Sekmesi:**  
Tüm siparişler listelenir (müdür) veya yalnızca kendi siparişleri (müşteri). Sipariş ID, ürün, adet, tarih, tutar, durum ve kullanıcı bilgileri gösterilir.

**İşlem Kayıtları Sekmesi:**  
`AuditLog` üzerindeki tüm kayıtlar gösterilir. Sütunlar: Zaman, Kullanıcı, Eylem, Ürün, Detay. Eylem türüne göre renk etiketleri atanır (yeşil: stok artış, sarı: stok azalış, kırmızı: silme, mavi: ekleme, camgöbeği: sipariş). Kullanıcı adı veya ürün adıyla arama ve eylem türüyle filtreleme desteklenir.

---

### 2.7 Dialog Pencereleri

Müdür menüsündeki her aksiyon, `tk.Toplevel` ile açılan modal dialog pencereleri aracılığıyla gerçekleştirilir. Her dialog merkeze konumlandırılır (`_dialog_ortala()`). İşlem başarıyla tamamlanınca tablo ve istatistikler yenilenir, `AuditLog`'a kayıt düşülür.

**Örnek akış — Stok Artır:**
1. Kullanıcı "Stok Artır" butonuna tıklar.
2. Açılan dialogda ürün seçilir ve miktar girilir.
3. `Urun.stok_arttir()` çağrılır.
4. `AuditLog.kaydet()` ile değişiklik kayıt altına alınır.
5. `Depo.kaydet()` ile veri diske yazılır.
6. Tablo ve istatistikler yenilenir.
7. Sağ alt köşede geçici bildirim (`_bildirim()`) gösterilir.

---

### 2.8 Bildirim Sistemi

`_bildirim(mesaj, renk)` metodu, ekranın sağ alt köşesinde 2,8 saniye görüntülenen dekoratif bir `tk.Toplevel` penceresi oluşturur. Pencere çerçevesizdir (`overrideredirect=True`) ve her zaman üstte kalır (`-topmost`). Sol kenarda renkli bir çizgi aksanı bulunur.

---

### 2.9 Çıkış ve Oturum Yönetimi

`_cikis_yap()` metodu onay dialogu gösterir; onaylanırsa tüm widget'lar temizlenerek `GirisEkrani` yeniden başlatılır. Bu yaklaşım pencereyi kapatmak yerine arayüzü sıfırlayarak çoklu oturum kullanımına olanak tanır.

---

## 3. Veri Akışı

```
Kullanıcı Eylemi (GUI)
        │
        ▼
DepoUygulamasi (Koordinatör)
   ├── Depo (İş Mantığı + Veri)
   │     ├── Urun
   │     ├── Siparis
   │     ├── Kategori
   │     └── Tedarikci
   ├── AuditLog (Denetim)
   │     └── audit_log.json  (NDJSON)
   └── depo_verisi.json       (JSON)
```

---

## 4. Dosya Yapısı (Çalışma Zamanı)

| Dosya | İçerik |
|---|---|
| `depo_verisi.json` | Ürünler, siparişler, kategoriler, tedarikçiler |
| `audit_log.json` | Denetim kaydı (NDJSON; her satır bir kayıt) |
| `kullanicilar.json` | Müşteri hesapları (kullanıcı adı → hash'lenmiş şifre) |

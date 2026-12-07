# Prompt Kütüphanesi: Bekçi

> **"Teknik Uygulama (Prompt Kalitesi)" kriterinin (20 puan) kanıtı.** Her önemli prompt için kullanılan sürüm, sonucu ve neyin neden değiştiği burada tutulur.
> Formül etiketleri: **[R]** Role · **[T]** Task · **[F]** Format (RTF) · **[C][O][S][T][A][R]** (CO-STAR)

---

## P-00 · Marka Beyni (sistem promptu, CO-STAR)

Tam metin: `03-Marka-Beyni-Promptlari.md` → A bölümü

| Sürüm | Değişiklik | Neden |
|---|---|---|
| v1.0 | İlk sürüm: CO-STAR'ın 6 bileşeni, doğruluk kuralı (rakam uydurma yasağı) | Tüm içeriklerin tek bir marka kişiliğinden çıkması için |
| v1.1 | Doğruluk kuralına eklendi: "'En sık', 'çoğu', 'en yaygın' gibi sıklık ifadeleri de istatistiktir; kaynak yoksa kullanma." | B-02 blogunun kontrolünde, rakam içermeyen ama kaynaksız sıklık iddiası taşıyan 2 cümle yakalandı. Hata, tek bir içerikte düzeltilmekle kalmadı, **sisteme kural olarak eklendi.** |

---

## P-02 · Blog yazısı (B-02)

### v1 (kullanılan)

```text
[R] ROLE: Bekçi'nin blog editörü ve SEO yazarı olarak yaz.
[T] TASK: "Oltayı Tanı" sütunu için, Emre personasına yönelik, "Oltalama E-postası
Nasıl Anlaşılır? KOBİ'ler İçin 7 İşaret" başlıklı bir blog yazısı hazırla.
Amaç: ilgi; Google'dan gelen okuyucuya pratik bir kontrol listesi vermek.
[F] FORMAT: 900-1.100 kelime. H1 başlık + 120-155 karakterlik meta açıklama.
Giriş (en fazla 3 cümle), 7 işaret için 7 H2 (her birinde .example alan adlı kısa
bir örnek), "Tuzağa düştüyseniz ne yapmalı?" bölümü, SSS (3 soru), CTA: "Ekibinizin
Bekçi Skoru'nu ücretsiz öğrenin". Anahtar kelime "oltalama e-postası nasıl anlaşılır"
başlıkta, ilk paragrafta ve bir H2'de geçsin. İstatistik gerekiyorsa [KAYNAK GEREKLİ] yaz.
```

**Sonuç:** 823 kelimelik (hedefin altında) bir taslak çıktı. İki cümlede kaynaksız sıklık iddiası vardı.

### v2 (sonraki haftalar için iyileştirilmiş)

```text
[R] ROLE: Bekçi'nin blog editörü ve SEO yazarı olarak yaz.
[T] TASK: (aynı)
[F] FORMAT: 900-1.100 kelime (taslağın sonunda kelime sayısını yaz).
... (v1'deki yapı) ...
+ 7 işaretten sonra "Birlikte inceleyelim" bölümü: uydurma ama gerçekçi tam bir
  örnek e-posta ve içindeki işaretlerin numaralarıyla eşleştirilmesi.
+ Sıklık ve sıralama ifadeleri ("en sık", "çoğu") kaynaksız kullanılmaz.
+ Hukuki ya da kurumsal her bilgiyi [DOĞRULA: kaynak] etiketiyle işaretle.
```

| Değişiklik | Neden |
|---|---|
| Kelime sayısını yazdırmak | v1 hedefin altında kaldı; modelin kendi uzunluğunu kontrol etmesi sağlanıyor |
| "Birlikte inceleyelim" bölümü | Eksik kelimeyi dolgu metinle değil, okura değer katan bir örnekle tamamlamak için. "Oltayı Tanı" sütununa da tam uyuyor. |
| Sıklık ifadesi kuralı | Yakalanan hatanın tekrarlanmaması için |
| `[DOĞRULA]` etiketi | Hukuki bilgilerin (KVKK, USOM) yayından önce mutlaka kontrol edilmesi için |

---

## P-01 · P-03 · P-04 · P-05 · P-07 · Blogdan türetilen metinler

**v1 promptları:** `Icerik-Takvimi-7-Gun.xlsx` → "Görev Promptları" sayfası (her satırda tam RTF metni).
**Çıktılar:** `5-Icerikler/metinler/` klasörü.

**v1 sonucu:** 5 metnin 4'ü hedef uzunluğun altında kaldı (blogla birlikte 6 içerikten 5'i). Bu tek seferlik bir hata değil, bir **örüntü**.

### v2: Tüm görev promptlarına eklenecek ortak satır

```text
[F] FORMAT'a ek: Metni yazdıktan sonra kelime sayısını say ve metnin altına yaz.
Hedef aralığın altındaysa dolgu cümle EKLEME; okura somut bir adım, örnek ya da
soru ekleyerek tamamla. Sıklık ifadesi ("en sık", "çoğu") kaynaksız kullanılmaz.
```

| Değişiklik | Neden |
|---|---|
| Kelime sayısını modele saydırmak | Uzunluk hatası 6 içerikten 5'inde tekrarlandı |
| "Dolgu yerine adım/örnek/soru" kuralı | Uzatma işinin marka sesini ("her içerik somut bir adım verir") bozmaması için |
| Ek doğrulama: Python ile kelime ve kural sayımı | Modelin kendi saydığı sayıya körü körüne güvenmemek için (bkz. Kontrol Listesi) |

---

## P-G · Görsel promptları (G1-G3)

Yapı (v3): **[Sahne: arayüz nesnesi, yazı yerine boş çizgiler]** + **[tek kanca]** + **[fener ışığı kancaya uzanır]** + **[Oran]** + **BEKÇİ STYLE BLOCK v3** (sabit)
Tam metinler: `5-Icerikler/metinler/B-01`, `B-03`, `B-05`, `B-07` dosyalarında. **Araç:** Gemini.

| Sürüm | Değişiklik | Neden | Sonuç |
|---|---|---|---|
| v1 | Kil stili ("soft 3D clay illustration"), masada sıradan nesneler (zarf, telefon, hediye) ve fener. HEX kodlu renkler, "Avoid" listesi. | Sıcak, korkutmayan, klişelerden uzak bir görsel dil | Stile uydu ama **konuyu anlatmadı.** Üç görselde üç farklı fener çıktı. |
| v2 | Mevcut kil görsellere edit moduyla **kanca** eklenmesi | İnsan geri bildirimi: "Görsellerin güvenlikle pek alakası yok gibi." | Prompt yazıldı ama **üretilmedi**; bir sonraki geri bildirim stilin kendisini değiştirdi. |
| **v3 (kullanılan)** | **Düz vektör**, kurumsal B2B yazılım dili. Sahneler gerçek nesneler yerine **arayüz kartları** (gelen kutusu, telefon ekranı, e-posta). Yazı yerine "blank grey bars". Fener düz bir ışık huzmesiyle kancayı gösterir. "Avoid" listesine 3D, kil, insan ve rakam eklendi. | İnsan geri bildirimi: "Görsel tarzı hiç kurumsal değil, bu markaya ve konuya uygun değil." | Dört görselin dördü de **ilk denemede** kullanıldı. Konu yazısız anlaşılıyor; yazı, logo ya da yüz yok. |

**v3'te neyi neden değiştirdik?**
- **Gerçek nesne yerine arayüz kartı:** Bekçi bir yazılım. Gelen kutusu ve telefon ekranı, KOBİ çalışanının tehdidi gerçekten gördüğü yer.
- **"Blank grey bars instead of text":** Arayüz çizince model sahte yazı üretmeye eğilimli olabilir. Yazının yerini açıkça tarif etmek bunu engelledi.
- **Eski görselleri referans olarak yüklememek:** Referans görsel kil stilini geri getirirdi; v3 sıfırdan üretildi.
- **Önce tek görselle deneme:** Stil önce yalnızca G1'de test edildi, beğenilince diğerleri üretildi. Kredi harcamadan önce yönü doğrulamak için.

**Kalan tutarsızlık:** G1'deki fener köşeli, diğer üçünde yuvarlak gaz lambası. Sonraki adım: fener ikonunu Canva'da logodaki fenerle sabitlemek.

**Ders:** Stil kontrolü, anlam kontrolünün yerini tutmaz. Kontrol listesine şu soru eklendi: *"Yazısız bakıldığında konu anlaşılıyor mu?"* İkinci ders: **"Sıcak" ve "kurumsal" çelişmez.** Sıcaklığı ses taşıyabilir, görsel güven vermeli.
## P-V · Video sahne promptları (B-04)

| Sürüm | Değişiklik | Neden |
|---|---|---|
| v1 | "Lantern light brightens, **subtle dust particles** float in the light. Vertical 9:16." | Sahneye canlılık katmak için |
| v2 | Parçacıklar kaldırıldı. "**Only** the lantern glow moves; no particles, no light rays, keep the framing." Oran araç ayarından 9:16 seçildi. | video-1 incelemesi (OpenCV ile kare kare): ① Çıktı 16:9 yatay geldi; promptta "9:16" yazmak yetmedi. ② "Dust particles" ifadesi havada kıvrımlı, parlak bir iplik artefaktı üretti. ③ Araç, sağ üst köşeye markanın "tek ışık kaynağı" kuralına aykırı ikinci bir ışık hüzmesi ekledi. ④ İlk 1,5 saniyede ışıkta ani bir sıçrama oldu. |
| v3 | "**Flat 2D motion graphics**" eklendi. Negatif prompta "3D, clay, realistic, extra light sources" yazıldı. Yalnızca 1. sahne yapay zekayla, 2. ve 3. sahne Canva'da. | Görsel stil düz vektöre geçti; video modelinin görseli 3D'ye çevirmemesi gerekiyor. 20 saniyelik yapay zeka videosu da bütçeyi aşıyordu. |
| v4 | Araç Kling'den **Google Flow**'a geçti. Üç sahne de 8 saniyelik görselden videoya kliplerle üretiliyor. Negatif prompt alanı olmadığı için yasaklar promptun sonuna "No 3D, no particles..." diye yazıldı; araç ses de ürettiği için "Silent" eklendi. Sahne girdileri 1080x1920 hazırlandı (zemin düz lacivert olduğu için Python ile genişletildi; kapanış kartı logodan kodla üretildi). | Bütçe ve erişim. Aracın özelliği (negatif alan yok, otomatik ses) promptun yapısını değiştirdi: **aynı fikir, araca göre farklı yazım.** |

**Ders:** Video modellerinde "biraz canlılık" isteği kontrolsüz efektlere dönüşebiliyor. En güvenlisi hareketi **tek bir nesneyle** sınırlamak ve oran gibi teknik ayarları prompttan değil, aracın kendi ayarlarından yapmak.

## P-H · Hakem (kontrol) promptu · `03` → C bölümü

| Sürüm | Değişiklik | Neden |
|---|---|---|
| v1 | 03 · C promptu olduğu gibi; her metin için ayrı bir yapay zeka ajanı. Ajana yalnızca iki dosya okutuldu: marka rehberi ve içerik. "Nazik olma" talimatı. | Üreten modelin kendi metnini yumuşak puanlamasını önlemek |
| v2 | Promptun "Bilgi" satırına marka bağlamı eklendi: "Ücretsiz Bekçi Skoru markanın tanımlı teklifidir", "KVKK ve USOM bilgileri insan tarafından doğrulandı", "[blog linki] bir yer tutucudur". Her tur için **yeni** ajan; önceki kararları görmüyor. | 1. turda hakemler bu bilinen gerçekleri "doğrulanmamış iddia" saydı ve puanı haksız yere düşürdü. Yeni ajan, önceki turun etkisinde kalmamak için. |

**Sonuç:** 6 metinden 4'ü ilk turda "yayına hazır değil" çıktı. Düzeltilen 4 metnin dördü de son turda eşiği geçti (bkz. `6-Kontrol-ve-Rapor/hakem/Hakem-Sonuclari.md`).

**Ders:** Hakem puanı turdan tura ±0.2-0.4 oynayabiliyor. Asıl değer puanda değil, hakemin listelediği **somut sorunlarda**. Her öneri insan tarafından tek tek değerlendirildi.

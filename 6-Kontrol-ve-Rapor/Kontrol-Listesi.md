# İçerik Kontrol Listesi: Aşama 04

> Yönerge: "Ürettikleri tüm içerikleri yayına almadan önce **marka sesi tutarlılığı**, **telif/etik uygunluk** ve olası **halüsinasyon riski** açısından kontrol etmeli ve bu kontrolü kısaca belgelemelidir."
>
> **Yöntem:** Her içerik iki kontrolden geçer.
> 1. **İnsan kontrolü:** Aşağıdaki tablolar doldurulur.
> 2. **Hakem kontrolü:** `03-Marka-Beyni-Promptlari.md` dosyasının **C** bölümündeki prompt, **yeni ve ayrı bir sohbette** çalıştırılır. Ekran görüntüsü alınır ve ortalama puan Excel'deki "Hakem Ton Ort." sütununa yazılır.

---

## Genel Durum

| ID    | İçerik                  | Hakem puanı (ilk) | Hakem puanı (son) | Telif/etik          | Kaynaklar doğrulandı          | Yayına hazır |
| ----- | ----------------------- | ----------------- | ----------------- | ------------------- | ----------------------------- | ------------ |
| B-02  | Blog: 7 işaret          | 4.0 ❌             | 4.2 ✅ (3. tur)     | ✅                   | ✅ Linkler eklendi (blogda ve aşağıda) | ✅            |
| B-01  | LinkedIn: hafta açılışı | 4.2 ✅             | 4.0 ✅              | ✅                   | ✅ İddia yok                   | ✅            |
| B-03  | Instagram karusel       | 3.8 ❌             | 4.6 ✅              | ✅                   | ✅ İddia yok                   | ✅            |
| B-04  | Video (15-20 sn)        | 4.2 ⚠️ (talimat belirsiz) | — Bilinen sorun, belgelendi | ✅ Müzik yok         | ✅ İddia yok                   | ☐            |
| B-05  | LinkedIn: hikâye        | 3.8 ❌             | 4.2 ✅              | ✅ Kurgusal etiketli | ✅ Kurgusal                    | ✅            |
| B-07  | Seslendirme             | 3.4 ❌             | 4.2 ✅ (3. tur)     | ✅                   | ✅ "Yedi işaret" bloga bağlandı | ✅ Ses yeni metinle üretildi (57 sn) |
| G1-G3 | Görseller (v3 düz vektör) | —               | —                 | ✅ Logo, yazı, yüz yok | —                             | ✅            |
| Ses kapağı | Seslendirme görseli | —              | —                 | ✅                   | —                             | ✅            |

> **Hakem puanları:** Her metin, önceki turları görmemiş **ayrı ve bağımsız bir yapay zeka hakemine** puanlatıldı (03 · C promptu). ✅ = ortalama ≥ 4.0 ve yüksek riskli iddia yok. Ayrıntılar: `6-Kontrol-ve-Rapor/hakem/Hakem-Sonuclari.md`.

---

## B-02 · Blog: "Oltalama E-postası Nasıl Anlaşılır? KOBİ'ler İçin 7 İşaret"

### Halüsinasyon / kaynak kontrolü

| # | Metindeki iddia | Risk | Durum | Kaynak / not |
|---|---|---|---|---|
| 1 | KVKK kapsamında veri ihlali bildirim yükümlülüğü doğabilir | **Yüksek** (hukuki) | ✅ Doğrulandı, `[DOĞRULA]` etiketi kaldırıldı | 6698 sayılı KVKK md. 12/5: "en kısa sürede ilgilisine ve Kurula bildirir". Kanun metni: https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5 · "En kısa süre" = 72 saat (Kurul kararı 2019/10): https://www.kvkk.gov.tr/Icerik/5362/Veri-Ihlali-Bildirimi |
| 2 | USOM zararlı bağlantı ihbarlarını kabul eder | **Orta** | ✅ Doğrulandı, **güncellendi** (aşağıdaki nota bakın) | USOM duyurusu: https://www.usom.gov.tr/ · Yeni adres: https://www.siberguvenlik.gov.tr/ |
| 3 | Şifre ya da doğrulama kodu isteyen mesajda durup kurumu kendi kanalından teyit etmek | Orta | ✅ Doğrulandı | Blog "asla istemez" gibi mutlak bir iddia kurmuyor; "durun ve kendi kanalından teyit edin" diyor. Bankaların resmi uyarılarıyla örtüşüyor: Akbank güvenlik sayfası (SMS doğrulama şifresi ve kart şifresini "kesinlikle istemez"): https://www.akbank.com/bankamiz/guvenlik · TBB uyarısı ("kaynağından emin olmadan linklere tıklamayın, resmi kanaldan doğrulayın"): https://www.cnnturk.com/ekonomi/turkiye-bankalar-birliginden-dijital-dolandiricilik-uyarisi-2165502 |
| 4 | "Phishing" kelimesi "fishing"den türetilmiştir | Düşük | ✅ Doğrulandı | Merriam-Webster: "fishing" kelimesinin yeniden yazımı; "ph-" muhtemelen "phreaking"den. https://www.merriam-webster.com/dictionary/phishing |
| 5 | Dolandırıcılar yapay zeka ile düzgün metin yazabiliyor | Düşük | ✅ Doğrulandı | Europol, "ChatGPT: The impact of Large Language Models on Law Enforcement" (Mart 2023): Büyük dil modellerinin hızlı ve inandırıcı metin üretmesi oltalama ve dolandırıcılığı kolaylaştırabilir. https://www.europol.europa.eu/publications-events/publications/chatgpt-impact-of-large-language-models-law-enforcement |
| — | Sayısal istatistik | — | ✅ Yok | Yazıda bilerek hiç yüzde ya da rakam kullanılmadı. |

> **Yayın öncesi son kontrolde yakalanan güncellik hatası (#2):** Blog "USOM, usom.gov.tr adresinden zararlı bağlantı bildirimlerini kabul eder" diyordu. Kaynak linki eklenirken usom.gov.tr açıldı. Sitede, USOM hizmetlerinin (zararlı bağlantı listeleri, ihbar, duyurular) Siber Güvenlik Başkanlığı'nın **siberguvenlik.gov.tr** adresine taşındığını bildiren bir duyuru vardı. Cümle şöyle güncellendi: "USOM zararlı bağlantı ihbarlarını kabul eder. USOM'un hizmetleri artık Siber Güvenlik Başkanlığı'nın siberguvenlik.gov.tr adresinden sunuluyor." **Ders:** Bir kez "doğrulandı" demek yetmez. Kurum adresleri değişebilir, yayın gününe yakın bir tarihte link tekrar açılmalı.

### Yapay zeka hatası yakalandı ve düzeltildi

| Önce (v1 taslak) | Sorun | Sonra |
|---|---|---|
| "Sahte faturalar ve dekontlar, yıl sonunda **en sık görülen** oltalardan biridir." | Kaynaksız sıklık iddiası (gizli istatistik) | "Yıl sonu, fatura ve dekont trafiğinin arttığı bir dönemdir. Sahte faturalar da bu kalabalığa karışır." |
| "Aciliyet, oltanın **en sık kullandığı** yemdir." | Kaynaksız sıralama iddiası | "Aciliyet, oltanın klasik yemidir." |

> Bu iki hata, rakam içermediği için ilk bakışta "istatistik" gibi görünmeyen gizli iddialardı. Ders: Kontrolde yalnızca rakamlara değil, **"en", "çoğu", "sık"** gibi kelimelere de bakılmalı.

### Telif / etik kontrolü

| Kontrol | Sonuç |
|---|---|
| Gerçek kurum adı, logosu ya da alan adı kullanıldı mı? | ✅ Hayır. Tüm örnek adresler `.example` uzantılı ve kurgusal. |
| Gerçek bir firma ya da kişi kurban olarak gösterildi mi? | ✅ Hayır. |
| Başka bir kaynaktan metin alıntısı var mı? | ✅ Yok. |
| Çalışanı suçlayan bir dil var mı? | ✅ Yok. Tersine, "haber veren çalışana teşekkür edin" deniyor. |
| AI kullanımı belirtildi mi? | ✅ Yazının sonunda not var. |

### Marka sesi kontrolü (insan)

| Kural (02-Marka-Sesi-Rehberi) | Sonuç |
|---|---|
| Hitap "siz" | ✅ |
| Korku dili yok ("felaket", "hacklenmek üzeresiniz") | ✅ |
| Teknik terim ilk kullanımda açıklandı | ✅ "Oltalama (phishing)" |
| Ünlem en fazla 1, blogda emoji yok | ✅ Ünlem 0, emoji 0 |
| "Bugün yapabileceğiniz tek şey" ile bitiyor | ✅ |
| Uzunluk 900-1.100 kelime | ✅ ~990 kelime (v3, CTA hariç) |
| Anahtar kelime başlıkta, ilk paragrafta ve bir H2'de geçiyor | ✅ |

---

## B-01 · B-03 · B-04 · B-05 · B-07: Blogdan türetilen içerikler

### Otomatik kural kontrolü (Python betiğiyle sayıldı)

| ID | Kelime | Hedef | Emoji | Ünlem | Yasaklı kelime* | Sonuç |
|---|---|---|---|---|---|---|
| B-01 LinkedIn (v2) | 126 | 120-160 | 1 | 0 | yok | ✅ |
| B-03 Instagram açıklaması (v2) | 61 | 50-70 | 1 | 0 | yok | ✅ |
| B-04 Video dış sesi | 42 | 40-50 | 0 | 0 | yok | ✅ |
| B-05 LinkedIn hikâye (v2) | 180 | 150-200 | 1 | 0 | yok | ✅ |
| B-07 Seslendirme (v3) | 130 | 110-130 | 0 | 0 | yok | ✅ |

\* Aranan kelimeler: "en sık", "çoğu", "en yaygın", "giderek artan", "asla", "garanti", "%100", "felaket", "hacklen-", "kıyamet", "en zayıf halka", "dikkatsiz", "aptal"

### Yakalanan ve düzeltilen sorunlar

| İçerik | Sorun | Düzeltme |
|---|---|---|
| B-01, B-04, B-05, B-07 | İlk taslakların dördü de hedef uzunluğun altında kaldı (99, 34, 131 ve 98 kelime). Blogda da aynısı olmuştu. | Dolgu kelimeyle değil, işe yarayan cümlelerle tamamlandı: "emin değilseniz uygulamayı açın" adımı, "Bunu bekliyor muydum?" sorusu, hediye kartı örneği. |
| B-03 üretim notu | "Görsel modelleri Türkçe yazıyı **çoğunlukla** bozar" diye kaynaksız bir sıklık iddiası yazıldı. Marka Beyni v1.1 kuralına aykırı. | "...bozabilir" olarak düzeltildi. |

### Telif / etik

| Kontrol | Sonuç |
|---|---|
| Örnek SMS ve e-posta adresleri kurgusal mı? | ✅ Tümü `.example` uzantılı |
| Gerçek kargo şirketi adı ya da logosu var mı? | ✅ Yok. Yalnızca "kargo şirketi" deniyor. |
| B-05 hikâyesi kurgusal olarak etiketlendi mi? | ✅ "[Kurgusal senaryo]" |
| Görsel promptlarında isim bazlı stil taklidi var mı? | ✅ Yok. Yalnızca marka stil bloğu kullanılıyor. |
| Video müziği | ✅ Müzik kullanılmadı; telif riski yok. Videoda yalnızca TTS dış ses var, Flow kliplerinin kendi sesleri kapatıldı. |
| Seslendirme sesi | ✅ ElevenLabs ses kütüphanesinden hazır ses; klonlama yok. |
| AI ile üretilmiş görsellerde gerçek kişi yüzü var mı? | ✅ Yok. 4 görselde de insan figürü yok (v3 stil bloğunda "people, faces" yasak). |

---

## Görsel kontrolü: G1 · G2 · G3 · Ses kapağı (v3, düz vektör)

| Kural (stil bloğu v3) | G1 | G2 | G3 | Ses kapağı |
|---|---|---|---|---|
| Lacivert zemin (#0F1B2D) | ✅ | ✅ | ✅ | ✅ |
| Tek amber vurgu, fener tek ışık kaynağı | ✅ | ✅ | ✅ | ✅ (ses dalgası) |
| Düz vektör: 3D, kil ya da doku yok | ✅ | ✅ | ✅ | ✅ (çizgi ikon) |
| Tek odak noktası, bol boşluk | ✅ | ✅ Telefonun alt yarısı boş | ✅ | ✅ |
| Yazı, harf, sahte metin yok | ✅ Satırlar boş gri çizgi | ✅ Balon boş çizgi | ✅ Buton boş | ✅ |
| Gerçek marka, logo yok | ✅ | ✅ Telefonda marka yok | ✅ | ✅ |
| İnsan ya da yüz yok | ✅ | ✅ | ✅ | ✅ |
| Klişe yok (hacker, kafatası, alarm) | ✅ | ✅ | ✅ | ✅ |
| Oran | ✅ 4:5 | ✅ 4:5 | ✅ 4:5 | ✅ 1:1 |
| **Yazısız bakıldığında konu anlaşılıyor mu?** | ✅ Gelen kutusunda kancalı e-posta | ✅ Linkten sarkan kanca | ✅ Hediyenin içinde olta | ✅ "Bekçi'nin sesi" |

> **v1 → v3:** İlk kontrol tablosunda "konuyu anlatıyor mu?" satırı yoktu, bu yüzden kil stilindeki v1 görseller "her şey ✅" görünüyordu. Kullanıcı iki şey fark etti: görsellerin güvenlikle ilgisi anlaşılmıyordu ve kil stili kurumsal değildi. Kanca motifi eklendi, stil düz vektöre çevrildi. Dört görselin dördü de bu satırdan geçti.

**Küçük tutarsızlık:** G1'deki fener köşeli bir ikon; G2, G3 ve ses kapağındaki fener ise yuvarlak gaz lambası biçiminde. Fener markanın tekrar eden simgesi olduğu için idealde hep aynı olmalı. Kabul edilebilir bir fark. Çözüm önerisi: Canva'da Bekçi logosundaki fener (`Marka-Kimligi-Karti.html`) dört görselde de aynı ikon olarak kullanılabilir. Sunumda "sonraki adım" olarak not edilebilir.

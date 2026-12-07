---
id: B-03
kanal: Instagram (karusel, 5 slayt, 4:5)
yayin: 9 Aralık 2026 Çarşamba, 12:30
sutun: Oltayı Tanı
persona: Çalışanlar
funnel: İlgi
teslim: Sosyal medya #2 · Görsel #2 (G2)
durum: v2 · hakem v1 (3.8, yayına hazır değil) sonrası düzeltildi
---

# B-03 · Instagram Karusel: "Bu SMS'te kaç tuzak var?"

## Slayt metinleri (Canva'da yazılacak)

| Slayt | Zemin | Metin (en fazla 15 kelime) |
|---|---|---|
| **1 · Kanca** | G2 görseli | **Bu kargo SMS'inde 3 tuzak var.** Kaçını bulabilirsiniz? |
| **2 · Örnek** | Kireç beyazı zemin + telefon mockup'ı, içinde aşağıdaki SMS | Önce siz bakın, sonra kaydırın. |
| **3 · Tuzak 1** | Lacivert zemin, gönderen ve linkin altı amber çizgili | **1. tuzak:** Gönderen yalnızca "KARGO", link de tanıdık bir adrese çıkmıyor. Dokunmayın. |
| **4 · Tuzak 2-3** | Lacivert zemin | **2. tuzak:** "24 saat" diyerek acele ettiriyor. **3. tuzak:** Beklemediğiniz bir kargo mesajı. |
| **5 · Kapanış** | Amber zemin + logo | **Bugün yapabileceğiniz tek şey:** Kargonuzu linkten değil, şirketin kendi uygulamasından kontrol edin. |

### Slayt 2'deki örnek SMS (uydurma)

> **Gönderen:** KARGO
> Gönderiniz adres eksikliği nedeniyle bekletiliyor. 24 saat içinde güncellemezseniz iade edilecektir: `kargo-teslimat-merkezi.example/a7x`

## Açıklama metni (kopyala-yapıştır)

<!-- METIN -->
Kargo mesajları artık günlük hayatın bir parçası. Bu yüzden oltalama (phishing) mesajları da kargo kılığına girebiliyor. 🎣

Bu örnekteki 3 tuzağı ilk bakışta fark ettiniz mi? Fark etmediyseniz sorun değil. Önemli olan, bir dahaki sefere bir dakika durmak.

Kısa kural: Kargonuzu mesajdaki linkten değil, kargo şirketinin uygulamasından ya da adresini kendiniz yazarak sitesinden kontrol edin.

Kaydedin, ekibinize gönderin. İşaretlerin tamamı profildeki linkte.

#oltalama #siberguvenlik #kargo
<!-- /METIN -->

---

## Görsel G2 · Promptu v3 (kullanılan · `gorsel-2.jpg`)

```text
Flat vector illustration of a smartphone standing upright in the center. On its screen there is a single message bubble with blank grey lines instead of text and a small link chip; a fishing hook icon hangs from the link chip. A minimal amber lantern icon beside the phone casts a clean flat light beam onto the hook. Aspect ratio 4:5.

Style: clean flat vector illustration, modern corporate B2B SaaS look, geometric shapes, crisp edges, consistent thin line work, very subtle gradients, no 3D, no clay, no texture. Strict color palette: deep navy background (#0F1B2D), slightly lighter navy UI panels (#16263D), amber accent (#F5A524), off-white details (#F7F4EE). Single focal point, generous negative space, calm and trustworthy mood.
Avoid: any text, letters or numbers, logos, real brand marks, people, faces, hooded hackers, skulls, matrix code, red alarms, cracked screens, 3D render, clay, photorealism, cartoon characters.
```
> **Sonuç:** Kanca doğrudan linkten sarkıyor. Görsel, karuselin mesajını ("tehlike linkte") yazısız veriyor. Telefonun alt yarısı boş; slayt 1'deki başlık buraya yerleştirilebilir.
>
> **Önceki sürümler:** v1 kil stilinde masada telefon (kanca çok küçüktü) → v3 düz vektör.

## Üretim notları
- **Yapay zekaya görselin içine yazı yazdırmayın.** Görsel modelleri görselin içindeki yazıyı, özellikle Türkçe karakterleri, bozabilir. Tüm metinler Canva'da eklenir. (Bu kararı AI Kullanım Raporu'na not edin.)
- Slayt 2'deki telefon için Canva'nın hazır telefon mockup'larını kullanın; SMS'i Roboto Mono yazı tipiyle yazın.
- Renkler: başlıklar Kireç Beyazı `#F7F4EE`, vurgular Fener Amberi `#F5A524`. Mercan `#E8574B` yalnızca tuzakların altını çizmek için kullanılır.
- G2'nin 9:16 uyarlaması B-06 story anketinde kullanılacak.

# Hakem Sonuçları: AI Çıktı Kontrol Katmanı

> **Yöntem:** Her metin, `03-Marka-Beyni-Promptlari.md` dosyasının **C** bölümündeki hakem promptuyla denetlendi. Her tur için **yeni ve bağımsız bir yapay zeka ajanı** kullanıldı. Ajan yalnızca iki dosyayı okudu: Marka Sesi Rehberi ve denetlenen içerik. Kontrol listesini, raporları ve önceki hakem kararlarını görmedi. Metni üreten model, kendi yazdığını puanlamadı.
>
> **Eşik:** Ortalama ≥ 4.0 ve yüksek riskli doğrulanmamış iddia yoksa "yayına hazır".

## Özet tablo

| ID | İçerik | 1. tur | 2. tur | 3. tur | Sonuç |
|---|---|---|---|---|---|
| B-01 | LinkedIn: hafta açılışı | 4.2 ✅ | 4.0 ✅ | — | Yayına hazır |
| B-02 | Blog: 7 işaret | 4.0 ❌ | 3.8 ❌ | **4.2 ✅** | Yayına hazır |
| B-03 | Instagram karusel | 3.8 ❌ | **4.6 ✅** | — | Yayına hazır |
| B-04 | Video dış sesi | 4.2 ⚠️ | — | — | Bilinen sorun olarak belgelendi (aşağıya bakın) |
| B-05 | LinkedIn: hikâye | 3.8 ❌ | **4.2 ✅** | — | Yayına hazır |
| B-07 | Sesli not | 3.4 ❌ | 4.0 ❌ | **4.2 ✅** | Yayına hazır; ses yeni metinle üretildi |

## Hakemlerin yakaladığı en önemli sorunlar

| İçerik | Sorun | Neden önemli? | Ne yapıldı? |
|---|---|---|---|
| B-02 | **İki kaynaksız sıklık ifadesi:** "Çoğu oltanın onu ele veren işaretleri vardır" ve "risk genellikle daha düşüktür" | Projede 4 kez yakalanan hata türü, bu sefer insan kontrolünden ve otomatik kelime taramasından da kaçmıştı (tarama yalnızca türetilmiş metinlere uygulanıyordu). | Niteliksel ifadelere çevrildi. "Risk sıfır değil" vurgusu eklendi. |
| B-02 | **Ters yönlü kontrol listesi:** "Gönderen adresi gerçek mi?" sorusuna "evet" demek güvenli anlamına geliyordu, ama metin "tek bir evet, durmak için yeterli" diyordu. | Okuru yanlış yönlendiren mantık hatası. İnsan okumasında fark edilmemişti. | 7 sorunun hepsi "evet = uyarı" yönünde yeniden yazıldı. |
| B-03 | **Slayt ile örnek tutarsız:** Slayt "link, kargo şirketinin adresi değil" diyordu, ama örnek SMS'te hiçbir şirket adı yoktu. Slayt 5 "yalnızca uygulamadan" derken açıklama "uygulama ya da site" diyordu. | Öğretici içerikte çelişki güveni zedeler. | Tuzak 1 "gönderen belirsiz + tanıdık olmayan link" oldu, kapanış ile açıklama eşitlendi. |
| B-05 | **"Tek şey" vaadinden sonra ikinci çağrı.** Müdürün mesajı "e-postayı açmayın" diyordu; asıl risk açmak değil, tıklamak. | Marka sözü ("tek somut adım") ve teknik doğruluk. | Adım ve ürün çağrısı ayrıldı; "butona tıklamayın" olarak düzeltildi. |
| B-04 | **"Linke dokunmadan önce basılı tutun":** Basılı tutmak da bir dokunuş; talimat çelişkili okunabiliyor. | Güvenlik talimatında belirsizlik doğrudan risk. | **Bilinen sorun.** Ses, video ve altyazı üretildiği için bu sürümde değiştirilmedi. Bir sonraki üretim için düzeltilmiş cümle: "Linke dokunmayın... önce üzerine basılı tutun ve açılan adrese bakın." |
| B-07 | **"Tek alışkanlık" ile "üç ders" çelişkisi**; "yedi işaret bültende" atfı belirsiz; kapanışta somut adım yok. | Dinleyici geri dönüp bakamaz; sesli içerikte netlik daha kritik. | 3 turda düzeltildi. 2. tur yeni bir çelişki yakaladı: Not "tıklamadan önce durun" derken kapanış adımı "mesajı açın" diyordu. Ses yeni metinle yeniden üretildi (`b07-ses.mp3`, 57 sn). |

## Öğrenilenler

1. **Bağımsız hakem işe yarıyor.** Üreten model ve insan kontrolü, blogdaki iki sıklık ifadesini ve ters yönlü kontrol listesini kaçırdı; ilk hakem yakaladı.
2. **Hakemler arasında değişkenlik var.** Aynı blogun düzeltilmiş hâli 2. turda 3.8 aldı (1. turdan düşük), çünkü yeni hakem farklı cümlelere takıldı. B-01'in düzeltilmiş hâli de 4.2'den 4.0'a indi. **Ders:** Tek bir puan mutlak doğru değildir. Hakem kararı, bulunan sorunların listesi olarak değerlidir, puan ise bir işarettir.
3. **Hakemin her önerisi uygulanmadı.** Örneğin B-02'deki "Bekçi kurgusal bir markadır" notunu çıkarma önerisi reddedildi, çünkü bu not sorumlu kullanım gereği bilerek konuldu. Son karar insanda.
4. **Hakem de hata yapabiliyor.** B-07'nin 3. tur hakemi metni "yaklaşık 165 kelime" saydı; Python sayımı 130 kelime. Ayrıca 4.2 puan ve yüksek riskli iddia olmamasına rağmen kendi koyduğumuz eşiği aşıp "yayına hazır değil" dedi. Karar eşiğe göre insan tarafından verildi, kalan sade dil önerileri son rötuş olarak uygulandı. **Turlar burada durduruldu:** Her yeni hakem birkaç yeni küçük öneri getiriyor; eşik geçildikten sonra sonsuz döngüye girmemek bilinçli bir karar.
5. **Hakeme bağlam vermek gerekiyor.** İlk turda hakem "ücretsiz test" vaadini doğrulanmamış iddia saydı; bu, markanın tanımlı ürün teklifi. 2. turdan itibaren promptun "Bilgi" satırına eklendi.

## Ham çıktılar

- `B-03-v1.json`: Örnek olarak bir hakemin tam JSON çıktısı (1. tur).
- Diğer turların tam çıktıları bu çalışma oturumunda alındı; özetleri yukarıdaki tablolarda.

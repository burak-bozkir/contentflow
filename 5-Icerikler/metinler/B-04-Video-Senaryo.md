---
id: B-04
kanal: Instagram Reels + YouTube Shorts (dikey 9:16)
yayin: 10 Aralık 2026 Perşembe, 19:00
sutun: Bekçi'nin Notu
persona: Emre
funnel: Farkındalık
sure: 15-20 saniye
teslim: Video #1 (dış ses TTS ile, B-07 ile aynı ses)
durum: Üretildi (Google Flow + Canva, 20 sn, video-icerik.mp4) · hakem 4.2 ⚠️ · bilinen sorun belgelendi
---

# B-04 · Video: "Tıklamadan önce bir dakika"

## Senaryo

| Süre | Görüntü | Ekrandaki yazı (Canva/editörde) | Dış ses (TTS) |
|---|---|---|---|
| **0-4 sn** | **Sahne 1:** G1 görseli canlanıyor; fener ışığı gelen kutusunda kancalı e-postayı aydınlatıyor | Kargonuz yolda mı? | Kargonuz yolda mı... yoksa bir olta mı? |
| **4-15 sn** | **Sahne 2:** G2 görseli; kamera olta kancalı mesaj balonuna yavaşça yaklaşıyor | Linke basılı tutun. Adrese bakın. | Mesajdaki linke dokunmadan önce basılı tutun... ve açılan adrese bakın. Adres, kargo şirketinin bildiğiniz adresi değilse dokunmayın. Kargonuzu şirketin kendi uygulamasından kontrol edin. Bir dakikanızı alır. |
| **15-20 sn** | **Sahne 3:** Lacivert zemin, fener ışığı sakin bir haleye dönüşüyor + Bekçi logosu | Siz işinize bakın. Bekçi nöbette. | Tıklamadan önce bir dakika... Siz işinize bakın... Bekçi nöbette. |

> **⚠️ Bilinen sorun (hakem kontrolü, puan 4.2):** "Mesajdaki linke dokunmadan önce basılı tutun" cümlesi çelişkili okunabilir, çünkü basılı tutmak da bir dokunuştur. Ses ve video bu metinle üretildiği için bu sürümde değiştirilmedi. Bir sonraki üretimde şu cümle kullanılmalı: **"Linke dokunmayın... önce üzerine basılı tutun ve açılan adrese bakın."**

## Dış ses metni (TTS aracına tek parça yapıştırın)

<!-- METIN -->
Kargonuz yolda mı... yoksa bir olta mı?

Mesajdaki linke dokunmadan önce basılı tutun... ve açılan adrese bakın. Adres, kargo şirketinin bildiğiniz adresi değilse dokunmayın. Kargonuzu şirketin kendi uygulamasından kontrol edin. Bir dakikanızı alır.

Tıklamadan önce bir dakika... Siz işinize bakın... Bekçi nöbette.
<!-- /METIN -->

---

## Düşük bütçe üretim planı (seçilen yol)

Üç sahne de Google Flow'da 8 saniyelik klipler olarak üretilir; Canva'da kırpılıp birleştirilir.

**Hazırlık · 9:16'ya genişletme:** Görsellerin zemini düz lacivert (#0F1B2D) olduğu için Canva'da 1080x1920 bir sayfa açıp zemini aynı renge boyamak ve görseli ortaya koymak yeterli. Yapay zekayla genişletmeye gerek yok.

**Araç: Google Flow** · Mod: Frames to Video (görselden videoya) · Oran: 9:16 dikey · Klip başına 8 sn · Girdi görselleri `5-Icerikler/video/uretim/` klasöründe.
Flow'da ayrı bir negatif prompt alanı olmadığı için "istemediklerimiz" promptun sonuna yazıldı. Flow klibe ses de ekleyebilir; promptta "Silent" yazıyor, yine de Canva'da klibin sesini kapatın.

**Sahne 1 · `sahne-1-G1-9x16.jpg`** (8 sn üretilir, ~4 sn kullanılır)
```text
Flat 2D motion graphics animation based on this image. The amber light beam from the lantern icon gently pulses brighter, and the highlighted inbox row with the fishing hook glows a little stronger; the hook icon softly swings once. Everything else stays perfectly still. Static camera, no zoom. Keep the flat vector style, shapes and colors exactly as in the image. No 3D, no particles, no extra light sources, no new objects, no text, no people. Silent, no music, no voice.
```

**Sahne 2 · `sahne-2-G2-9x16.jpg`** (8 sn üretilir, Canva'da 0.75x hızla ~11 sn)
```text
Flat 2D motion graphics animation based on this image. A very slow, smooth camera push-in toward the message bubble and the link with the fishing hook. The amber light beam from the lantern stays steady on the hook, and the hook gently sways once. Nothing else moves. Keep the flat vector style, shapes and colors exactly as in the image. No 3D, no particles, no extra light sources, no new objects, no text, no people. Silent, no music, no voice.
```

**Sahne 3 · `sahne-3-kapanis-9x16.png`** (8 sn üretilir, ~5 sn kullanılır)
```text
Flat 2D motion graphics animation based on this image. The soft amber glow behind the lantern logo slowly breathes, gently brightening and fading once. The lantern, the word and the slogan stay perfectly still and unchanged. Static camera, no zoom. Keep the colors exactly as in the image. No 3D, no particles, no new objects, no people. Silent, no music, no voice.
```
> **Sahne 3 riski:** Video modelleri görseldeki yazıyı bozabilir ("Bekçi" harfleri kayabilir). Bozulursa bu sahneyi Canva'da yapın: kapanış görseli + "Yavaş belirme" animasyonu. Yazı içeren sahnede yapay zeka videosu yerine Canva daha güvenli.

**Canva'da birleştirme:** 3 klip arka arkaya · klip sesleri kapalı · TTS dış sesi altta · ekran yazıları: Sahne 1'de "Kargonuz yolda mı?", Sahne 2'de "Linke basılı tutun. Adrese bakın." (telefonun altındaki boşluğa).

### Video prompt dersleri (önceki denemelerden)
- **v1:** "subtle dust particles" ifadesi kıvrımlı, parlak bir "iplik" artefaktına ve ikinci bir ışık hüzmesine dönüştü. Çıktı 9:16 yerine 16:9 geldi.
- **v2:** Hareket yalnızca fener ışığıyla sınırlandı. Oran, prompttan değil aracın ayarından seçildi.
- **v3:** Görsel stil düz vektöre geçince prompta "Flat 2D motion graphics" eklendi; negatif prompta "3D, clay, realistic" yazıldı. Böylece model görseli 3D'ye çevirmiyor.

## Üretim süreleri

| Parça | Klasördeki klip (`5-Icerikler/video/uretim/`) | Videoda kullanılan süre |
|---|---|---|
| Sahne 1 (G1, Google Flow) | `video-1.mp4` · 5 sn | ~4 sn (0-4) |
| Sahne 2 (G2, Google Flow) | `video-2.mp4` · 8 sn | ~11 sn (4-15); Canva'da yavaşlatıldı |
| Sahne 3 (kapanış kartı, Google Flow) | `video-3.mp4` · 5 sn | ~5 sn (15-20) |
| **Toplam** | | **20,8 sn** (`video-icerik.mp4`, dış sesin süresine göre) |

> **Sıra:** Önce TTS dış sesini üretin, süresine bakın, sonra klipleri sese göre ayarlayın. Ses 20 saniyeyi geçerse önce `...` duraklamalarını kısaltın.

## Altyazı parçaları (Canva'da elle eklemek için)

Her satır ayrı bir metin kutusu olur ve sesle aynı anda görünür. Satırlar en fazla 6-7 kelimedir; telefonda tek bakışta okunur.

| Sahne | Altyazı |
|---|---|
| 1 | Kargonuz yolda mı... |
| 1 | yoksa bir olta mı? |
| 2 | Mesajdaki linke dokunmadan önce |
| 2 | basılı tutun ve açılan adrese bakın. |
| 2 | Adres, kargo şirketinin bildiğiniz |
| 2 | adresi değilse dokunmayın. |
| 2 | Kargonuzu şirketin kendi uygulamasından |
| 2 | kontrol edin. Bir dakikanızı alır. |
| 3 | Tıklamadan önce bir dakika. |

> Sahne 3'teki "Siz işinize bakın. Bekçi nöbette." altyazı olarak eklenmez; kapanış görselinde zaten yazıyor. Altyazı kullanılırsa ayrı ekran başlıklarına ("Kargonuz yolda mı?" vb.) gerek kalmaz; ekran sade kalır.
>
> **Stil:** Poppins SemiBold, ~52 px, Kireç Beyazı `#F7F4EE`. Konum: ekranın alt üçte birlik bölümü, ama en alttaki ~300 px'in üstünde (Reels'te o bölgeyi uygulamanın butonları kapatır).

## Kurgu notları
- **Ses:** B-07 seslendirmesiyle **aynı TTS sesi ve aynı ayarlar** kullanıldı: ElevenLabs, Mustafa Silici (hız ~0.95x). Ayrıntı: `AI-Kullanim-Raporu.md` → "Ses Kimliği Kaydı".
- **Müzik:** Kullanılmadı. Videoda yalnızca dış ses var; Flow kliplerinin kendi sesleri kapatıldı. Telif riski yok.
- **Yazılar:** Poppins SemiBold, Kireç Beyazı. Altyazılar dış sesle eşleşsin; Reels'in büyük kısmı sessiz izlenebilir.
- **Uzunluk:** Dış ses 15-20 saniyeyi aşarsa önce duraklamaları (`...`) kısaltın, metni değil.

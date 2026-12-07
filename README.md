# ContentFlow · Bekçi

> *Siz işinize bakın. Bekçi nöbette.*

Yapay Zeka ile İçerik Üretimi stajı final projesi. **Bekçi**, 10-100 çalışanlı KOBİ'lere siber güvenliği korkuyla değil alışkanlıkla öğreten kurgusal bir SaaS markası. Bu projede Bekçi için marka stratejisi kuruldu ve yapay zeka araçlarıyla bir haftalık içerik seti üretildi. Setin tamamı tek bir "Marka Beyni" sistem promptundan ve tek bir kaynak içerikten (blog) türetildi.

**Sonuç:** Bir haftalık içerik seti, tahmini **~37,5 saatten ~5 saate** indi (%86 daha az süre). Ayrıntı: [AI Kullanım Raporu](6-Kontrol-ve-Rapor/AI-Kullanim-Raporu.md)

**Sunum Linki:** https://canva.link/pqnhflt5h6rfad7 

Hazırlayan: Burak Bozkır

## Teslim Kalemleri

| Kalem | Dosya |
|---|---|
| Marka stratejisi dokümanı | [1-Strateji/Marka-Stratejisi-Dokumani.pdf](1-Strateji/Marka-Stratejisi-Dokumani.pdf) |
| Marka analizi ve rakipler | [1-Strateji/01-Marka-Analizi.md](1-Strateji/01-Marka-Analizi.md) |
| Marka sesi rehberi | [1-Strateji/02-Marka-Sesi-Rehberi.md](1-Strateji/02-Marka-Sesi-Rehberi.md) |
| Marka kimliği kartı ve logo | [2-Marka-Kimligi/](2-Marka-Kimligi/) |
| Marka Beyni promptları (CO-STAR, RTF, hakem, görsel stil bloğu) | [3-Promptlar/03-Marka-Beyni-Promptlari.md](3-Promptlar/03-Marka-Beyni-Promptlari.md) |
| Prompt kütüphanesi (sürüm geçmişiyle) | [3-Promptlar/Prompt-Kutuphanesi.md](3-Promptlar/Prompt-Kutuphanesi.md) |
| 7 günlük içerik takvimi (Excel) | [4-Icerik-Takvimi/Icerik-Takvimi-7-Gun.xlsx](4-Icerik-Takvimi/Icerik-Takvimi-7-Gun.xlsx) |
| Blog yazısı | [5-Icerikler/metinler/B-02-Blog.md](5-Icerikler/metinler/B-02-Blog.md) |
| 3 sosyal medya gönderisi | [B-01 LinkedIn](5-Icerikler/metinler/B-01-LinkedIn.md) · [B-03 Instagram karusel](5-Icerikler/metinler/B-03-Instagram-Karusel.md) · [B-05 LinkedIn hikâye](5-Icerikler/metinler/B-05-LinkedIn-Hikaye.md) |
| 3 görsel | [5-Icerikler/gorseller/](5-Icerikler/gorseller/) |
| 15-20 sn video | [5-Icerikler/video/video-icerik.mp4](5-Icerikler/video/video-icerik.mp4) · senaryo: [B-04](5-Icerikler/metinler/B-04-Video-Senaryo.md) |
| Seslendirme (TTS) | [5-Icerikler/ses/b07-ses.mp3](5-Icerikler/ses/b07-ses.mp3) · metin: [B-07](5-Icerikler/metinler/B-07-Seslendirme.md) |
| AI kullanım raporu | [6-Kontrol-ve-Rapor/AI-Kullanim-Raporu.md](6-Kontrol-ve-Rapor/AI-Kullanim-Raporu.md) |
| İçerik kontrol listesi (marka sesi, telif/etik, halüsinasyon) | [6-Kontrol-ve-Rapor/Kontrol-Listesi.md](6-Kontrol-ve-Rapor/Kontrol-Listesi.md) |
| Bağımsız hakem sonuçları | [6-Kontrol-ve-Rapor/hakem/](6-Kontrol-ve-Rapor/hakem/) |

Sunum Canva'da hazırlandı.

## Klasör Yapısı

```
1-Strateji/           Strateji dokümanı, marka analizi, marka sesi rehberi
2-Marka-Kimligi/      Kimlik kartı, fener logosu
3-Promptlar/          Marka Beyni promptları, prompt kütüphanesi
4-Icerik-Takvimi/     7 günlük Excel takvim
5-Icerikler/
   metinler/          B-01 … B-07 içerik metinleri
   gorseller/         G1, G2, G3 ve seslendirme kapağı
   video/             Son video ve dış sesi
      uretim/         Sahne görselleri ve ham klipler
   ses/               Sesli not
6-Kontrol-ve-Rapor/   AI kullanım raporu, kontrol listesi, hakem sonuçları
_arsiv/               Sunum hazırlık notları
```

## Kullanılan Araçlar

| Görev | Araç |
|---|---|
| Strateji, metinler, takvim, kontrol | Claude (+ Python ile kural kontrolü) |
| Görseller | Gemini |
| Video | Google Flow (görselden video) + Canva (kurgu) |
| Seslendirme | ElevenLabs |
| Sunum | Canva |

## Notlar

- Bekçi kurgusal bir markadır. Hikâyelerdeki firmalar ve kişiler kurgusaldır.
- Örnek sahte e-posta ve SMS adresleri `.example` uzantılıdır; gerçek kurumlarla ilgisi yoktur.
- Tüm içerikler yapay zeka araçlarıyla üretilmiş, insan ve bağımsız bir yapay zeka hakemi tarafından kontrol edilmiştir.
- Seslendirmede ses klonlama yapılmamış, müzik kullanılmamıştır.

# Hafta 24 · Öneri kalitesi, güvenlik ve OpsDesk demosu

[English](week-24-plan.en.md) · [Ay 6 planı ve ölçüm tablosu](../monthly-plans/month-06.md) · Önerilen dönem 28 Aralık 2026 – 3 Ocak 2027

**Haftanın çıktısı:** Aynı sürüm üzerinde yeniden çalıştırılabilen bir değerlendirme, yetki testleri ve insan onayını gösteren bir portföy demosu. Küçük örnekte on kritik talepten dokuzunu bulduğunu varsay ve kritik yakalama oranını hesapla. Ardından dokuz normal talebe de yanlışlıkla acil denmişse ürün deneyiminin nasıl değiştiğini anlat.

| Gün | Çalışma ve elde edilecek çıktı | Gün sonu sorusu |
| --- | --- | --- |
| Pzt | Veri setini 60 benzersiz sentetik vakaya tamamla. Beklenen etiketleri, özet olgularını, geliştirme/son kontrol ayrımını ve veri sürümünü sabitle. | Talebin beklenen önceliğini model çıktısını görmeden belirleyebilir misin? |
| Sal | Python ile doğruluk, kritik yakalama, geçerli çıktı oranı ve hata dökümünü hesapla. Promptfoo ile kayıtlı çıktılara şema ve alan kontrolleri ekle. Bilerek yanlış bir fixture ile CI’ın hatayı yakaladığını göster. | Sahte sağlayıcıyla geçen test hangi kalite sorusunu açık bırakır? |
| Çar | Kapsam dışı talep, üyelik kaybı, hassas veri içeren girdi, yanıltıcı talimat, araç sınırı ve aşırı uzun metin için beklenen güvenli davranışı test et. Denetim kaydında ham metin veya anahtar bulunmadığını kontrol et. | Bir model yanıltıcı talimata uysa bile hangi veri veya işlem erişilemez kalır? |
| Per | Bütçe ve çağrı sayısını belirleyip gerçek model değerlendirmesini çalıştır. Model/prompt/veri sürümü, zaman aşımı, tokenlar, ortalama/p95 süre ve talep başına maliyeti kaydet. Veri kümesini küçük tutmanın ölçüme etkisini yaz. | En yavaş taleplerde bekleme kuyrukta mı, sağlayıcıda mı oluştu? |
| Cum | Yanlış pozitifleri, kaçırılan kritik talepleri ve uydurulan özet ayrıntılarını elle incele. Tek bir prompt değişikliğini geliştirme örneklerinde dene, seçilen sürümü ayrılmış vakalarda ölç. Altında kalınan eşiği örnek ve payda ile raporla. | Hangi hatayı azaltmak için hangi ödünleşmeyi kabul edersin? |
| Cmt | Compose üzerinden analiz → sonuç → kabul ve ayrı bir ret göster. Anahtarsız demo yolunu belgele, gerçek model kullandığın kısmı etiketle. README’ye kurulum, kısa kayıt veya ekran görüntüsü, mimari ve gözlenen sınırları ekle. | Demonu izleyen biri hangi sonucu kendi bilgisayarında tekrarlayabilir? |
| Paz | Altı mevcut CI kontrolünü ve eklenen AI kontrollerini ilgili commit üzerinde incele. Haftalık ve aylık raporu yaz. Bağımsız anlatımda bir başarısız örnek, bir yetki kararı ve bir maliyet hesabını açıkla. DocuMind’a taşınabilecek değerlendirme yöntemini kaydet. | Bu sürüm için hangi portföy cümlesini ölçümlerinle savunabilirsin? |

**Not ve teslim.** Önerilen dal `feature/week-24-ai-evaluation`. Örnek commit: `week-24: evaluate ticket assistance quality and isolation`. Rapor; ölçülen değerleri, başarısız veya çalıştırılamayan kontrolleri ve bir sonraki deneyin gerekçesini içerir. Yerel demo ve hosted yayın için ayrı ortam ve tarih kaydı tutulur.

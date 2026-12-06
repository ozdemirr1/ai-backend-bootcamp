# Hafta 22 · Model çıktısından incelenebilir öneriye

[English](week-22-plan.en.md) · [Ay 6 planı](../monthly-plans/month-06.md) · Önerilen dönem 14–20 Aralık 2026

**Haftanın çıktısı:** İzinli alanlarla doğrulanan ve doğru organizasyonun talebine bağlı olarak saklanan bir öneri. Küçük örnekte iki cevap karşılaştır: biri geçersiz bir öncelik döndürsün, diğeri biçimsel olarak geçerli ama kaynakta dayanağı olmayan `urgent` önersin. İlkini şema testi, ikincisini etiketli vaka yakalamalı.

| Gün | Çalışma ve elde edilecek çıktı | Gün sonu sorusu |
| --- | --- | --- |
| Pzt | Özet, kategori, öncelik, kısa gerekçe ve insan incelemesi alanlarını tanımla. Ürün önceliklerini yeniden kullan. İlk kategori listesini ve belirsiz taleplerin nasıl etiketleneceğini örneklerle kaydet. | Modelin ürettiği bir güven yüzdesi hangi kararı tek başına veremez? |
| Sal | Pydantic şemasını Responses Structured Outputs ile bağla. Bilinmeyen alan, uzun metin ve geçersiz enum için test yaz. | Şema geçerken hangi içerik hatası kalabilir? |
| Çar | Model reddi, eksik yanıt, token sınırında kesilme ve doğrulama hatasını ayrı işle. Kullanıcıya yeniden deneme veya elle inceleme yolu göster. | Hangi yanıt PostgreSQL’e başarılı öneri olarak yazılabilir? |
| Per | Öneri tablosunu ve Alembic migration’ını tasarla. Talep ile organizasyonun aynı kapsama ait olmasını DB ilişkisinde de doğrula. Model, prompt sürümü, kullanım, süre ve inceleme alanlarını tanımla. | Başka bir organizasyonun talebi yanlışlıkla eşlenirse hangi katmanlar reddeder? |
| Cum | Senkron repository ve servisle bekleyen öneriyi kaydet ve kapsamlı sorguyla oku. Başarısız yazımda rollback, başka organizasyondan okuma ve asıl talebin değişmeden kalması için test yaz. | Öneri beklerken talebin mevcut önceliği neden korunur? |
| Cmt | Etiketli vakaları genişlet. İki prompt sürümünü aynı örneklerde karşılaştır. Son kontrol için ayırdığın vakaları geliştirme döngüsünün dışında tut. | Yeni sürüm hangi örneği iyileştirdi, hangisinde geriledi? |
| Paz | Bir geçerli öneriyi ve bir reddedilen çıktıyı göster. Şema kayması, rollback ve yetki sonuçlarını raporla. Gelecek haftanın iş durumlarını ve inceleme durumlarını ayrı çiz. | Önerinin hazır olmasıyla insanın onu kabul etmesi arasında ne değişir? |

**Not ve teslim.** Bir sayfada çıktı sözleşmesini ve `pending / accepted / rejected` geçişlerini açıkla. Önerilen dal `feature/week-22-ticket-suggestions`. Örnek commit: `week-22: persist validated ticket suggestions`. Korumalı PostgreSQL testinin ve şema kontrolünün sonuçları haftalık rapora girer. [Structured Outputs rehberi](https://developers.openai.com/api/docs/guides/structured-outputs)

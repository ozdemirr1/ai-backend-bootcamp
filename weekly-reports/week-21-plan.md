# Hafta 21 · Bir destek talebinden ilk özeti almak

[English](week-21-plan.en.md) · [Ay 6 planı](../monthly-plans/month-06.md) · Önerilen dönem 7–13 Aralık 2026

**Haftanın çıktısı:** Sentetik bir talebi özetleyen küçük bir servis ve sağlayıcı başarısız olduğunda ne olacağını gösteren testler. İlk örnek: “Girişten sonra sayfa boş kalıyor. İkinci denemede de aynı.” Önce kendi tek cümlelik özetini yaz. Ardından modelin eklememesi gereken bilgileri belirle. Bu talep tek başına sorunun nedenini veya kaç kullanıcının etkilendiğini söylemez.

| Gün | Çalışma ve elde edilecek çıktı | Gün sonu sorusu |
| --- | --- | --- |
| Pzt | Bir dil modelinin sıradaki tokenı nasıl tahmin ettiğini ve transformer’ın bağlamdan nasıl yararlandığını küçük örnekte incele. Token, bağlam penceresi ve uydurulan ayrıntı için birer örnek yaz. | “Veritabanı çöktü” ifadesini özetine eklemek için hangi kanıt eksik? |
| Sal | Geliştirici talimatını, talep metnini ve modele verilen bağlamı ayır. Aynı talebi kısa ve gereksiz ayrıntı içeren iki girdide karşılaştır. Modelin desteklediği ayarları ve çıktı token sınırını belirle. | Hangi alanı çıkardığında işe yarar bilgi kayboluyor? |
| Çar | OpsDesk servisinde dar bir sağlayıcı arayüzü tasarla. Önce sabit yanıt döndüren sahte sağlayıcıyı test et, sonra Python SDK ile Responses adaptörünü bağla. Anahtar ve model sunucu ortam ayarlarından gelsin. | Testte model sağlayıcısını nasıl değiştirirsin? |
| Per | Sentetik veriyle, bütçesi belirlenmiş tek bir gerçek çağrı hedefle. Önce veri azaltma, hassas alanları çıkarma, zaman aşımı, `store=false` ve sağlayıcıdaki veri saklama koşullarını incele. Kullanım bilgisi ve süreyi kaydet. | Hangi bilgi sağlayıcıya ve hangi bilgi loglara gidiyor? |
| Cum | Sahte sağlayıcıyla zaman aşımı, geçici servis hatası, kota ve yapılandırma hatasını üret. Her biri için kullanıcıya verilecek sonuç ile tekrar politikasını test et. SDK ve iş katmanındaki tekrarların çarpan etkisini hesapla. | Hangi hatada aynı isteği tekrar göndermek anlamsız? |
| Cmt | Normal, kritik ve belirsiz örnekler içeren ilk Türkçe/İngilizce vakaları hazırla. Beklenen olguları çıktıdan önce yaz. Python ile ilk kontrolü çalıştır, bir uydurma ayrıntıyı elle işaretle. | Biçimi doğru bir özet neden başarısız olabilir? |
| Paz | Anahtarsız testleri yeniden çalıştır. Gerçek çağrı yapıldıysa sonucunu haftalık raporda ayrı göster. Sağlayıcı sınırını çiz ve gelecek haftanın alan listesini taslaklaştır. | SDK değişirse hangi testlerin aynı kalmasını beklersin? |

**Not ve teslim.** Token, bağlam ve hata sınıfları için kısa bir konu notu yaz. Önerilen dal `feature/week-21-ai-provider`. Örnek commit: `week-21: isolate ticket summary provider`. Haftalık rapora sürüm, test komutu, ilk örnek ve gözlenen hatayı ekle. [Python SDK ile başlangıç](https://developers.openai.com/api/docs/quickstart) · [Veri saklama kontrolleri](https://developers.openai.com/api/docs/guides/your-data)

# Hafta 23 · Arka planda analiz, sınırlı araçlar ve insan onayı

[English](week-23-plan.en.md) · [Ay 6 planı](../monthly-plans/month-06.md) · Önerilen dönem 21–27 Aralık 2026

**Haftanın çıktısı:** Talep detayından başlatılan bir analiz, gerçek Celery worker üzerinden PostgreSQL’e ulaşır. Yetkili görevli sonucu inceler. Küçük örnek olarak modelin “izinli kategorileri getir” isteğini ele al. Fonksiyonu backend çalıştırır, sonucunu modele iletir ve döngüyü sınırlı sayıda adımda sonlandırır.

| Gün | Çalışma ve elde edilecek çıktı | Gün sonu sorusu |
| --- | --- | --- |
| Pzt | Analiz başlatma, durumu okuma ve kararı kaydetme sözleşmelerini tasarla. Aktif üyelik, rol, talep görünürlüğü, kullanıcı/organizasyon kotası ve istek kimliği denetimlerini belirle. İstek ile outbox kaydını birlikte yaz. | HTTP 202 döndüğünde hangi bilgi kalıcı olmalı? |
| Sal | Dispatcher ve Redis broker üzerinden yeni iş türünü gerçek worker’a ulaştır. Worker’a yalnızca iş kimliğini gönder. Yetkiyi yenile, dış çağrıyı transaction dışında yap ve geçerli sonucu kısa bir işlemde kaydet. | İş kuyruktayken üyelik kaldırılırsa hangi çağrı engellenir? |
| Çar | Aynı mesajı iki kez ve eşzamanlı teslim et. Süresi dolan iş, worker kesintisi, geçici hata ve belirsiz sağlayıcı sonucunu dene. Tamamlanmış iş için çağrı sayacını ve tek DB sonucunu doğrula. | Bir öneri satırı, sağlayıcının kaç kez ücret yazdığını gösterir mi? |
| Per | Responses function calling ile önce izinli kategorileri, sonra gerekirse mevcut talebin yorumlarını okuyan dar bir araç bağla. Araç adı ve argümanları doğrula. Organizasyon, kullanıcı ve talebi sunucu bağlamından al. Tur, yorum ve token sınırı koy. MCP’nin bu çağrıdan farkını kısaca açıkla. | Model geçerli biçimde izin verilmeyen bir araç isterse ne olur? |
| Cum | Kabul/ret yolunda güncel rolü ve talep durumunu denetle. Başlangıç önceliği değişmişse eski öneriyi çatışma olarak göster. Mevcut öncelik servisinin kendi commit’ini hesaba kat. Ortak kontrol ve yazma adımını tek transaction sahibinin altına alırken mevcut endpoint davranışını test et. | Karar kaydı yazılamazsa öncelik değişikliğine ne olmalı? |
| Cmt | React talep detayında analiz iste, bekleme/hata, mevcut ve önerilen öncelik, özet, kategori, gerekçe ve kabul/ret akışını göster. Organizasyon değişirken gelen eski yanıtı ve çift tıklamayı test et. | Kullanıcı başka organizasyona geçtiğinde önceki sonuç neden görünmemeli? |
| Paz | İki organizasyon ve iki farklı rolle yerel demo yap. Reddi, sonradan düşürülen rolü, kapalı talebi ve yarışan iki inceleme kararını test et. Ay sonu veri seti için gözlenen hata türlerini ekle. | İş kimliğinden son karara kadar hangi kayıtlarla ilerlersin? |

**Not ve teslim.** İş tekrarları ve insan onayı için kısa bir sıra diyagramı çiz. Önerilen dal `feature/week-23-ticket-ai-jobs`. Örnek commit: `week-23: review ticket suggestions with current permissions`. Gerçek worker + sahte sağlayıcı testi, ücretli sağlayıcı deneyi ve arayüz testi haftalık raporda ayrı yer alır. [Function calling rehberi](https://developers.openai.com/api/docs/guides/function-calling)

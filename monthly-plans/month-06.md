# Ay 6 · OpsDesk’te güvenilir AI önerileri

[English](month-06.en.md) · 6 Aralık 2026 tarihli çalışma planı · Haftalar 21–24

**Ay sonunda göstereceğin akış:** Bir destek görevlisi, erişebildiği bir talep için analiz ister. OpsDesk kısa bir özet, kategori, öncelik ve gerekçe üretir. Görevli öneriyi kaynak taleple karşılaştırır ve kabul ya da reddeder. Aynı örnekler üzerinde önerilerin doğruluğunu, süresini ve maliyetini açıklayabilirsin.

## Başlangıç noktası ve takvim

5. ayda PostgreSQL üzerinde organizasyon ve rol denetimleri, React talep ekranı, Redis broker, Celery worker, transactional outbox ve altı CI iş akışı doğrulandı. Bildirim simülasyonundan işin güvenilir teslimini, mevcut öncelik işleminden de kimin hangi talebi değiştirebildiğini öğreneceğiz. AI için ayrı bir iş türü ve ayrı bir öneri kaydı tasarlanacak. [Ay 5 kabulü](../monthly-reports/month-05.md) · [OpsDesk ürün durumu](https://github.com/ozdemirr1/opsdesk/blob/main/docs/project-status.md)

| Günlük plan | Önerilen tarihler | Haftanın sorusu | Haftayı kapatan gösterim |
| --- | --- | --- | --- |
| [21 · İlk model çağrısı](../weekly-reports/week-21-plan.md) | 7–13 Aralık 2026 | Model hangi veriyi almalı ve yanıt gelmezse ne olmalı? | Sentetik talepten özet, API anahtarı gerektirmeyen testler ve ilk etiketli örnekler |
| [22 · Doğrulanmış öneri](../weekly-reports/week-22-plan.md) | 14–20 Aralık | Uygulama hangi çıktıyı saklayabilir? | Pydantic doğrulaması, PostgreSQL’de bekleyen öneri ve hatalı yanıt testleri |
| [23 · Arka plan işi ve insan kararı](../weekly-reports/week-23-plan.md) | 21–27 Aralık | Model neyi okuyabilir, kim hangi değişikliği onaylayabilir? | Gerçek worker ile analiz, sınırlı araç çağrısı, React ekranında kabul/ret |
| [24 · Ölçüm ve portföy demosu](../weekly-reports/week-24-plan.md) | 28 Aralık 2026 – 3 Ocak 2027 | Bu sürümü hangi ölçümlere dayanarak gösterebilirsin? | 60 sentetik vaka, güvenlik testleri, ölçüm raporu ve yeniden çalıştırılabilir demo |

7 Aralık başlangıcı bir takvim önerisidir. Okul dönemi için önceki plandaki haftalık 14–16 saati başlangıç varsayımı olarak kullan. Özellikle 23. haftada worker, yetki ve arayüz entegrasyonu aynı haftaya düşüyor. Çarşamba günü kalan işi yeniden tahmin et. Gerekirse kabul ve demo tarihini kaydır. Her oturumda önce kavram ve küçük bir örnek, ardından senin uygulaman, bir hata deneyi ve gün sonu sorusu var. Haftalık rapora çalıştırdığın testleri, gözlediğin sonucu ve açıklayabildiğin kararı yaz.

## Üründe bir önerinin yaşamı

1. **İstek.** İlk sürüm için önerilen erişim kapsamı, mevcut öncelik işlemini kullanabilen aktif agent, admin ve owner rolleridir. FastAPI güncel organizasyonu, üyeliği, talebi ve kotayı denetler. İstek kimliğiyle analiz kaydını ve gönderim niyetini aynı transaction içinde oluşturur. İstemciye iş kimliği ve HTTP 202 döner.
2. **Çalıştırma.** Dispatcher işi broker’a gönderir. Worker kimlikten kaydı yükler ve çağrıdan önce güncel erişimi yeniden denetler. Yalnızca gereken, hassas alanlardan arındırılmış talep verisini yollar. Ağ çağrısı sırasında SQLAlchemy transaction’ı veya satır kilidi açık tutulmaz. İş durumu ve sonuç PostgreSQL’den okunur.
3. **Öneri.** Şema alanları kısa özet, izinli kategori, öncelik, kaynak metne dayalı kısa gerekçe ve `needs_human_review` işaretidir. Öncelikler OpsDesk’teki `low / medium / high / urgent` değerleridir. Kategoriler için küçük ve sürümlü bir liste hazırlanır. Belirsiz durumda inceleme işareti kullanılır. Bütün öneriler kullanıcı kararını bekler.
4. **Karar.** React ekranında mevcut öncelik ve önerilen öncelik birlikte gösterilir. Kabul sırasında backend rolü, talebin durumunu ve önerinin hâlâ geçerli olduğunu kontrol eder. Öneri kararı ve öncelik yazımı aynı transaction’da tamamlanır. Ret işleminde yalnızca inceleme kaydı güncellenir. Özet ve kategori bu sürümde öneri kaydında kalır.
5. **İzleme.** Analiz işi için sırada, çalışıyor, tamamlandı ve başarısız durumları kullanılır. Önerinin inceleme durumu ayrı tutulur. Kayıtta organizasyon, talep, iş kimliği, model, prompt sürümü, token kullanımı, süre, inceleyen kişi ve zaman bulunur. Loglara tanılama için kimlikler, süre ve sonuç kodu yazılır. API anahtarı, JWT, ham talep ve yorum metni loglardan ve CI çıktılarından uzak tutulur.

**Tekrar teslim ve maliyet.** Aynı analiz isteğinin tekrarını sunucuda tanı ve tamamlanmış iş için yeniden modele gitme. Eşzamanlı worker’lar için işi atomik olarak sahiplen ve iş başına tek kalıcı öneriyi veritabanında güvenceye al. Sağlayıcı yanıt verdikten sonra worker kayıt yazamadan durursa çağrı ücretlendirilmiş olabilir. Bu belirsiz durumu görünür kıl, otomatik tekrarları sınırla ve maliyet raporunda eksik kullanım bilgisini belirt.

## Kaliteyi nasıl ölçeceğiz?

İlk haftada veri setinin küçük bir sürümünü hazırla. Her vakaya kimlik, dil, ana senaryo, beklenen öncelik/kategori ve özette korunması gereken olguları ekle. Belirsiz vakalarda beklenen insan incelemesini belirt. Son hafta **60 ayrı sentetik talebe** ulaş. Ana grupları 20 normal, 10 kritik, 10 belirsiz/eksik, 5 uzun, 10 yanıltıcı talimat içeren ve 5 Türkçe/İngilizce dil vakası olarak say. Dil etiketini diğer gruplarda da kullan. Ayar yaparken kullandığın örneklerle son kontrol için ayırdığın örneklerin sonuçlarını ayrı raporla.

| Ölçüm | Başlangıç hedefi ve raporlama biçimi |
| --- | --- |
| Şema ve çıktı alınabilmesi | Saklanan önerilerin %100’ü geçerli olmalı. Ayrıca kaç isteğin geçerli öneri ürettiğini, kaçının reddedildiğini, eksik kaldığını veya hata verdiğini toplam istek sayısıyla raporla. |
| Öncelik ve kategori doğruluğu | Her alan için ayrı ayrı ≥ %85 hedefle. Payda, ilgili alan için önceden etiketlenen tüm vakalardır. Eksik yanıtları hata olarak say. Yanlış sınıflanan örnekleri göster. |
| Kritik talepleri bulma | Çalıştırmadan önce kritik etiketinin `urgent` karşılığını tanımla. On kritik vakanın en az dokuzunu doğru bulmayı hedefle. Kaç normal vakaya yanlışlıkla acil dendiğini de yaz. |
| Özet ve insan incelemesi | Türkçe ve İngilizce örneklerde kaynak olguların korunmasını, uydurulan ayrıntıları ve belirsiz taleplerin incelemeye yönlendirilmesini elle değerlendir. Bir doğru, bir hatalı örneği açıklayabil. |
| Yetki ve kaynak tüketimi | Testlerde sıfır yetkisiz veri okuma/yazma hedefle. Kapsam dışı isteklerde araç ve sağlayıcı çağrı sayaçlarını da kontrol et. İstek, token, araç çağrısı ve tekrar limitlerini dene. |
| Süre ve maliyet | Model çağrısı ve kuyruk dâhil uçtan uca süre için ortalama ve p95 ver. Token tüketimi ile tarihli model tarifesinden talep başına tahmini maliyeti hesapla. Deneme sayısı, yeniden denemeler ve ölçülemeyen çağrıları belirt. |

Python betiği metrikleri hesaplar. Promptfoo, sürümlenmiş vakalarda beklenen alanları ve kuralları kontrol eder. PR kontrolleri sahte sağlayıcı ve sentetik kayıtlarla anahtarsız çalışır. Model kalitesi ve gerçek gecikme için ayrı, bütçesi belirlenmiş bir Responses API koşusu gerekir. Bu koşu yapılamazsa gerçek ölçümler açık kalır. [OpenAI değerlendirme rehberi](https://developers.openai.com/api/docs/guides/evaluation-best-practices) · [Promptfoo doğrulama kuralları](https://www.promptfoo.dev/docs/configuration/expected-outputs/)

## Ay sonu kabulü

- [ ] Temiz yerel Compose ortamında yetkili kullanıcı sentetik bir talep için analiz ister, sonucu görür ve karar verir. Aynı karar iki kez gönderildiğinde tek değişiklik oluşur.
- [ ] Başka organizasyon, gizli talep, rol kaybı, kapatılmış talep ve geç gelen ekran yanıtı senaryoları gerçek erişim kurallarıyla sınanır. Talebe gömülü yanıltıcı metin araçların okuma veya yazma kapsamını genişletemez.
- [ ] Sağlayıcı hatası, zaman aşımı, geçersiz çıktı, yinelenen teslim ve worker kesintisinin kullanıcıya yansıması gösterilir. Veritabanında temizleme yapan testler yalnızca korumalı `opsdesk_product_test` üzerinde çalışır.
- [ ] Backend, frontend, Docker, PostgreSQL, Redis ve worker kontrolleri korunur. AI sözleşmesi ve Promptfoo kontrolleri ilgili PR akışına eklenir. Sonuçlar çalıştıkları commit ve ortamla kaydedilir.
- [ ] README kurulum ve demo adımlarını, haftalık raporlar öğrenme kanıtlarını, aylık rapor model/prompt/veri sürümlerini ve hedeflere göre ölçülen sonuçları içerir. Furkan bir hatalı öneriyi, bir reddedilen erişimi ve bir maliyet kararını kendi sözleriyle açıklar.

Portföy çıktısı için yerel demo veya bu akışın kısa kaydı hazırlanır. Canlı yayına ayrıca karar verilirse erişilebilirlik, hosted yedekten geri dönüş, worker ve dispatcher zamanlaması doğrulanır. Son kayıt 6 Aralık’ta ana sayfa ve readiness için HTTP 404’tür. MCP’nin işlevini doğrudan tool calling sonrasında kısaca karşılaştıracağız. MCP entegrasyonu ve DocuMind’ın RAG/pgvector çalışmaları sonraki ayların kapsamındadır.

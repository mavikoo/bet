# Live Bet

Sarp'ın bahse uygun gördüğü maçları **sinyal** olarak paylaştığı, sinyal verilen maçların canlı skorunu gösteren mobil öncelikli web sitesi (PWA). Telefonda ana ekrana eklenince uygulama gibi açılır ve bildirim alır.

> Site yalnızca yorum ve bilgi sunar. Bahis oynatmaz, para yatırılmaz, bahis sitesine yönlendirme yapılmaz. 18+

## Neler var

- **İki sekme:** `Canlı` ve `Sinyal`.
  - **Canlı:** yalnızca Sarp'ın sinyal gönderdiği maçlar. Lig, takımlar, canlı skor ve dakika (başlamadıysa başlama saati), sinyal ve kısa not. Sayfa açıkken 30 sn'de bir yenilenir, gol olunca skor kısa bir "karalama" animasyonuyla oynar.
  - **Sinyal:** gönderilen tüm sinyaller, en yenisi üstte, günlere göre gruplu. Okunmamış sinyaller küçük sarı yıldızla işaretli. Sekmede okunmamış sayısı kırmızı rozetle görünür ("1"); sekme açılınca sıfırlanır.
- **Web Push bildirimleri:** yeni sinyal, sinyalli maçta gol (NHL'de gol, NBA'de yalnızca maç sonu) ve maç sonu. Kullanıcı Ayarlar'dan türleri ayrı ayrı açıp kapatabilir.
- **Admin paneli (`/admin`):** şifreyle giriş, günün maç listesi (spor, tarih, arama), sinyal + güven (1–3 yıldız) + not yazma, bildirim önizlemesi, tek tuşla yayınla ve bildir. Sonuç işaretleme (tuttu / tutmadı / iade), maç başlamadan geri çekme, basit başarı istatistiği. Maç başladıktan sonra sinyal içeriği kilitlenir.
- **Futbol elle:** futbol maçını panelden eklersin (lig, takımlar, saat). Maç sırasında `+1 takım` düğmeleriyle ya da skor, dakika ve durum (başlamadı, canlı, devre arası, bitti, ertelendi) girerek güncellersin. Skor artınca "Gol!", maç bitince "Maç bitti" bildirimi kendiliğinden gider. NBA ve NHL'de de otomatik veri gelmezse aynı yolla elle girebilirsin.
- **İlk açılış:** 18+ yaş onayı. iPhone'da bildirim için "Ana Ekrana Ekle" adımları Ayarlar'da anlatılır.
- **Görünüm:** krem (#F3E8D4), çizgisiz boş kağıt; siyah, dik el yazısı (Patrick Hand, sitenin içinde barındırılıyor). Renk yalnızca sarı "yeni" yıldızında ve okunmamış rozetinde.
- **Üyelik kancası:** `PREMIUM_ENABLED=false`. Her sinyalin bir `visibility` alanı var (`free` / `premium`); üyelik açıldığında premium sinyallerin içeriği kilitlenecek şekilde hazır. Ödeme kısmı henüz yok.

## Teknoloji ve neden

| Katman | Seçim | Neden |
| --- | --- | --- |
| Sunucu | Node.js 22 + Express | Tek süreç hem siteyi hem API'yi hem canlı takip döngüsünü çalıştırır. |
| Veritabanı | SQLite (Node'un yerleşik `node:sqlite` modülü) | Ayrı veritabanı sunucusu yok, ücret yok, tek dosya. Bu ölçekte (birkaç sinyal/gün) fazlasıyla yeterli. |
| Önyüz | Düz HTML/CSS/JS, build adımı yok | Hızlı, bağımlılıksız, kolay değiştirilir. |
| Bildirim | Web Push + VAPID (`web-push`) | Ücretsiz, ek servis (OneSignal vb.) gerekmez. Android, masaüstü ve iOS 16.4+ (ana ekrana eklenmiş) destekler. |
| Canlı veri | Futbol elle; NBA ve NHL ESPN'in anahtarsız skor tablosundan. İsteğe bağlı: API-Sports | Hesap ve ücret gerekmez. API-Sports tek ayarla açılabilir. |

Serverless (Vercel vb.) yerine **sürekli açık tek küçük sunucu** seçildi: canlı takip için 30 sn'de bir çalışan bir döngü ve kalıcı bir SQLite dosyası gerekiyor. Fly.io'da en küçük makine + 1 GB disk ayda yaklaşık 2–3 $ (Railway veya ~4 € bir Hetzner VPS de olur).

## Veri kaynakları (`DATA_PROVIDER`)

| Mod | Futbol | NBA / NHL | Gerekenler |
| --- | --- | --- | --- |
| `free` (varsayılan) | Elle: maç ve skor admin panelinden girilir | ESPN'in herkese açık skor tablosu (`site.api.espn.com`), anahtarsız | Hiçbir şey |
| `apisports` | API-Football | API-Basketball, API-Hockey | `API_SPORTS_KEY` ve ilgili abonelikler |
| `demo` | Uydurma maçlar | Uydurma maçlar | Hiçbir şey (yalnızca denemek için) |

**Her modda:**

- Kaynağa **yalnızca sunucu** bağlanır; ziyaretçiler skoru sunucudan okur. Kullanıcı sayısı artsa da dış isteğin sayısı değişmez.
- **Yalnızca sinyal verilmiş** ve başlama saati gelmiş ya da oynanan maçlar sorgulanır. Maç bitince sorgu kendiliğinden durur. Sinyal verilmeyen maç asla sorgulanmaz.
- NBA ve NHL varsayılan olarak **120 sn**'de bir sorgulanır (`POLL_BASKETBALL_SEC`, `POLL_HOCKEY_SEC`). ESPN'de aynı ABD günündeki tüm sinyalli maçlar tek istekte gelir.
- Admin panelindeki günün maç listesi spor ve gün başına önbelleğe alınır (`FIXTURES_CACHE_MIN`, 6 saat). "Fikstürü yenile" en fazla 2 dakikada bir dışarıya gider.

**ESPN hakkında:** resmi ve garantili bir hizmet değildir; ESPN yapıyı değiştirirse ya da sunucunun IP'sini engellerse NBA/NHL skorları durur. Bu durumda admin panelindeki "skoru elle gir" bölümü yedek olarak kullanılabilir veya `DATA_PROVIDER=apisports` ile API-Sports'a geçilir. Ticari kullanım koşulları belirsizdir.

**API-Sports'a geçerken:** futbolda aynı anda oynanan sinyalli maçlar tek istekte sorgulanır (`fixtures?ids=1-2-3`), varsayılan 30 sn'de bir (`POLL_FOOTBALL_SEC`). Günde 3 sinyalli maç ≈ 750 istek eder (Pro paket 7.500/gün). Admin panelinde kalan istek sayısı görünür. Elle eklenmiş futbol maçları geçişten sonra da elle güncellenmeye devam eder.

## Kurulum (yerel)

Gereken: **Node.js 22.13 veya üstü**.

```bash
npm install
cp .env.example .env      # ardından değerleri doldurun
npm run vapid             # çıkan iki satırı .env'e yapıştırın
npm run dev               # http://localhost:3000
```

- Site: `http://localhost:3000`
- Admin: `http://localhost:3000/admin` (`ADMIN_PASSWORD` ile giriş)
- Varsayılan `free` modunda futbol maçlarını panelden siz eklersiniz; NBA/NHL listesi ESPN'den gelir. Her şeyi gerçek veri olmadan denemek için `DATA_PROVIDER=demo` kullanın: uydurma maçlar gerçek zamanlı "oynanır".
- Testler: `npm test`

Bildirimler `localhost` üzerinde HTTPS olmadan da çalışır; gerçek telefonla denemek için siteyi HTTPS ile yayınlamak gerekir.

## Ortam değişkenleri

| Değişken | Zorunlu | Açıklama |
| --- | --- | --- |
| `ADMIN_PASSWORD` | Evet | `/admin` girişi. Boşsa panel kapalıdır. |
| `SESSION_SECRET` | Önerilir | Admin çerezini imzalamak için rastgele uzun değer (`openssl rand -hex 32`). |
| `DATA_PROVIDER` | Hayır | `free` (varsayılan), `apisports` veya `demo`. Yukarıdaki tabloya bakın. |
| `API_SPORTS_KEY` | Yalnızca `apisports` modunda | [api-sports.io](https://dashboard.api-football.com) anahtarı. Futbol, basketbol ve hokey için aynı anahtar; her sporun aboneliği ayrı. |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | Bildirim için | `npm run vapid` ile üretilir. Değiştirilirse mevcut aboneler yeniden abone olmalı. |
| `VAPID_SUBJECT` | Bildirim için | `mailto:` adresi veya site adresi (push servisleri sorun olursa iletişim için). |
| `DB_PATH` | Hayır | SQLite dosyası. Sunucuda kalıcı diske işaret etmeli. Varsayılan `./data/livebet.db`. |
| `PORT` | Hayır | Varsayılan `3000`. |
| `NODE_ENV` | Hayır | `production` olunca admin çerezi yalnızca HTTPS'te gönderilir. |
| `POLL_FOOTBALL_SEC`, `POLL_BASKETBALL_SEC`, `POLL_HOCKEY_SEC` | Hayır | Canlı sorgu aralıkları. Varsayılan 30 / 120 / 120. Futbol yalnızca `apisports` modunda sorgulanır. |
| `FIXTURES_CACHE_MIN` | Hayır | Fikstür önbelleği (dakika). Varsayılan 360. |
| `PREMIUM_ENABLED` | Hayır | Üyelik kancası, şimdilik `false`. |

## Yayına alma

HTTPS şarttır (service worker ve Web Push için). Sunucu **sürekli açık** kalmalı ve `DB_PATH` **kalıcı bir diskte** olmalı.

### Fly.io (önerilen, ~2–3 $/ay)

```bash
fly launch --no-deploy                # fly.toml'daki app adını kendinize göre değiştirin
fly volumes create livebet_data --size 1 --region fra
fly secrets set ADMIN_PASSWORD=... SESSION_SECRET=... \
  VAPID_PUBLIC_KEY=... VAPID_PRIVATE_KEY=... VAPID_SUBJECT=mailto:... NODE_ENV=production
fly deploy
```

`fly.toml` makineyi kapatmayacak şekilde ayarlı (`auto_stop_machines = "off"`); yoksa canlı takip döngüsü durur.

### Railway / Render / VPS

- Depodaki `Dockerfile` ile her Docker destekleyen yerde çalışır. `/data` klasörünü kalıcı diske bağlayın.
- Docker olmadan: `npm ci --omit=dev && npm start` (Node 22.13+), önüne HTTPS veren bir ters vekil (Caddy, Nginx).
- Tek kopya (instance) çalıştırın: SQLite ve takip döngüsü tek süreç için tasarlandı.

### Alan adı ve ikonlar

- İkonlar `public/icons/` altında (192, 512, maskable, Apple). Değiştirmek için aynı adlarla yeni PNG koyun.
- Taslaktaki not: "bet" kelimesi erişim engeli filtrelerine ve reklam kurallarına takılabilir; alan adı seçerken düşünün.

## Kullanım

1. `/admin` → giriş → spor ve tarih seçin. Futbolda maçı "Maçı ekle" ile ekleyin (eklenince seçili gelir); NBA/NHL'de listeden seçin.
2. Sinyali yazın (öneri listesi var: KG Var, Üst 2.5…), güveni seçin, isterseniz kısa not ekleyin.
3. "Bildirim de gönder" işaretliyse önizlemeyi kontrol edip **Sinyali gönder**. Sinyal anında Sinyal sekmesine düşer, maç Canlı sekmesinde görünür, abonelere bildirim gider.
4. Futbol maçı sırasında "Gönderilen sinyaller" listesinden skoru güncelleyin: gol olunca `+1 takım` (dakikayı da yazarsanız Canlı sekmesinde görünür), devre arasında ve maç sonunda durumu değiştirip **Kaydet**. Gol ve maç sonu bildirimleri kendiliğinden gider.
5. Maç bitince **tuttu / tutmadı / iade** işaretleyin.

## Proje yapısı

```
src/
  server.js           giriş noktası: veritabanı, sağlayıcı, push, takip döngüsü
  app.js              Express rotaları (herkese açık API + /api/admin)
  db.js               SQLite şeması ve sorgular
  poller.js           yalnızca sinyalli maçları sorgulayan canlı takip döngüsü
  push.js             Web Push gönderimi
  auth.js             tek kullanıcılı admin girişi (HMAC imzalı çerez, deneme sınırı)
  leagues.js          ligler ve API-Sports kimlikleri
  providers/
    index.js          DATA_PROVIDER'a göre spor başına kaynak seçimi
    espn.js           NBA/NHL, ESPN'in anahtarsız skor tablosu
    apisports.js      API-Football / Basketball / Hockey (isteğe bağlı)
    demo.js           uydurma deneme verisi
public/
  index.html, app.js, styles.css   PWA (Canlı + Sinyal)
  sw.js, manifest.webmanifest      service worker ve manifest
  admin/                           admin paneli
scripts/generate-vapid.js
test/                              node:test testleri
```

## Ligler

Futbol: Süper Lig (203), Premier League (39), La Liga (140), Serie A (135), Bundesliga (78), Ligue 1 (61), Eredivisie (88), Belçika Pro League (144), Avusturya Bundesliga (218), Yunanistan Super League (197), Şampiyonlar Ligi (2), Avrupa Ligi (3), Konferans Ligi (848). Basketbol: NBA (12). Hokey: NHL (57). Parantez içindekiler API-Sports lig kimlikleri (yalnızca `apisports` modunda önemli); `src/leagues.js` içinden değiştirilebilir. API-Sports'a geçmeden önce kimlikleri sağlayıcı panelinden bir kez doğrulayın.

## Sonraki adımlar

- Premium üyelik ve ödeme (iyzico / PayTR), `PREMIUM_ENABLED` ve `visibility` alanı hazır.
- Admin için iki adımlı doğrulama.
- Elle girilen futbol maçlarında dakikanın başlama saatinden kendiliğinden ilerlemesi.
- Maç detay sayfası (olaylar, sinyal notu).
- Sonuçların skordan otomatik önerilmesi (KG Var, alt/üst gibi tiplerde).
- Gizlilik politikası ve KVKK aydınlatma metni (bildirim aboneliği kişisel veri sayılabilir).

## Lisanslar

Patrick Hand yazı tipi SIL Open Font License 1.1 ile dağıtılır (`public/fonts/OFL.txt`).

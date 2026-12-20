# 📡 Akademik Yayın Radarı (CRT Stüdyo & Otonom Literatür Takip Sistemi)

**Sistem Analizi ve Tasarımı Dersi Final Projesi**

Bu proje; araştırmacıların her gün akademik kaynakları manuel olarak tarama, filtreleme ve derleme iş yükünü ortadan kaldıran, **Docker + n8n** tabanlı otonom bir bilgi ve karar destek sistemidir. Sistem, zamanlanmış görevlerle **arXiv API** üzerinden güncel akademik makaleleri çeker, yerel diske tarihli arşiv yedekleri üretir, **Telegram** üzerinden mobil bildirim gönderir ve **Webhook** destekli interaktif bir **CRT Televizyon** arayüzü sunar.

---

## 🏗️ Sistem Mimarisi ve Bileşenler

1. **Konteyner Altyapısı (Docker & Docker Compose):**
   - n8n otomasyon motoru, işletim sisteminden bağımsız çalışabilmesi için Docker üzerinde izole bir konteyner olarak yapılandırılmıştır.
   - `docker-compose.yml` içindeki `./:/proje` dizin eşlemesi (Bind Mount) ve `N8N_RESTRICT_FILE_ACCESS_TO=/proje` güvenlik izni sayesinde konteyner içinde üretilen HTML çıktıları doğrudan yerel dosya sistemine yazılır.
   - `n8n_data` kalıcı hacmi (Persistent Volume) ile iş akışları ve kimlik bilgileri korunur.

2. **ETL Veri Boru Hattı (Extract - Transform - Load):**
   - **Extract:** `Schedule Trigger` veya canlı `Webhook` tetiklemesi ile `export.arxiv.org` API uç noktasına `User-Agent` başlığı ve hata toleransı (`Retry On Fail`) ile HTTP GET isteği atılır.
   - **Transform:** API'den dönen **XML (Atom)** yanıtı JSON formatına ayrıştırılır. `Code in JavaScript` düğümünde makale başlıkları, özetleri, yayın tarihleri ve erişim linkleri dinamik HTML şablonuna işlenerek `Base64 Binary` veri paketine dönüştürülür.
   - **Load:** `Read/Write Files from Disk` düğümü ile hem güncel bülten (`Arastirma_Bulteni.html`) hem de o günün tarihiyle adlandırılmış arşiv kopyası (`Yedek_YYYY-AA-GG.html`) diske kaydedilir.

3. **Çift Yönlü İstemci-Sunucu (Client-Server) Webhook Terminali:**
   - Televizyonun sağ kontrol panelindeki **N8N WEBHOOK** terminaline yazılan herhangi bir anahtar kelime (örneğin `cyber security`, `robotics`, `quantum computing`), `GET /webhook/arxiv-radar?q=...` uç noktasını tetikler.
   - n8n, ilgili konudaki güncel yayınları canlı olarak çekip `Respond to Webhook` düğümü üzerinden arayüze JSON olarak döndürür ve ekranı anında günceller.

4. **Üç Katmanlı Yedekleme ve Arşiv Yönetimi:**
   - **Disk Yedeği:** Sistem çalıştığı her gün `Yedek_YYYY-AA-GG.html` formatında fiziksel yedek oluşturur.
   - **Tarayıcı Arşivi (`localStorage`):** Bilgisayarın kapalı kaldığı günlerin yayınları bir sonraki çalıştırmada mevcut havuzla birleştirilir ve ekran üstündeki **Tarih Filtresi** ile geçmiş tarihlere dönülebilir.
   - **Anlık Dışa Aktarım (`Blob API`):** Ekran üzerindeki **Yedek İndir** butonu ile filtrelenmiş liste tek tıkla bağımsız `.html` dosyası olarak indirilebilir.

5. **Otonom Telegram Bildirim Modülü:**
   - Zamanlayıcı (`Schedule Trigger`) her tetiklendiğinde, ilk 5 güncel makalenin başlık, tarih ve doğrudan bağlantılarını içeren özet bülten **Telegram Bot API** üzerinden kullanıcıya otomatik iletilir.

6. **İnteraktif CRT Televizyon ve Canvas Arayüzü:**
   - Saf HTML5, CSS3 ve Vanilla JavaScript ile geliştirilen arayüzde **Kanal** (makale geçişi), **Frekans** (CRT tarama çizgisi yoğunluğu) ve **Güç** düğmeleri fiziksel olarak çalışır.
   - Sol üstteki sprey boya kutusu aracı ile HTML5 `<canvas>` üzerinde tuğla duvara serbest çizim yapılabilir ve çizimler `localStorage` üzerinde kalıcı tutulur.

---

## 📁 Proje Dosya Yapısı

- `docker-compose.yml` — n8n konteyner yapılandırması, port ve yerel dizin eşleme ayarları.
- `workflow.json` — n8n iş akışının (Webhook, Schedule Trigger, HTTP Request, XML, JavaScript, IF, Telegram, Disk Write) dışa aktarılmış şeması.
- `Arastirma_Bulteni.html` — Sistem tarafından üretilen canlı CRT stüdyo ve literatür takip arayüzü.
- `Yedek_YYYY-AA-GG.html` — Otomatik oluşturulan günlük arşiv yedek dosyası.

---

## 🚀 Kurulum ve Çalıştırma Adımları

1. **Docker Konteynerini Başlatın:**
   Proje klasöründe terminal açarak aşağıdaki komutu çalıştırın:
   ```bash
   docker compose up -d
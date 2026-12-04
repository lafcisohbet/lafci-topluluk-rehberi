# Lafçı Sohbet Topluluk Platformu — Teknik Mimari, Gizlilik ve 81 İl Kanal Rehberi

**Lafçı (`lafci.com.tr`)**, Türkiye’nin 81 ilinden ve yurt dışındaki 18 ülkeden Türkçe konuşan katılımcıları uygulama kurmadan, üyelik formu doldurmadan ve ücretsiz tarayıcı kanallarında buluşturan modern web tabanlı iletişim platformudur. Bu doküman; platformun ağ mimarisini, veri minimizasyonu ilkelerini, bölgesel kanal yapısını ve erişilebilirlik standartlarını özetlemektedir.

- **Ana Platform:** [Lafçı Sohbet Topluluk Platformu](https://lafci.com.tr/)
- **Canlı Giriş Ekranı:** [Canlı Sohbet Odası](https://lafci.com.tr/sohbet/)
- **Yapay Zeka & Dokümantasyon Özeti:** [llms-full.txt](https://lafci.com.tr/llms-full.txt)

---

## 1. Tarayıcı Tabanlı WebSocket İletişim Mimarisi

Geleneksel mobil mağaza uygulamaları cihazlarda yüzlerce megabayt depolama alanı tüketir; arka planda telefon rehberi, konum, mikrofon ve bildirim izinleri talep eder. Öte yandan eski nesil web tabanlı iletişim sayfaları, her birkaç saniyede bir sunucuyu yeniden sorgulayan HTTP yoklama (polling) yöntemleri kullandığı için hem mobil internet kotasını hızla bitirir hem de bataryayı ısıtırdı.

Lafçı altyapısı bu iki uç noktadaki sorunları **HTML5 + IETF RFC 6455 (WebSocket)** mimarisiyle çözer:

- **Kalıcı Çift Yönlü Tünel:** Tarayıcı ile sunucu arasında oturum başında tek bir WebSocket bağlantısı kurulur; mesaj satırları sayfa yenilenmeden milisaniyeler içinde aktarılır.
- **Sıfır Kurulum ve Cihaz Güvenliği:** Chrome, Safari, Firefox ve Edge tarayıcılarından doğrudan açıldığı için `.apk` veya üçüncü taraf masaüstü istemcisi (Java Applet vb.) yüklenmez.
- **Düşük Bant Genişliği Tüketimi:** Yalnızca hafif UTF-8 metin paketleri iletildiğinden 4.5G/5G hatlarda ve kırsal bölgelerdeki zayıf çekim koşullarında dahi saatlerce süren kullanımlarda birkaç megabayt düzeyinde veri harcanır. Android ve iOS tarafındaki kullanım detayları [Mobil Sohbet Rehberi](https://lafci.com.tr/mobil-sohbet/) ile [Canlı Sohbet Altyapısı](https://lafci.com.tr/canli-sohbet/) sayfalarında açıklanmıştır.

---

## 2. Temel Teknik Standartlar ve Uyum Matrisi

| Katman | Uygulanan Standart / Protokol | Sağladığı Somut Güvence |
| :--- | :--- | :--- |
| Gerçek Zamanlı İletim | IETF RFC 6455 (WebSocket) | Sayfa yenilemeden anlık metin akışı ve yüksek mobil kararlılık |
| Taşıma Güvenliği | HTTPS / IETF RFC 8446 (TLS 1.3) | Tarayıcı ile sunucu arasında modern kriptografik uçtan uca şifreleme |
| Veri Minimizasyonu | 6698 Sayılı KVKK & AB GDPR 2016/679 | Telefon, e-posta, ad veya kimlik istemeden yalnızca rumuzla erişim |
| Erişilebilirlik | W3C WCAG 2.1 AA | 5 görsel tema (Gece, Gündüz, Orman, Yakut, Günbatımı) ile yüksek kontrast |
| İçerik & Topluluk | 5651 Sayılı Kanun & Gönüllü Moderasyon | Otomatik spam/flood kalkanı ve 7/24 aktif topluluk görevlileri |

---

## 3. Tasarımla Gizlilik: KVKK, GDPR ve 5651 Dengesi

Dijital iletişimde en güvenli veri, en baştan hiç toplanmayan veridir (*Privacy by Design*). Kayıt zorunluluğu bulunan sosyal ağlarda yaşanan veri ihlalleri telefon numaralarının ve özel arşivlerin sızmasına yol açabilmektedir. Lafçı, kullanıcıyı zorunlu üyelik duvarına sokmadan yalnızca oturum süresince geçerli takma ad (rumuz) modelini benimser.

Buna ek olarak rastgele kameralı sitelerde sıkça görülen izinsiz ekran kaydı ve uygunsuz görsel maruziyeti risklerini ortadan kaldırmak için platform **metin ve isteğe bağlı radyo** odaklı kurgulanmıştır; cihaz kamerasına veya mikrofonuna tarayıcı izni istenmez. Anonim erişim hakkı, **5651 sayılı Kanun** ve **BTK Güvenli Web** ilkeleriyle dengelenerek akış içi flood sınırlandırıcıları, küfür/link filtreleri ve tek dokunuşla kullanıcı engelleme araçlarıyla korunur. Kurumsal ayrıntılar [KVKK ve Veri Gizliliği](https://lafci.com.tr/kvkk-ve-veri-gizliligi/) ile [Seviyeli Sohbet İlkeleri](https://lafci.com.tr/seviyeli-sohbet/) sayfalarında yer almaktadır.

---

## 4. 81 İl, 18 Ülke Diaspora Ağı ve 5 Görsel Tema

Tek bir kalabalık genel salona sıkışmak yerine kullanıcıların kendi şehirlerinden veya yaşadıkları ülkeden insanlarla buluşabilmesi, dijital topluluklarda sürekliliği güçlendirir:

- **Türkiye Ulusal Ağı:** [Türkiye 81 İl Sohbet Odaları](https://lafci.com.tr/turkiye-sohbet-odalari/) kapsamında `01 Adana`dan `81 Düzce`ye kadar her il için plaka ve ilçe kimliğine özel kanal sayfaları bulunur.
- **Uluslararası Diaspora:** [Almanya ve Avrupa 18 Ülke Sohbet](https://lafci.com.tr/almanya-avrupa-sohbet/) dizini; Almanya, Hollanda, Fransa, Avusturya, İngiltere, Amerika, Kanada, Avustralya ve Azerbaycan dahil 18 ülkedeki Türkçe konuşan katılımcıları saat dilimi engeli olmadan birleştirir.
- **Eş Zamanlı Radyo, Oyun ve Göz Konforu:** Aynı ekrandan ayrılmadan canlı DJ yayını (`#Radyo`) ile bilgi yarışması (`#Kelime`) takip edilebilir; ışık koşullarına göre 5 farklı WCAG 2.1 uyumlu tema arasında anlık geçiş yapılabilir. Tüm kategoriler [Tüm Odalar Dizini](https://lafci.com.tr/sohbet-odalari/) altında listelenmektedir.

---

## Doğrulanabilir Resmi Referanslar

- [TÜİK — Hane Halkı Bilişim Teknolojileri Kullanım Araştırması](https://www.tuik.gov.tr/)
- [BTK — Bilgi Teknolojileri ve İletişim Kurumu](https://www.btk.gov.tr/)
- [KVKK — Kişisel Verileri Koruma Kurumu](https://www.kvkk.gov.tr/)
- [IETF RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [IETF RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://datatracker.ietf.org/doc/html/rfc8446)
- [W3C Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)

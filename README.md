# Lafçı Sohbet Topluluk Platformu — Teknik Mimari ve Kanal Dizini

**Lafçı (`lafci.com.tr`)**, Türkiye’nin 81 ilinden ve yurt dışındaki 18 ülkeden Türkçe konuşan katılımcıları uygulama indirmeden, üyelik formu doldurmadan ve ücretsiz tarayıcı kanallarında buluşturan modern web tabanlı iletişim platformudur.

- **Ana Platform:** [https://lafci.com.tr/](https://lafci.com.tr/)
- **Canlı Giriş Ekranı:** [Canlı Sohbet Odası](https://lafci.com.tr/sohbet/)
- **Yapay Zeka & Dokümantasyon Özeti:** [llms-full.txt](https://lafci.com.tr/llms-full.txt)

## Temel Mimari Standartlar

| Katman | Uygulanan Standart / Protokol | Amaç |
| :--- | :--- | :--- |
| Gerçek Zamanlı İletim | IETF RFC 6455 (WebSocket) | Sayfa yenilemeden milisaniyelik metin akışı ve düşük mobil veri tüketimi |
| Taşıma Güvenliği | HTTPS / IETF RFC 8446 (TLS 1.3) | Tarayıcı ile sunucu arasında uçtan uca şifreli oturum güvenliği |
| Veri Minimizasyonu | 6698 Sayılı KVKK & AB GDPR 2016/679 | Telefon, e-posta veya kimlik toplamadan yalnızca rumuzla erişim |
| Erişilebilirlik | W3C WCAG 2.1 AA | 5 görsel tema (Gece, Gündüz, Orman, Yakut, Günbatımı) ile yüksek kontrast |
| İçerik & Topluluk | 5651 Sayılı Kanun & Gönüllü Moderasyon | Otomatik spam/flood kalkanı ve 7/24 aktif topluluk görevlileri |

## Bölgesel ve Tematik Rehberler

- **Mobil Erişim:** [Mobil Sohbet Rehberi](https://lafci.com.tr/mobil-sohbet/) — Android ve iOS tarayıcılarda sıfır depolama ile hızlı bağlanma.
- **Gerçek Zamanlı Akış:** [Canlı Sohbet Altyapısı](https://lafci.com.tr/canli-sohbet/) — WebSocket tabanlı 7/24 aktif zaman dilimi dengesi.
- **Türkiye Ulusal Ağı:** [Türkiye 81 İl Sohbet Odaları](https://lafci.com.tr/turkiye-sohbet-odalari/) — 01 Adana’dan 81 Düzce’ye tüm illerin yerel kanalları.
- **Uluslararası Diaspora:** [Almanya ve Avrupa 18 Ülke Sohbet](https://lafci.com.tr/almanya-avrupa-sohbet/) — Almanya, Hollanda, Fransa, İngiltere, ABD ve Azerbaycan dahil 18 ülke.
- **Topluluk & Gizlilik:** [Seviyeli Sohbet İlkeleri](https://lafci.com.tr/seviyeli-sohbet/) · [KVKK ve Veri Gizliliği](https://lafci.com.tr/kvkk-ve-veri-gizliligi/) · [Tüm Odalar Dizini](https://lafci.com.tr/sohbet-odalari/)

# VectorForge sitesi

VectorForge'un geliştirici sitesi. Sade HTML ve CSS: derleme adımı, eklenti, çerez veya takip kodu yok.
Bu klasör, ücretsiz statik barındırma hizmetlerinin hepsinde olduğu gibi çalışır; şu an GitHub Pages'te yayında.

## Sayfalar

| Adres | Dosya | Ne için |
|---|---|---|
| `/` | `index.html` | Ana sayfa, oyun listesi |
| `/games/grannys-bag/` | `games/grannys-bag/index.html` | Granny's Bag sayfası |
| `/support/` | `support/index.html` | Destek ve iletişim (App Store Connect'teki **Support URL**) |
| `/privacy/` | `privacy/index.html` | Gizlilik politikası (App Store Connect'teki **Privacy Policy URL**) |
| `/app-ads.txt` | `app-ads.txt` | Reklam yetkilendirme dosyası, mutlaka sitenin kökünde kalmalı |
| `/404.html` | `404.html` | Bulunamayan sayfa |

Görseller `assets/img/`, tek stil dosyası `assets/css/site.css`.

## Yayın

- Adres: **https://vectorforgegames.com** (www.vectorforgegames.com da buraya yönlenir).
- Site, GitHub'daki `Mkoca90/vectorforge-site` deposunun `main` dalından **GitHub Pages** ile ücretsiz yayınlanır.
  Bu klasörde bir değişikliği GitHub'a yüklemek (push) siteyi birkaç dakika içinde günceller.
- `CNAME` dosyası sitenin domainini GitHub'a söyler; silme.
- Domain **Porkbun**'da kayıtlı (yıllık yenileme, otomatik yenileme açık olmalı). DNS kayıtları:
  - `A` kök → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  - `AAAA` kök → 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
  - `CNAME` www → mkoca90.github.io
  - `TXT` _github-pages-challenge-Mkoca90 → GitHub'ın domain doğrulama kodu (silme)
  - `MX` ve SPF kayıtları Porkbun'un e-posta yönlendirmesi içindir.

## Bilgisayarda önizleme

```bash
cd ~/Documents/GitHub/vectorforge-site && python3 -m http.server 8080
```

Sonra tarayıcıda `http://localhost:8080` adresini aç.

## app-ads.txt

Reklam ağlarına "bu oyunun reklam alanını kim satabilir" listesini veren dosya (11 Aralık 2026'da güncellendi):

- En üstte `OWNERDOMAIN=vectorforgegames.com` satırı var.
- **Google AdMob:** `google.com, pub-1074852932903352, DIRECT, …` satırı.
- **Unity LevelPlay / ironSource Ads:** `ironsrc.com, 709909, DIRECT` (709909 = LevelPlay Publisher ID; panelde avatar › Account › API), altında ironSource'un yetkili satıcı listesi.
  Liste kaynağı: docs.unity.com/en-us/grow/programmatic/ironsource-exchange/app-ads-txt
- **Unity Ads:** `unity.com, 157821060, DIRECT, …` satırı ve yetkili satıcıları.
  Kaynak: cloud.unity.com › Monetization › Organization settings › App-ads.txt bölümü.
- Aynı satır iki listede de varsa bir kez yazıldı.
- Ağlar bu listeleri ara sıra değiştirir. Birkaç ayda bir panellerdeki "eksik satıcılar" uyarısına bak ve yeni satırları ilgili bölüme ekle. Mevcut satırları silme.
- Ağlar dosyayı, App Store sayfasındaki **Marketing URL** alanında yazan alan adının kökünde arar.
  App Store Connect'te Marketing URL olarak `https://vectorforgegames.com` gir.

## Yeni oyun eklemek

1. `games/grannys-bag` klasörünü kopyalayıp yeni oyunun adını ver (örneğin `games/spellbound-academy`).
2. Görselleri `assets/img/<oyun-adı>/` altına koy, sayfadaki metinleri ve görsel yollarını değiştir.
3. `index.html` içindeki "Our games" bölümüne yeni bir `game-card` ekle.
4. Gizlilik politikasına (`privacy/index.html`) oyunun kullandığı servisleri ekle ve en üstteki tarihi güncelle.

## Oyun yayınlanınca

- `games/grannys-bag/index.html` içindeki "In development" rozetini ve "Release status" kutusunu App Store bağlantısıyla değiştir.
- Ana sayfadaki rozeti güncelle.
- Reklam ve analiz SDK'ları gerçekten eklendiğinde gizlilik politikasındaki "Planned" ifadelerini güncelle.

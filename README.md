# VectorForge sitesi

VectorForge'un geliştirici sitesi. Sade HTML ve CSS: derleme adımı, eklenti, çerez veya takip kodu yok.
Bu klasör, ücretsiz statik barındırma hizmetlerinin (GitHub Pages, Cloudflare Pages, Netlify) hepsinde olduğu gibi çalışır.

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

## Bilgisayarda önizleme

```bash
cd ~/Documents/GitHub/vectorforge-site && python3 -m http.server 8080
```

Sonra tarayıcıda `http://localhost:8080` adresini aç.

## app-ads.txt

Şu an tek satır var (AdMob yayıncı kimliği `pub-1074852932903352`):

```
google.com, pub-1074852932903352, DIRECT, f08c47fec0942fa0
```

- AppLovin MAX hesabı açılınca MAX'in verdiği satırları **bu satırın altına** ekle, mevcut satırı silme.
- AdMob, dosyayı App Store sayfasındaki **Marketing URL** alanında yazan alan adının kökünde arar.
  Yani site hangi adreste yayınlanırsa, App Store Connect'te Marketing URL olarak o adresi gir.

## Yeni oyun eklemek

1. `games/grannys-bag` klasörünü kopyalayıp yeni oyunun adını ver (örneğin `games/spellbound-academy`).
2. Görselleri `assets/img/<oyun-adı>/` altına koy, sayfadaki metinleri ve görsel yollarını değiştir.
3. `index.html` içindeki "Our games" bölümüne yeni bir `game-card` ekle.
4. Gizlilik politikasına (`privacy/index.html`) oyunun kullandığı servisleri ekle ve en üstteki tarihi güncelle.

## Oyun yayınlanınca

- `games/grannys-bag/index.html` içindeki "In development" rozetini ve "Release status" kutusunu App Store bağlantısıyla değiştir.
- Ana sayfadaki rozeti güncelle.
- Reklam ve analiz SDK'ları gerçekten eklendiğinde gizlilik politikasındaki "Planned" ifadelerini güncelle.

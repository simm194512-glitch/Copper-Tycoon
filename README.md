# YAYINLANACAK WEB SAYFALARI

Bu klasör tek başına bir statik sitedir: olduğu gibi bir yere kopyalanır, HTTPS
altında herkese açık durur. Sunucu, derleme adımı, bağımlılık yok.

Yayınlanması **zorunlu**: her iki mağaza da gizlilik politikası adresini şart
koşar, adres olmadan gönderim reddedilir. Uygulama içindeki Ayarlar ekranı da
adresler tanımlı değilken hukuki bağlantıları hiç çizmez (`src/legal.ts`).

## Dosyalar

| Dosya | Ne | Nerede istenir |
|---|---|---|
| `index.html` | Açılış + destek + SSS | App Store **Support URL** ve **Marketing URL**, Play **Website** |
| `oyna.html` | Telefona göre doğru mağazayı öne çıkaran indirme sayfası; ölçüm yok | Instagram profili ve reklam bağlantısı |
| `privacy.html` | Gizlilik politikası | **İKİ MAĞAZADA DA ZORUNLU** + AdMob + uygulama içi Ayarlar |
| `terms.html` | Kullanım koşulları / EULA | App Store **EULA**, Play açıklaması, uygulama içi Ayarlar |
| `delete-data.html` | Veri silme talebi | Play Data safety → **Data deletion URL** |
| `404.html` | Bulunamadı sayfası | GitHub Pages kendiliğinden kullanır |
| `app-ads.txt` | AdMob envanter doğrulaması | **Alan adının KÖKÜNDE** olmalı — asıl yayın [`store/root-site/`](../root-site/README.md) |
| `style.css` | Ortak biçem | Beş sayfa da bunu okur |
| `robots.txt`, `.nojekyll`, `favicon.png`, `icon.png` | Yardımcı dosyalar | — |

## 1 · Kimlik bilgileri — DOLDURULDU

Sayfalarda yer tutucu kalmadı; iki değer de yazılı:

| Ne | Değer | Nerede |
|---|---|---|
| Destek e-postası | `simm194512@gmail.com` | dört sayfada `mailto:` bağlantısı |
| Yayıncı / veri sorumlusu | `GeTWell` | gizlilik (veri sorumlusu), koşullar (taraf), altbilgi |

Aynı e-posta mağaza formlarına ve `.env.production` içindeki
`EXPO_PUBLIC_SUPPORT_EMAIL`e de birebir yazılır. Sonradan değişirse tek komut:

```bash
cd store/legal && grep -rl simm194512@gmail.com . | xargs sed -i '' 's/simm194512@gmail.com/YENI_ADRES/g'
```

Denetim — bu komut **hiçbir şey basmamalı**:

```bash
grep -rn "BURAYA_" store/legal
```

## 1.5 · Yerelde bak

Sayfalar `style.css`i göreli yoldan okur; dosyayı doğrudan çift tıklayarak açmak
yerine klasörü sun:

```bash
cd store/legal && python3 -m http.server 8091
```

Sonra `http://localhost:8091` — beş sayfayı da telefon genişliğinde denetle.
(Tablolar 560 pikselin altında kart düzenine geçer.)

## 2 · Yayın — GitHub Pages (AÇIK)

Site yayında:

```
https://simm194512-glitch.github.io/Copper-Tycoon/
```

| Sayfa | Adres |
|---|---|
| Destek / açılış | `https://simm194512-glitch.github.io/Copper-Tycoon/` |
| Gizlilik | `https://simm194512-glitch.github.io/Copper-Tycoon/privacy.html` |
| Koşullar | `https://simm194512-glitch.github.io/Copper-Tycoon/terms.html` |
| Veri silme | `https://simm194512-glitch.github.io/Copper-Tycoon/delete-data.html` |

Buradaki dosyalar **kaynak**; yayındaki kopya ayrı depoda duruyor. Bu klasörde
bir metin değişirse yayındaki kopyaya da işlenmeli, yoksa ikisi ayrışır:

```bash
cd store/legal && git add -A && git commit -m "hukuki sayfalar" && git push
```

(GitHub Pages yayını birkaç dakika sürer; tarayıcıda sert yenile.)

> **`app-ads.txt` buradan doğrulanmaz.** Bu klasördeki kopya
> `/Copper-Tycoon/app-ads.txt` adresine çıkar, ama AdMob yalnız alan adının
> **kökünü** tarar: `https://simm194512-glitch.github.io/app-ads.txt`. Kökü
> `simm194512-glitch.github.io` adlı kullanıcı sitesi deposu sunar; içeriği ve
> yayın adımları [`store/root-site/`](../root-site/README.md) altında.

## 3 · Adres nereye yazıldı

Kök adres **`src/legal.ts` içinde gömülü** — Ayarlar ekranındaki üç düğme
(gizlilik, koşullar, verimi sil) ortam değişkeni olmadan da çalışır. Siteyi
başka bir yere taşırsan `.env.production` içindeki değişken kodu ezer:

```
EXPO_PUBLIC_LEGAL_BASE=https://simm194512-glitch.github.io/Copper-Tycoon
EXPO_PUBLIC_SUPPORT_EMAIL=simm194512@gmail.com
```

Konsollara da aynı adresler girilir (tam liste: [`store/METADATA.md`](../METADATA.md)):

- **App Store Connect** → Uygulama Bilgisi: Privacy Policy URL, Support URL, Marketing URL, EULA
- **Play Console** → Mağaza kaydı: Gizlilik politikası, Web sitesi, E-posta; Data safety → Data deletion URL
- **AdMob** → Uygulama ayarları: Gizlilik politikası adresi

## 4 · Yayından önce son kontrol

```bash
grep -rn "BURAYA_" store/legal            # boş dönmeli (yer tutucu kalmadı)
grep -rn "http://" store/legal/*.html     # boş dönmeli (hepsi HTTPS)
```

Beş sayfayı da telefon genişliğinde aç, bağlantıların hepsine tıkla; ölü bağlantı
bir mağaza incelemesini tek başına geri çevirtebilir.

## Sayfalar değişirse

Metinler koddaki gerçeğe bağlı — reklam yerleşimi, satın alma kuralları veya
Ayarlar menüsündeki yollar değişirse bu sayfalar da güncellenmeli. Şu an anlatılan
davranışın kaynağı: [`docs/ADS.md`](../../docs/ADS.md), [`docs/IAP-API.md`](../../docs/IAP-API.md),
[`store/METADATA.md`](../METADATA.md).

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
| `privacy.html` | Gizlilik politikası | **İKİ MAĞAZADA DA ZORUNLU** + AdMob + uygulama içi Ayarlar |
| `terms.html` | Kullanım koşulları / EULA | App Store **EULA**, Play açıklaması, uygulama içi Ayarlar |
| `delete-data.html` | Veri silme talebi | Play Data safety → **Data deletion URL** |
| `404.html` | Bulunamadı sayfası | GitHub Pages kendiliğinden kullanır |
| `app-ads.txt` | AdMob envanter doğrulaması | **Alan adının KÖKÜNDE** olmalı — aşağıya bak |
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

## 2 · GitHub Pages'te yayınla

Ayrı bir depo (örn. `bakir-destek`) açıp bu klasörün içeriğini köküne koy:

```bash
cd store/legal && git init && git add -A && git commit -m "Bakır İmparatorluğu — hukuki sayfalar"
git branch -M main && git remote add origin git@github.com:KULLANICI/bakir-destek.git && git push -u origin main
```

GitHub → depo → **Settings → Pages → Source: Deploy from a branch → main / (root)**.
Birkaç dakika sonra adres: `https://KULLANICI.github.io/bakir-destek/`

> **`app-ads.txt` uyarısı.** Proje sayfasında dosya `.../bakir-destek/app-ads.txt`
> adresinde kalır; AdMob yalnız **kök** alan adına bakar
> (`https://alanadi.com/app-ads.txt`). Doğrulamanın geçmesi için ya kendi alan
> adını bağla (Settings → Pages → Custom domain) ya da depoyu
> `KULLANICI.github.io` adıyla aç. Bu dosya olmadan da uygulama yayınlanır,
> yalnız reklam geliri bir miktar düşer.

## 3 · Adresleri dört yere yaz

Sayfalar yayınlandıktan sonra kök adres (sonda `/` **yok**) `.env.production`a:

```
EXPO_PUBLIC_LEGAL_BASE=https://KULLANICI.github.io/bakir-destek
EXPO_PUBLIC_SUPPORT_EMAIL=simm194512@gmail.com
```

Aynı adresler ayrıca:

- **App Store Connect** → Uygulama Bilgisi: Privacy Policy URL, Support URL, Marketing URL, EULA
- **Play Console** → Mağaza kaydı: Gizlilik politikası, Web sitesi, E-posta; Data safety → Data deletion URL
- **AdMob** → Uygulama ayarları: Gizlilik politikası adresi

## 4 · Yayından önce son kontrol

```bash
grep -rn "BURAYA_" store/legal            # boş dönmeli
grep -rn "http://" store/legal/*.html     # boş dönmeli (hepsi HTTPS)
```

Beş sayfayı da telefon genişliğinde aç, bağlantıların hepsine tıkla; ölü bağlantı
bir mağaza incelemesini tek başına geri çevirtebilir.

## Sayfalar değişirse

Metinler koddaki gerçeğe bağlı — reklam yerleşimi, satın alma kuralları veya
Ayarlar menüsündeki yollar değişirse bu sayfalar da güncellenmeli. Şu an anlatılan
davranışın kaynağı: [`docs/ADS.md`](../../docs/ADS.md), [`docs/IAP-API.md`](../../docs/IAP-API.md),
[`store/METADATA.md`](../METADATA.md).

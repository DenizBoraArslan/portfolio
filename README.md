# Deniz Bora Arslan — Portfolyö

Tek dosyalık, bağımlılığı olmayan kişisel portfolyö sitesi. Koyu tema + gradient aksanlar, TR/EN dil değiştirme, scroll animasyonları, mobil uyumlu.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `index.html` | Sitenin tamamı (HTML + CSS + JS + profil fotoğrafı gömülü) |
| `Deniz-Bora-Arslan-CV.pdf` | Hero'daki "CV indir" butonunun indirdiği dosya |

## Açmak için

`index.html` dosyasına çift tıkla — başka hiçbir şey gerekmiyor.

## İçeriği düzenlemek

Metinler iki dilli olarak HTML içinde `data-tr` / `data-en` özniteliklerinde duruyor:

```html
<h2 data-tr="Türkçe başlık" data-en="English heading">Türkçe başlık</h2>
```

İkisini birden güncellemen yeterli. Renkler `:root` içindeki CSS değişkenlerinde (`--cyan`, `--violet`, `--grad`).

## GitHub Pages ile yayınlamak

```bash
git init
git add .
git commit -m "portfolio"
git branch -M main
git remote add origin https://github.com/DenizBoraArslan/DenizBoraArslan.github.io.git
git push -u origin main
```

Repo adı `DenizBoraArslan.github.io` olursa site doğrudan `https://denizboraarslan.github.io` adresinde yayına girer. Farklı bir repo adı kullanırsan: Settings → Pages → Branch: `main` / root.

## Yapılacaklar (opsiyonel)

- LinkedIn profili varsa iletişim bölümüne dördüncü bir kart olarak eklenebilir.

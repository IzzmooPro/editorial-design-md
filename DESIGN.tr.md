# DESIGN.tr.md — Editoryal Web Tasarım Sistemi Şablonu

Hızlı, yüksek kontrastlı editoryal web uygulamaları (haber akışı, blog, okuma deneyimi, mobil kabuk ve isteğe bağlı yönetim paneli) için markadan arındırılmış, yayında sınanmış tasarım sistemi şablonu.

| Etiket | Anlamı |
|---|---|
| `[GENEL]` | Her projede aynı kalan temel tasarım kuralları |
| `[MARKA]` | Yeni projede değişen kimlik değerleri (ad, vurgu rengi, fontlar, ses tonu) |

Hazır CSS dosyası: [`starter.css`](starter.css) · İngilizce sürüm: [`DESIGN.md`](DESIGN.md).

---

## 1. Tasarım İlkeleri ve Yapma Listesi

`[GENEL]`

1. **Disiplinli boşluk ölçeği:** Yerleşim boşluklarında `2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 32 px` kullan (`14` ve `18` kart, pencere ve form dolgusu içindir). Düğme, hap ve segment iç dolguları kendi ölçüsünü alır.
2. **En küçük yazı 11 px:** Arayüzde `11 px` (`0.6875rem`) altına inme.
3. **Görünümde tek dolu ana düğme:** Bir görünümde tek dolu vurgu düğmesi bulunur; ikincisi yalnız ayrı bölgede yer alabilir (örneğin yönetim panelinde kart başına bir başlık `Kaydet` düğmesi). Kardeş düğmeler eşit boydadır.
4. **Çıkarma testi:** Silindiğinde anlam kaybı yaratmayan yazı, çizgi, rozet ve kapsayıcıyı çıkar. Her bilgi tek kez görünür; boş bölüm gizlenir.
5. **Kartta renkli sol çizgi yok:** Kartları `1 px` nötr kenarlık (`--card-edge`) ile ayır; kalın renkli sol şerit ekleme.
6. **Sıfır zıplama:** Görsel oranlarını sabitle, iskelet yüklemeyi son düzene yakın tut, seçili sekmede `font-weight` değiştirme ve `html` üzerinde `scrollbar-gutter: stable` kullan.
7. **Dokunma ve fare ayrımı:** Dokunmatikte ana ve simge düğmeleri `44×44 px` (en az `40 px`); küçük denetimler `::after` ile `≥28 px` hedefe ulaşır (`pointer: coarse`). `:hover` efektlerini `@media (hover: hover) and (pointer: fine)` içine al.
8. **Görünür iç odak halkası:** Yapışkan başlıkların kesmemesi için `2 px` iç odak (`outline-offset: -2px`) kullan; dolu düğmelerde `outline-color: currentColor`. Metin alanlarından odağı asla kaldırma.
9. **Çift tema kontrastı:** Açık ve koyu temada normal metin `≥4,5:1`, büyük metin (`≥24 px` / `≥18,66 px` kalın) ve simgeler `≥3:1` olmalı.
10. **Ölçülü hareket:** Konum ve boyutta yalnız `transform`/`opacity` canlandır; renk, sınır ve gölge geçişleri `150–200 ms` sürer. Kapanış geçişi açılıştan kısa olur (`≤220 ms`). `prefers-reduced-motion` kuralına uy.
11. **Ayar işin yanında:** Aç/kapa ve `Kaydet` denetimlerini etkiledikleri kart başlığına koy; uzun açıklamaları yardım baloncuğunda sakla.
12. **Emeği koru:** İyimser arayüz hatada geri alınır, taslak silinmez, sessiz sonsuz yeniden deneme yapılmaz.

### Yapma Listesi

- İç içe kart veya pencere içinde pencere kurma.
- Dekoratif neon parıltı, rastgele gradyan veya renkli kart kenarlığı ekleme.
- Sıfır sayaç (`0 beğeni · 0 yorum`) veya erken anket yüzdesi (`<10` oy) gösterme.
- Metin kutusunda `resize` açma, uygun yerde özel hap yerine yerli `<select>` (dil seçici hariç) koyma, okuma akışını orta pencerelerle kesme.
- Token katmanı dışında doğrulanmamış sabit renk kodu yazma.

---

## 2. Renk Sistemi ve Tema Geçişi

`[GENEL]` nötr zeminler ile değiştirilebilir **`[MARKA]` Editoryal Kobalt** örnek vurgusu.

| Grup | Değişken | Açık | Koyu | Rol |
|---|---|---|---|---|
| **Zemin** | `--bg-canvas` | `#F3F2EE` | `#0F0F0D` | Sayfa zemini (sıcak kâğıt / sıcak kömür) |
| | `--bg-card` | `#FFFFFF` | `#191916` | Pencere, menü, sayfa, çekmece |
| | `--bg-subtle` | `#EBEAE4` | `#24231F` | Giriş, kapsül, ikincil yüzey |
| **Yazı** | `--ink-primary` | `#17160F` | `#F4F3EE` | Başlık ve ana metin |
| | `--ink-secondary` | `#3B3930` | `#CBC9C0` | Gövde ve özet |
| | `--ink-muted` | `#5C594F` | `#9C998E` | Tarih, meta ve etiket |
| **Sınır** | `--border-subtle` | `#E3E1D9` | `#2C2B26` | `1 px` ince ayırıcı |
| | `--border-strong` | `#CFCCC1` | `#403E37` | Hover ve belirgin ayırıcı |
| **Marka** `[MARKA]` | `--accent-brand` | `#1D4ED8` | `#60A5FA` | Örnek marka vurgu rengi |
| | `--accent-main` | `#17160F` | `#F4F3EE` | Aktif metin, odak halkası, ilerleme çizgisi |
| | `--accent-fill` | `#17160F` | `#60A5FA` | Birincil dolu düğme |
| | `--accent-fill-hover` | `#33312A` | `#93C5FD` | Birincil düğme hover |
| | `--on-accent` | `#FFFFFF` | `#0B1120` | `--accent-fill` üstü yazı |
| | `--link` | `#1D4ED8` | `#60A5FA` | Bağlantı ve olumlu durum |
| | `--ok-fill` / `--ok-ink` | `#17160F` / `#FFFFFF` | `#60A5FA` / `#0B1120` | Onay ve seçili sayaç |
| **Durum** | `--state-published` | `#17160F` | `#60A5FA` | Yayında / başarı |
| | `--state-scheduled` | `#1D4ED8` | `#93C5FD` | Zamanlandı / bilgi |
| | `--state-review` | `#B45309` | `#FCD34D` | İncelemede / uyarı (açıkta yalnız `#FFFFFF` üstünde) |
| | `--state-changes` | `#BE123C` | `#FB7185` | Hata metni ve kenarlığı |
| | `--state-draft` | `#8A877C` | `#9C998E` | Taslak noktası / nötr |
| | `--danger-fill` | `#BE123C` | `#BE123C` | Dolu tehlike düğmesi (daima `#FFFFFF` yazı) |
| **Kart** | `--card-face` | `#FFFFFF` | `#171714` | Mat-kadife kart yüzeyi |
| | `--card-face-hover` | `#FFFFFF` | `#20201C` | Kart hover yüzeyi |
| | `--card-edge` | `rgba(23,22,15,0.06)` | `rgba(255,255,255,0.045)` | `1 px` nötr kart kenarlığı |
| | `--card-edge-hover` | `rgba(23,22,15,0.18)` | `rgba(255,255,255,0.14)` | Kart hover kenarlığı |
| | `--row-hover` | `rgba(23,22,15,0.05)` | `rgba(255,255,255,0.065)` | Satır hover dolgusu |
| **Cam** | `--glass` | `rgba(255,255,255,0.72)` | `rgba(23,23,20,0.88)` | Yalnız yüzen üst çubuk |

### Doğrulanmış Kontrast Tablosu (WCAG 2.1)

| Yazı / Zemin | Açık | Koyu |
|---|---|---|
| `--ink-primary` / `--bg-canvas` | `16.19:1` AAA | `17.27:1` AAA |
| `--ink-primary` / `--card-face` | `18.13:1` AAA | `16.17:1` AAA |
| `--ink-secondary` / `--bg-canvas` | `10.33:1` AAA | `11.56:1` AAA |
| `--ink-muted` / `--bg-canvas` | `6.26:1` AA | `6.73:1` AA |
| `--link` / `--bg-card` | `6.70:1` AA | `6.93:1` AA |
| `--on-accent` / `--accent-fill` | `18.13:1` AAA | `7.41:1` AAA |
| `#FFFFFF` / `--danger-fill` | `6.29:1` AA | `6.29:1` AA |

> Not: Koyu temada beyaz yazıyı `--state-changes` (`#FB7185`) üstüne koyma; dolu tehlike düğmeleri ve okunmamış sayı rozetleri daima `--danger-fill` (`#BE123C`) kullanır.

### Sıfır Titremeli Tema Geçişi

Varsayılan temayı `<html data-theme="dark">` (veya `"light"`) üzerinde tanımla, kayıtlı tercihi `<head>` içinde ilk boyamadan önce uygula ve geçiş anında `.theme-switching` sınıfıyla titremeyi engelle.

```js
// İlk boyamadan önce (<head>)
try {
  const t = localStorage.getItem("app_theme");
  if (t === "dark" || t === "light") document.documentElement.setAttribute("data-theme", t);
} catch {}

// Çalışma zamanı değişimi
function applyTheme(next) {
  const root = document.documentElement;
  root.classList.add("theme-switching");
  root.setAttribute("data-theme", next);
  void root.offsetWidth;
  requestAnimationFrame(() => requestAnimationFrame(() => root.classList.remove("theme-switching")));
  try { localStorage.setItem("app_theme", next); } catch {}
}
```

---

## 3. Yüzey, Gölge ve Katman

`[GENEL]`

- **Mat-kadife kartlar:** Varsayılan yüzey `--card-face` + `1 px solid var(--card-edge)` + `--card-depth` kombinasyonudur. Hover yükseltmesi (`translateY(-2px)`) yalnız `(hover: hover) and (pointer: fine)` ortamında çalışır.
- **Ölçülü cam:** `backdrop-filter: saturate(180%) blur(18px)` yalnız yapışkan çubuklarda, pencere perdesinde ve kısa bildirim hapında kullanılır — kayan her akış kartına uygulanmaz. `pointer: coarse` cihazlarda bulanıklık kapanır ve opak `--bg-card` kullanılır.

### Gölge Değişkenleri

| Değişken | Açık | Koyu |
|---|---|---|
| `--card-depth` | `0 14px 30px -22px rgba(23,22,15,0.14)` | `0 18px 34px -24px rgba(0,0,0,0.65)` |
| `--card-depth-hover` | `0 22px 42px -22px rgba(23,22,15,0.22)` | `0 24px 44px -22px rgba(0,0,0,0.85)` |
| `--shadow-rest` | `0 1px 2px rgba(15,23,42,0.04)` | `0 1px 2px rgba(0,0,0,0.3)` |
| `--shadow-lift` | `0 1px 2px rgba(15,23,42,0.04), 0 8px 24px -6px rgba(15,23,42,0.10), 0 24px 48px -18px rgba(15,23,42,0.14)` | `0 1px 2px rgba(0,0,0,0.3), 0 10px 30px -8px rgba(0,0,0,0.55), inset 0 1px 0 rgba(255,255,255,0.04)` |

### Katman (`z-index`) Merdiveni

| Katman | Rol |
|---|---|
| `1–5` | Kart içi köşe rozetleri, ipuçları ve küçük tetikleyiciler |
| `10–30` | Satır içi açılır kutular, etiket menüleri, yapışkan ayar başlığı |
| `40` | Yapışkan masaüstü üst çubuk ve açılır menüler |
| `70` | Mobil alt menü çubuğu ve yüzen araçlar |
| `80` | Perde, pencere, alttan sayfa ve yandan çekmece |
| `90` | Kısa bildirim hapı (`toast`) |
| `100` | Okuma ilerleme çizgisi |
| `200` | İçeriğe atlama bağı ve kırpma katmanı |

---

## 4. Yazı Tipi

`[GENEL]` kurallar ve `[BRAND]` font eşleşmesi (öneri: başlıkta geometrik bir display grotesk, gövdede temiz bir hümanist sans; tam Türkçe karakter desteği ve `font-display: swap`).

| Rol | Aile | Mobil / Masaüstü | Kalınlık | Satır Yüksekliği | Harf Aralığı | Renk |
|---|---|---|---|---|---|---|
| Makale `h1` | Başlık | `1.4` / `1.875rem` | `700` | `1.32` | `-0.015em` | `--ink-primary` |
| Makale özeti | Gövde | `1.0625rem` | `400` | `1.6` / `1.7` | — | `--ink-secondary` |
| Makale gövde | Gövde | `1.0625rem` | `400` | `1.65` / `1.8` | — | `--ink-secondary` |
| Makale `h2` | Başlık | `1.25rem` | `600` | `1.4` | — | `--ink-primary` |
| Akış kart başlığı | Gövde / Başlık | `0.96875` / `1.125rem` | `600` | `1.45` / `1.35` | `-0.012em` | `--ink-primary` |
| Sıkışık başlık | Gövde / Başlık | `0.90625` / `1.0625rem` | `600` | `1.32` / `1.35` | `-0.012em` | `--ink-primary` |
| Akış özeti | Gövde | `0.96875` / `0.90625rem` | `400` | `1.5` / `1.55` | — | `--ink-secondary` |
| Yan kart `h2` | Başlık | `1rem` | `600` | `1.3` | — | `--ink-primary` |
| Meta satırı | Gövde | `0.72` / `0.8125rem` | `400` | `1.3` | — | `--ink-muted` |
| Görsel künye / rozet | Gövde | `0.6875rem` (`11 px`) | `600` | `1.2` | `0.02em` | `#F8FAFC` / `--ink-secondary` |
| Düğme | Gövde | `0.8125–0.9375rem` | `600` | `1–1.2` | — | `--on-accent` / `--ink-primary` |

- **Satır kırma ve ölçü:** Masaüstü `h1`/`h2` için `text-wrap: balance`, gövde paragrafları için `text-wrap: pretty; max-width: 65ch`. Dar telefonda (`≤640 px`) ve akış kartlarında `text-wrap: wrap; max-width: none; hyphens: none`.
- **Sayı ve Türkçe biçim (`tr-TR`):** Sayaç, sıra, fiyat ve tablolarda `font-variant-numeric: tabular-nums`. Virgül ondalık, nokta binlik, yüzde önde (`%42`), eksi `−` (`−%1,25`), para önde (`₺120`, `$24,50`).

---

## 5. Boşluk, Köşe ve Kırılmalar

`[GENEL]`

- **Boşluk ölçeği (px):** `2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 32`.
- **Köşe:** `--radius-card: 18px`, `--radius-media: 14px`, `--radius-pill: 999px`, avatar/yuvarlak simge düğmelerinde `50%`, küçük rozette `6–8px`, küçük görsel ve giriş kutularında `10–12px`.
- **Sınır:** Kartlarda `1 px solid var(--card-edge)`, ayırıcılarda `1 px solid var(--border-subtle)`.
- **Dokunma:** `pointer: coarse` ortamında giriş ve `select` alanları otomatik yakınlaştırmayı önlemek için `≥16 px` kalır; ana ve simge düğmeleri `44×44 px` (en az `40 px`).

### Kırılma Noktaları

| Aralık | Yerleşim davranışı |
|---|---|
| `≥1147 px` | Geniş 3 sütun; yan bilgi sütunları açık |
| `883–1146.98 px` | Ara 3 sütun (`64 px` sol simge şeridi, `260 px` sağ sütun) |
| `≤882.98 px` | Tek sütun mobil kabuk (`max-width: 660px`); opak yapışkan üst çubuk + yüzen alt hap menü |
| `≤640 px` | Dar telefon kenar payı (`6–12 px`), başlık doğal kırılım, kompakt okuyucu başlığı |

---

## 6. Yerleşim Şablonları

`[GENEL]`

| Düzen | `max-width` | Izgara | Dış dolgu | Yapışkan |
|---|---|---|---|---|
| Akış (`≥1147 px`) | `1412px` | `clamp(240px,22vw,316px) minmax(480px,1fr) clamp(240px,22vw,316px)` | `22px 24px 72px` | Sol `top: 22px`, sağ sütun ekrandan uzunsa alt kenara yapışır |
| Akış (`883–1146.98 px`) | `100%` | `64px minmax(480px,1fr) 260px` | `16px 16px 72px` | Yukarıdakiyle aynı |
| Mobil (`≤882.98 px`) | `660px` | `1fr` | `12px 14px calc(92px + env(safe-area-inset-bottom,0px))` | Üst çubuk `60 px` opak; alt hap menü `64 px` |
| Okuma / Detay | `720px` | `1fr` | `24px 32px 32px` (tel `10px 16px 24px`) | Üstte sabit `3 px` okuma ilerleme çizgisi |
| Giriş / Durum | `440px` / `420px` | Ortalı kart | `24px 16px` | Yok |

### Kopyalanabilir HTML + CSS: Akış Kartı

```html
<main class="stream">
  <header class="glass-bar topbar"><!-- Gezinme --></header>
  <article class="card feed-card">
    <figure class="card-media">
      <img src="/kapak.webp" alt="Kapak açıklaması" />
      <a class="corner-pill" href="/konu/teknoloji">Teknoloji</a>
    </figure>
    <h3 class="card-title"><a href="/yazi/ornek">Net ve doğrudan editoryal başlık</a></h3>
    <p class="card-summary">Haberin neden önemli olduğunu anlatan kısa özet satırı.</p>
    <div class="card-meta">Teknoloji · 12 dk önce · 2 dk okuma</div>
  </article>
</main>
```

```css
.stream { display: flex; flex-direction: column; gap: 18px; max-width: 680px; margin: 0 auto; }
.topbar { position: sticky; top: 22px; z-index: 40; padding: 8px 16px; }
.feed-card { display: flex; flex-direction: column; gap: 10px; padding: 16px 18px; }
.card-media { position: relative; aspect-ratio: 12 / 5; overflow: hidden; border-radius: var(--radius-media); background: var(--bg-subtle); }
.card-media img { width: 100%; height: 100%; object-fit: cover; display: block; }
.corner-pill { position: absolute; left: 8px; bottom: 8px; padding: 3px 9px; border-radius: var(--radius-pill); background: rgba(10, 12, 16, 0.74); color: #F8FAFC; font: 600 0.6875rem/1.2 var(--font-sans); }
.card-title { font: 600 1.125rem/1.35 var(--font-display); letter-spacing: -0.012em; color: var(--ink-primary); }
.card-summary { font: 400 0.90625rem/1.55 var(--font-sans); color: var(--ink-secondary); }
.card-meta { font: 400 0.8125rem/1.3 var(--font-sans); color: var(--ink-muted); font-variant-numeric: tabular-nums; }
@media (max-width: 882.98px) {
  .topbar { top: 0; min-height: 60px; }
  .card-media { aspect-ratio: 16 / 9; }
}
```

### Kopyalanabilir HTML + CSS: Makale Okuma Ekranı

```html
<div class="progress-bar" style="width: 35%"></div>
<article class="card reader">
  <nav class="reader-nav"><a href="/">← Akışa dön</a></nav>
  <h1 class="reader-title">Sakin okuma için tasarlanmış yüksek kontrastlı başlık</h1>
  <p class="reader-lead">Ana fikri hızlıca veren kısa giriş paragrafı.</p>
  <figure class="reader-hero"><img src="/kapak.webp" alt="Makale görseli" /><figcaption class="credit">Kaynak künyesi</figcaption></figure>
  <section class="highlights"><strong>Öne Çıkanlar</strong><ul><li>Her satırda tek net bilgi.</li></ul></section>
  <div class="prose"><h2>Bağlam</h2><p>Gövde metni masaüstünde satır başına en fazla 65 karakterde tutulur.</p></div>
</article>
```

```css
.progress-bar { position: fixed; top: 0; left: 0; height: 3px; background: var(--accent-main); z-index: 100; }
.reader { max-width: 720px; margin: 0 auto; padding: 24px 32px 32px; }
.reader-nav { padding-bottom: 16px; margin-bottom: 20px; border-bottom: 1px solid var(--border-subtle); font: 600 0.9375rem var(--font-display); }
.reader-title { font: 700 1.875rem/1.32 var(--font-display); letter-spacing: -0.015em; text-wrap: balance; margin-bottom: 14px; }
.reader-lead { font: 400 1.0625rem/1.7 var(--font-sans); color: var(--ink-secondary); max-width: 65ch; text-wrap: pretty; margin-bottom: 20px; }
.reader-hero { position: relative; border-radius: var(--radius-media); overflow: hidden; margin-bottom: 24px; }
.reader-hero img { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; display: block; }
.credit { position: absolute; left: 10px; bottom: 10px; max-width: calc(100% - 20px); padding: 3px 9px; border-radius: var(--radius-pill); background: rgba(10, 10, 8, 0.62); color: #FFFFFF; font: 600 0.6875rem var(--font-sans); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.highlights { margin-bottom: 24px; padding: 16px 18px; background: var(--bg-subtle); border-radius: 12px; display: grid; gap: 8px; }
.prose h2 { font: 600 1.25rem/1.4 var(--font-display); margin: 24px 0 10px; text-wrap: balance; }
.prose p { font: 400 var(--reader-font-size)/1.8 var(--font-sans); color: var(--ink-secondary); max-width: 65ch; margin-bottom: 16px; text-wrap: pretty; }
@media (max-width: 640px) {
  .reader { padding: 12px 16px 24px; }
  .reader-title { font-size: 1.4rem; text-wrap: wrap; }
  .reader-lead, .prose h2, .prose p { max-width: none; text-wrap: wrap; }
}
```

---

## 7. Simgeler ve Görseller

`[GENEL]`

- **Çizgi simgeler:** `viewBox="0 0 24 24"`, varsayılan `18×18 px`, `stroke: currentColor`, `stroke-width: 1.85`, yuvarlak uç/birleşim, `fill: none` (yalnız aktif beğeni/kayıt dolgulu). Dekoratif SVG'lere `aria-hidden="true"`, yalnız simgeli düğmelere `aria-label` ekle.
- **Görsel oranları:** Akış kartı `12:5` (mobil `16:9`), küçük resim `16:11`, haber kapağı `16:9`, avatar `50%` daire (`28–44 px`). Daima `object-fit: cover`.
- **Duyarlı yükleme:** `srcset`/`sizes` kullan, ilk ekran kapağını `fetchpriority="high"` ile yükle, açılmayan görselin kabını temizce gizle.
- **Künye:** Fotoğraf künyesini kapak görselinin sol altında tek satırda (`Çeken / Kaynak`) kısalt.

---

## 8. Bileşenler ve Katman Karar Tablosu

`[GENEL]`

| Yüzey | Ne zaman kullanılır | Kapanma ve odak |
|---|---|---|
| **Pencere (modal)** | Odaklı görev (giriş, paylaşım, oluşturma); arka donar | Perde tıkı, `Escape`, `×`; kaydırma kilitli, odak hapsi, açana dönüş, `220 ms` çıkış |
| **Alttan sayfa** | Telefon (`≤882.98 px`) filtre veya seçim listesi | Tutamaç `>70 px`, perde, seçim, `Escape`; kapalıyken `visibility: hidden` |
| **Satır içi kutu** | Ekranı karartmadan açılan filtre, sıralama veya görünüm seçici | Dışa tık, `Escape`, yeniden basma; sayfa kaydırılabilir |
| **Yandan çekmece** | Hesap menüsü veya mobil gezinme | Perde, `Escape`, `×`, kaydırarak kapatma |
| **Kısa bildirim (`toast`)** | Geçici işlem sonucu | `~2600 ms` sonra kapanır, `aria-live="polite"` |

### Temel Denetimler

- **Düğmeler:** Birincil (`.btn.btn-primary`), İkincil (`.btn`), Tehlike (`.btn.btn-danger`, `--danger-fill` + `#FFFFFF`).
- **Rozetler:** Nötr hap (`.badge`, `11 px`, `tabular-nums`); sıfır sayaç gizlenir.
- **Sayfalama:** `6 px` (`≤640 px` `5 px`) aralıklı numaralı haplar; aktif sayfa `aria-current="page"`.
- **Anahtarlar:** `role="switch"`, `38×22 px` iz (`18 px` topuz), açık dolgu `--ok-fill`, dokunmatikte `::after` ile geniş hedef.

---

## 9. İsteğe Bağlı Yönetim Paneli Kalıpları

`[GENEL]` (projede yönetim paneli yoksa bu bölüm atlanabilir)

- **İskelet:** Masaüstü `340px minmax(0,1fr)` yapışkan yan menü + ana içerik (`max-width: 1080px`); mobil `883 px` altında tam ekran menü / alt sayfa olarak ayrılır.
- **Tek amaçlı kartlar:** Her kart tek işi çözer (`18 px` köşe, `1 px` `--border-subtle`, `14px 16px` dolgu). Anahtar, `?` yardım baloncuğu, durum rozeti ve kart başlığı `Kaydet` düğmesi başlıkta durur. Kart içine kenarlıklı alt kutu koyma.
- **Dört kademeli onay:**
  1. *Anında:* Geri alınabilir anahtar, sabitleme, sıralama.
  2. *Yerel onay (`confirm`):* Çöpe atma, yayından kaldırma, kritik olmayan silme.
  3. *Satır içi seçim/kelime:* Kategori birleştirme, yedek geri yükleme.
  4. *Şifre kapısı:* Kalıcı silme ve gizli değerleri gösterme.
- **Duyarlı tablolar:** `tabular-nums` kullanan grid satırları, yapışkan başlık, `/` arama kısayolu ve `760 px` altında 2–3 satırlık kart görünümüne geçiş.
- **KPI kutuları:** `grid-template-columns: repeat(auto-fit, minmax(130px, 1fr))`, `28 px` tabular değer, `13 px` etiket.

---

## 10. Hareket ve Hareket Azaltma

`[GENEL]`

| Eğri | Değer | Tipik süre | Kullanım |
|---|---|---|---|
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | `150–200 ms` | Renk, hover, arama, basma tepkisi |
| `--spring` | `cubic-bezier(0.2, 0.9, 0.25, 1)` | `360–520 ms` | Pencere, bildirim, sıçrama |
| `--glide` | `cubic-bezier(0.22, 1, 0.36, 1)` | `180–560 ms` | Kart yükseltme, kapanış, sekme çizgisi, tema açılışı |

- Basma tepkisi düğmeyi hafifçe küçültür (masaüstü `scale(0.965)`, dokunmatik `scale(0.94)`, `90 ms`).
- Pencere yumuşak girer (`260–460 ms`), daha hızlı çıkar (`220 ms`).
- Kaydırmada belirme hafif tutulur (`translateY(8px) → 0`, en fazla `120 ms` kademe) ve `prefers-reduced-motion: reduce` tüm süreleri `0.01ms` değerine indirir.

---

## 11. Durumlar ve Erişilebilirlik

`[GENEL]`

| Durum | Kural |
|---|---|
| **Yükleniyor** | Son görsel oranına eşit ışıltılı yer tutucu; düğme `disabled` + `aria-busy="true"` |
| **Boş** | Tek sakin cümle + en çok bir sıfırlama/eylem düğmesi; ilgisiz boş bölüm gizlenir |
| **Hata** | Ortalı durum kartı (`role="alert"`), tek dolu yeniden dene düğmesi + ikincil ana sayfa bağı; form hatası çözülene dek kalır |
| **Kırık görsel** | Asıl URL'yi dene ya da görsel kabını temizce gizle |

### Teslim Öncesi Kontrol Listesi

- [ ] `390`, `768`, `1024`, `1280` ve `1440 px` genişliklerinde `0 px` yatay taşma.
- [ ] Açık ve koyu temada kontrast doğrulaması (`≥4,5:1` normal, `≥3:1` büyük/simge).
- [ ] Metin alanları dahil her denetimde görünür iç `:focus-visible` halkası.
- [ ] Dokunmatikte ana/simge hedefi `≥44 px` (min `40 px`), giriş alanları `≥16 px`.
- [ ] `11 px` altında yazı yok, doğru başlık sırası (`h1 → h2 → h3`), toast için `aria-live="polite"`, hata için `role="alert"`.
- [ ] `prefers-reduced-motion: reduce` hareketleri temizce durdurur.

---

## 12. Arayüz Yazı Dili

`[GENEL]` yapı, `[MARKA]` ses tonu ve hitap.

- **Sadelik:** Kısa, doğrudan ve teknik jargondan uzak Türkçe. Alt alta gereksiz alt başlık dizme.
- **Harf düzeni:** Kategori ve sayfa adları **Title Case** (`Teknoloji`, `Çok Okunanlar`); düğme, bağlantı ve açıklamalar **cümle düzeni** (`Giriş yap`, `Akışa dön`, `Yeniden dene`).
- **Tutarlı hitap:** Tek bir hitap seç (**sen** veya **siz**) ve tüm boş durum, hata ve düğme metinlerinde koru.
- **Kalıplar:** Eylemde fiil (`Kaydet`, `Gönder`, `Yayınla`, `Sil`), yüklenirken dürüst durum (`Kaydediliyor…`), boş durumda `"Bu kategoride henüz içerik yok."`, hatada `"Bir şeyler ters gitti. Birazdan yeniden dene."`

---

## 13. Bu Şablonu Kendi Markana Uyarlama

`[GENEL]`

`DESIGN.md` veya `DESIGN.tr.md` dosyasını ekibine ya da yapay zekâ yardımcısına vermeden önce bu 8 soruyu yanıtla:

1. Marka adı, alan adı ve tam yazım biçimi?
2. Varsayılan tema (açık/koyu) ve zemin sıcaklığı (sıcak kâğıt mı, soğuk gri mi)?
3. Ana vurgu rengi + doğrulanmış açık/koyu yazı rengi?
4. Başlık ve gövde font eşleşmesi (tam Türkçe karakter desteğiyle)?
5. Ses tonu (3 sıfat + "sen" / "siz" hitabı)?
6. Çoklu kategori renk paleti gerekli mi; kaç çift?
7. Yüzen çubuklarda buzlu cam istiyor musun, yoksa her yerde düz yüzey mi?
8. Kırılma noktaları ve azami içerik genişliği?

### Yapay Zekâya Verilecek Hazır İstem

```text
Bu DESIGN.tr.md ve starter.css şablonunu projeme uyarla.
- Tüm [GENEL] kurallarını koru (boşluk ölçeği, ≥11px yazı tabanı, WCAG kontrast, 44px dokunma hedefleri, iç odak halkası, prefers-reduced-motion).
- Tüm [MARKA] değişkenlerini aşağıdaki yanıtlarımla değiştir ve açık/koyu kontrastı (≥4,5:1 normal, ≥3:1 büyük/simge) doğrula.
- Yeni her ekranı starter.css değişkenleri ve bileşenleriyle oluştur.

Yanıtlarım:
1) Marka / alan: ...
2) Tema / zemin: ...
3) Vurgu rengi (açık/koyu): ...
4) Başlık ve gövde fontları: ...
5) Ses tonu ve hitap: ...
6) Kategori paleti: ...
7) Cam yüzeyler: ...
8) Kırılma / azami genişlik: ...
```

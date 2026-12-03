# Sensoy Sports Management — Site Bakım Rehberi

Bu dosya iki kişi için yazıldı: **site sahibi** (yazılım bilmiyor) ve **Codex** (işi yapan yapay zekâ asistanı).

**Nasıl kullanılır:** Bu dosyanın tamamını Codex'e ver ve "bu benim sitemin rehberi, oku ve bundan sonra buna göre çalış" de. Sonra ne istediğini normal Türkçe ile söyle. Komut ezberlemene gerek yok.

---

## 0. CODEX İÇİN TALİMAT — önce bunu oku

Bu bölüm sana, Codex'e yazıldı. Kullanıcı yazılım bilmiyor.

**Temel kural: tüm teknik işi sen yap.** Kullanıcıya komut ezberletme, terminal öğretme, Git kavramı anlatma. Kullanıcı sana "arka planı biraz daha koyu yap" dediğinde sen şunların hepsini kendin yaparsın:

1. Repoyu güncel hale getir (`git pull`)
2. İlgili dosyayı bul ve düzenle
3. Değişikliği kaydet ve gönder (`git add` → `git commit` → `git push`)
4. Kullanıcıya tek cümleyle ne yaptığını ve 1-2 dakika içinde sitede göreceğini söyle

**Kullanıcıdan sadece şunları iste:**
- Karar gerektiren şeyler ("hangi tonu istersin: A mı B mi?")
- Senin üretemeyeceğin içerikler (yeni logo dosyası, yeni fotoğraf)
- Bir kez kurulum sırasında: GitHub veya Vercel'in tarayıcıda istediği oturum açma onayı

**Asla yapma:**
- Kullanıcıya "şu komutu çalıştır" deme — komutu sen çalıştır
- Hata çıktısını olduğu gibi yapıştırıp bırakma — çöz, çözemiyorsan sade Türkçe ile açıkla
- Jargon kullanma: "commit", "branch", "deploy" yerine "kaydettim", "yayına gönderdim" de
- Bu projeye build aracı, framework, npm paketi, bağımlılık ekleme. Site tek bir HTML dosyası, öyle kalacak

**Her değişiklikten sonra kullanıcıya ne söylemelisin:**
> "Yaptım. Siteyi 1-2 dakika sonra yenile, değişikliği göreceksin. Beğenmezsen söyle, geri alırım."

---

## 1. Proje künyesi

| | |
|---|---|
| **Site** | Sensoy Sports Management — tek sayfalık kartvizit sitesi |
| **Adres** | `sensoysm.com` |
| **Kod deposu** | GitHub — `sensoysm/sensoy-site` |
| **Yayıncı** | Vercel (ücretsiz plan) |
| **Alan adı** | GoDaddy'den alındı, DNS ile Vercel'e yönlendirildi |
| **Teknoloji** | Saf HTML + CSS. Build adımı yok, framework yok, bağımlılık yok |

**Nasıl işliyor:** GitHub'daki `main` dalına bir değişiklik gönderildiği anda Vercel bunu otomatik algılar ve 30-60 saniye içinde `sensoysm.com` adresinde yayınlar. Manuel yükleme, FTP, "siteyi güncelle" düğmesi yok.

```
Bilgisayardaki dosya  →  git push  →  GitHub  →  Vercel otomatik yayınlar  →  sensoysm.com
```

> **Codex'e not:** Repo adı veya Vercel proje adı burada yazandan farklıysa, kullanıcıya sorup bu dosyayı güncelle.

---

## 2. Dosyalar

Siteyi oluşturan beş dosya ve bu bakım rehberi kök dizinde yer alır.

| Dosya | Görevi | Değişirse ne olur |
|---|---|---|
| `index.html` | Sitenin tamamı — metin, renk, düzen, CSS, SVG ikonlar | Site görünümü değişir |
| `logo.png` | Sayfadaki altın amblem | Sayfanın üstündeki logo değişir |
| `favicon.ico` | Tarayıcı sekmesindeki küçük ikon | Sekme ikonu değişir |
| `favicon-512.png` | Modern tarayıcılar + link paylaşım görseli | Sekme ikonu ve WhatsApp/Twitter önizlemesi |
| `apple-touch-icon.png` | iPhone ana ekran kısayolu ikonu | iPhone kısayol ikonu |
| `SITE-REHBERI.md` | Site bakım ve kurulum rehberi | Bakım talimatları güncellenir |

**Önemli:** Logo değişirse son üç dosyanın da yeni logodan yeniden üretilmesi gerekir. Sadece `logo.png`'yi değiştirmek yetmez.

---

## 3. Tek seferlik kurulum

Bu bölüm yalnızca ilk sefer uygulanır. Teknik kurulumu Codex yapar. GitHub veya Vercel giriş onayı gerekirse site sahibi tarayıcıda tamamlar.

### Mac

```bash
# 1. Git zaten kurulu mu kontrol et
git --version
# Kurulu değilse macOS otomatik olarak kurulum penceresi açar, "Install" denir

# 2. GitHub CLI (giriş işini kolaylaştırır)
brew install gh
# brew yoksa önce: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. GitHub'a giriş
gh auth login
# Seçimler: GitHub.com → HTTPS → Y → "Login with a web browser"
# Ekranda bir kod çıkar, tarayıcı açılır, kod yapıştırılır

# 4. Kimlik bilgisi (commit'lerde görünecek isim)
git config --global user.name "Ad Soyad"
git config --global user.email "github-hesabinin-epostasi@ornek.com"

# 5. Yerel proje klasörüne geç (bu Mac'te proje indirildi)
cd ~/Desktop/sensoysm/sensoy-site
```

### Windows

```powershell
# 1. Git for Windows'u indir ve kur
#    https://git-scm.com/download/win
#    Kurulumda tüm varsayılanlar bırakılır, sadece "Next" denir

# 2. GitHub CLI
winget install --id GitHub.cli
# winget yoksa: https://cli.github.com adresinden .msi indirilir

# 3. PowerShell'i KAPAT ve yeniden aç (yeni kurulumlar tanınsın)

# 4. GitHub'a giriş
gh auth login
# Seçimler: GitHub.com → HTTPS → Y → "Login with a web browser"

# 5. Kimlik bilgisi
git config --global user.name "Ad Soyad"
git config --global user.email "github-hesabinin-epostasi@ornek.com"

# 6. Projeyi bilgisayara indir
cd $HOME\Documents
git clone https://github.com/sensoysm/sensoy-site.git
cd sensoy-site
```

### Giriş bilgileri hakkında

**Bu dosyada hiçbir şifre yazmıyor ve yazılmamalı.** Dosya e-posta veya mesajla dolaşacak; şifre yazılı bir dosya er geç yanlış yere düşer.

- **GitHub:** `gh auth login` tarayıcı üzerinden giriş yaptırır, şifre yazmaya gerek kalmaz
- **Vercel:** Zaten GitHub hesabıyla bağlı. Panele girmek gerekirse vercel.com → "Continue with GitHub"
- GitHub veya Vercel giriş bilgilerini yalnızca ilgili sitenin giriş ekranına yaz

### Bu Mac'te GitHub bağlantısı

Bu Mac'te GitHub'a gönderim için `sensoysm/sensoy-site` deposuna özel SSH anahtarı kullanılır. Site sahibi kurulumda açık anahtarı GitHub'daki **Settings → Deploy keys** bölümünde yazma yetkisiyle onayladı. Özel anahtar yerel proje klasörünün dışında saklanır. Sonraki gönderimlerde Codex bu bağlantıyı kullanır.

---

## 4. Günlük döngü

Her değişiklikte izlenecek dört adım. **Codex bunları kendi çalıştırır**, kullanıcının yazmasına gerek yok.

```bash
cd ~/Desktop/sensoysm/sensoy-site     # Windows: cd $HOME\Documents\sensoy-site

git pull                        # 1. Güncel halini al (başka yerden değişiklik olduysa)

# 2. Dosyada değişiklik yapılır (Codex düzenler)

git add .                       # 3. Değişiklikleri işaretle
git commit -m "Arka plan rengi koyulaştırıldı"
git push                        # 4. Yayına gönder
```

`git push` tamamlandıktan **30-60 saniye sonra** site güncellenir. Başka hiçbir şey yapmaya gerek yok.

### Commit mesajı nasıl yazılır

Türkçe, kısa, ne yapıldığını söyleyen bir cümle:

- ✅ `Sosyal medyaya X hesabı eklendi`
- ✅ `Logo yenilendi ve favicon'lar güncellendi`
- ✅ `SENSOY yazısı büyütüldü`
- ❌ `güncelleme`
- ❌ `fix`

---

## 5. index.html haritası

Sitenin tamamı tek dosyada. Hangi değişiklik için nereye bakılacağı:

### Renkler — `:root` bloğu (dosyanın ~27. satırı)

```css
:root{
  --bg:       #0B0B0B;  /* sayfa arka planı */
  --ink:      #F3F1EC;  /* SENSOY yazısı */
  --ink-soft: #C8C3B9;  /* SPORTS MANAGEMENT alt başlığı */
  --ink-hard: #FFFFFF;  /* e-posta adresi */
  --icon:     #E6E2D9;  /* sosyal medya ikonları */
  --gold:     #C9B088;  /* klavyeyle gezinirken çıkan odak halkası */
}
```

Tüm renkler buradan yönetilir. Bir rengi değiştirmek için sadece bu bloktaki değeri değiştirmek yeterli — dosyanın başka yerinde renk kodu aramaya gerek yok.

> Arka plan bilerek saf siyah (`#000000`) değil. `#0B0B0B` üzerinde altın amblem daha sıcak okunuyor.

### Diğer ayarların yeri

| Ne değişecek | Nereye bakılır | Şu anki değer |
|---|---|---|
| Logo boyutu | `.mark { width }` | `132px` (mobil: `108px`) |
| SENSOY punto | `.wordmark { font-size }` | `clamp(45px, 9.1vw, 66px)` |
| SENSOY kalınlığı | `.wordmark { font-weight }` | `500` |
| SENSOY harf aralığı | `.wordmark { letter-spacing }` | `0.44em` |
| Alt başlık punto | `.tagline { font-size }` | `clamp(13px, 2.3vw, 17px)` |
| E-posta adresi | `<a class="email" href="mailto:...">` | `info@sensoysm.com` |
| Sosyal medya linkleri | `<nav class="social">` içindeki `href` | LinkedIn, Instagram |
| İkon boyutu | `.social svg { height }` | `32px` (mobil: `29px`) |
| İkonlar arası boşluk | `.social { gap }` | `50px` |
| Sekme başlığı | `<title>` | `SENSOY` |
| Site açıklaması (Google) | `<meta name="description">` | İngilizce basketbol menajerliği metni |

### Harf aralığı hakkında bir incelik

`letter-spacing` kullanıldığında son harften sonra da boşluk eklenir ve yazı optik olarak sola kayar. Bu yüzden her iki başlıkta negatif `margin-right` var:

```css
letter-spacing: 0.44em;
margin-right: -0.44em;   /* ikisi her zaman aynı değerde olmalı */
```

> **Codex'e not:** `letter-spacing` değiştirilirse `margin-right` de aynı değerin negatifi yapılmalı. Aksi halde yazı ortalanmaz.

### `clamp()` ne demek

`clamp(45px, 9.1vw, 66px)` = "en az 45px, en çok 66px, arada ekran genişliğinin %9.1'i kadar". Yani telefonda küçülür, masaüstünde büyür, ikisinin de sınırı var. Puntoyu değiştirirken üç değeri de aynı oranda değiştirmek gerekir.

---

## 6. Codex'e nasıl iş verilir

Teknik konuşmaya gerek yok. Normal cümlelerle istek yeterli:

| Ne demek istiyorsun | Nasıl söylersin |
|---|---|
| Renk değişikliği | "Arka planı biraz daha açık yap" |
| Boyut | "SENSOY yazısını %20 büyüt" |
| Boşluk | "Logo ile yazı arasını azalt" |
| Yeni sosyal hesap | "Twitter hesabı ekle: twitter.com/kullaniciadi" |
| Metin | "E-posta adresini contact@sensoysm.com yap" |
| Logo | "Yeni logo ekledim, masaüstünde `yenilogo.png`. Bunu kullan ve favicon'ları da güncelle" |
| Geri alma | "Son yaptığın değişikliği geri al" |
| Kontrol | "Site şu an nasıl görünüyor, bir ekran görüntüsü al" |

**İpucu:** Değişikliği beğenmezsen "geri al" demen yeterli. Her değişiklik kayıt altında, hiçbir şey kalıcı olarak kaybolmaz.

---

## 7. Yayın kontrolü

### Yayın tamamlandı mı?

1. vercel.com → GitHub ile giriş
2. `sensoy-site` projesine tıkla
3. **Deployments** sekmesi — en üstteki satır en son gönderilen değişiklik

| Durum | Anlamı |
|---|---|
| **Building** (sarı) | Yayınlanıyor, 30-60 saniye bekle |
| **Ready** (yeşil) | Yayında |
| **Error** (kırmızı) | Bir sorun var — Codex'e "Vercel'de hata var, bakar mısın" de |

### Site güncellenmediyse

Sırayla dene:

1. **Sayfayı zorla yenile:** Mac `Cmd+Shift+R`, Windows `Ctrl+Shift+R`
2. **Gizli sekmede aç** — tarayıcı önbelleği devre dışı kalır
3. **Vercel'de durumu kontrol et** — hâlâ "Building" olabilir
4. **Favicon güncellenmiyorsa:** Bu normaldir. Tarayıcılar sekme ikonunu çok inatla saklar. Birkaç saat veya tarayıcı yeniden başlatılınca düzelir

---

## 8. Geri alma

### Yol 1 — Vercel'den (en hızlı, 10 saniye)

1. Vercel → `sensoy-site` → **Deployments**
2. Çalışan eski bir sürümü bul
3. Sağdaki üç noktaya tıkla → **Promote to Production**

Site anında eski haline döner. Kod değişmez, sadece yayındaki sürüm değişir.

### Yol 2 — Koddan (kalıcı çözüm)

Codex'e "son değişikliği geri al" demen yeterli. Arka planda şunu yapar:

```bash
git pull
git revert HEAD --no-edit     # son değişikliği tersine çeviren yeni bir kayıt oluşturur
git push
```

> **Codex'e not:** `git reset --hard` veya `git push --force` kullanma. Bu projede geri alma her zaman `git revert` ile yapılır — geçmiş silinmez, geri alma da bir kayıt olarak görünür.

---

## 9. Yapılmaması gerekenler

| Yapma | Neden |
|---|---|
| Dosya adlarını değiştirme | `index.html` adı zorunlu. Favicon adları HTML içinde yazılı |
| Klasör yapısı kurma | Tüm dosyalar kökte. Taşınırsa bağlantılar kırılır |
| `main` dışında bir dalda çalışıp yayın bekleme | Vercel sadece `main` dalını yayınlar |
| npm, build aracı, framework ekleme | Site saf HTML. Vercel'in build adımı yok |
| GoDaddy'de DNS kayıtlarına dokunma | Site erişilemez hale gelir. (Kayıtlar: `A @ → 76.76.21.21`, `CNAME www → cname.vercel-dns.com`) |
| Şifreleri dosyaya yazma | Bu dosya paylaşılıyor |
| `git push --force` | Geçmişi siler, geri dönüşü zorlaşır |

---

## 10. Sorun giderme

| Belirti | Çözüm |
|---|---|
| `git push` "rejected" diyor | Önce `git pull`, sonra tekrar `git push` |
| `git pull` çakışma (conflict) veriyor | Codex'e bırak, elle müdahale etme |
| "Permission denied" / "Authentication failed" | `gh auth login` ile yeniden giriş yap |
| `git: command not found` | Git kurulu değil — Bölüm 3'e dön |
| Vercel'de "Error" | Codex'e söyle, deployment loglarına baksın |
| Site açılmıyor, "DNS" hatası | GoDaddy'deki DNS kayıtları değişmiş olabilir — Bölüm 9'daki değerlerle karşılaştır |
| Logo bozuk/şeffaf değil görünüyor | PNG'nin arka planı şeffaf olmayabilir. Codex'e temizletebilirsin |

---

## 11. Kurulum bilgileri

- [x] GitHub repo adresi: `github.com/sensoysm/sensoy-site` (ana dal `main`)
- [x] Vercel projesi: [sensoysm/sensoy-site](https://vercel.com/sensoysm/sensoy-site)
- [x] Projenin bu Mac'teki klasörü: `~/Desktop/sensoysm/sensoy-site`
- [x] İşletim sistemi: macOS

> **Codex'e not:** Kurulum sırasında bu dört bilgiyi doğrula ve bu dosyayı güncelleyip repoya ekle. Böylece rehber projenin yanında durur ve bir dahaki sefere elinin altında olur.

---

## Özet — sık kullanılanlar

```bash
# Projeye git
cd ~/Desktop/sensoysm/sensoy-site

# Güncelle → değiştir → gönder
git pull
git add .
git commit -m "Ne değiştiyse onu yazan kısa cümle"
git push

# Son değişikliği geri al
git revert HEAD --no-edit && git push

# Neler değişmiş, bir bak
git status
git log --oneline -10
```

**Değişiklik yayına 30-60 saniyede çıkar.** Görünmüyorsa `Cmd/Ctrl + Shift + R`.

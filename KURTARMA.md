# Kurtarma rehberi — cihazın bozulursa ne yapacaksın

Bu dosyada **şifre yok**. Şifreleri bir şifre yöneticisinde (ya da kâğıtta, güvenli bir yerde) tut.

## Siten güvende mi?

Evet. Sitenin tamamı (yazılar, fotoğraflar, video, PDF'ler, ayarlar ve **tüm değişiklik geçmişi**) GitHub'da duruyor:
`https://github.com/ebru-cakmakk/ebru-cakmakk.github.io`

Bilgisayarın ya da telefonun bozulsa bile site yayında kalır. Yeni bir cihazdan GitHub'a girmen yeterli.

## Hesapların ve nerede oldukları

| Ne | Nerede | Kurtarma için gerekenler |
|---|---|---|
| Site dosyaları | GitHub (ebru-cakmakk) | GitHub şifren + iki adımlı doğrulama kodların |
| Site düzenleme paneli | app.pagescms.org | GitHub ile giriş yapılır, ayrı şifre yok |
| Alan adı (ebbylumi.com) | İHS (ihs.com.tr), yıllık yenileme | İHS hesabın. **Alan adı bitiş tarihi: 28.11.2027** |
| E-posta | Proton (ebbylumi@proton.me) | Proton şifren ve kurtarma ifaden |
| Instagram, TikTok | @ebbylumi | Hesap şifreleri |
| Linktree | Linktree hesabın | Hesap şifren |

## Şimdi yapman gerekenler (bir kerelik)

1. **GitHub kurtarma kodlarını indir:** GitHub → Settings → Password and authentication → "Recovery codes". Bir yere yaz ya da yazdır. Telefonun bozulursa hesabına bu kodlarla girersin.
2. **Proton kurtarma ifadesini kaydet** (Proton ayarlarında "Recovery"). Bu olmadan şifreni unutursan postana bir daha giremezsin.
3. **Şifre yöneticisi kullan** (örneğin Proton Pass, Bitwarden). Tüm şifreler tek yerde, yedekli.
4. **İHS alan adı yenilemesini aç:** Otomatik ödemeyi etkinleştir ya da 28 Kasım 2027'den önce takvime hatırlatma koy. Alan adı biterse site açılmaz.

## Orijinal fotoğraflar ve videolar

Depodaki fotoğraflar küçültülmüş (uzun kenar 2200 px). **Tam çözünürlüklü orijinalleri ve ham videoları GitHub'da yok.** Bunları en az iki yerde sakla (harici disk + bulut, ör. Google Drive ya da iCloud). Kartvizit tasarım dosyalarını da aynı şekilde.

## Siteyi kendi bilgisayarına yedekleme (ayda bir)

Şu adresi tarayıcıda aç, ZIP olarak iner (tüm site dosyaları):
`https://github.com/ebru-cakmakk/ebru-cakmakk.github.io/archive/refs/heads/main.zip`

Bu ZIP'i bir yedek diskine ya da buluta koy.

## Yeni cihazdan devam etmek

1. github.com'a gir (şifre + kurtarma kodu).
2. app.pagescms.org'a "GitHub ile giriş" yap, siteyi oradan düzenlemeye devam edersin.
3. Claude ile çalışacaksan yeni sohbette depoyu göster, `CLAUDE.md` dosyasından her şeyi okur.

## Bir şey bozulursa

- **Site bozuldu / yanlış bir şey yayınlandı:** GitHub → depo → "Commits" → bozulmadan önceki sürümü bul → "Revert". Geçmiş değişiklikler silinmez.
- **Site açılmıyor:** Önce alan adının süresi dolmamış mı bak (İHS), sonra GitHub → Settings → Pages sayfasında hata var mı.
- **GitHub hesabına giremiyorsun:** Kurtarma kodlarını kullan, olmazsa GitHub Support'a yaz.

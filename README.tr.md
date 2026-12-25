# Codex Pusula

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/codex-pusula-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/codex-pusula-releases/issues/new/choose)

Windows’ta Codex kullanım haklarını ve yenilenme saatlerini izle. Kişisel hesapların arasında geçiş yap ve seçtiğin sohbetleri şifreli metin yedeğine aktar.

**[Windows x64 kurucu · 0.5.6](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.5.6/Codex-Pusula-0.5.6-Windows-x64-Setup.exe)** · [Taşınabilir ZIP](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.5.6/Codex-Pusula-0.5.6-Windows-x64.zip) · [Sürüm notları](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/tag/v0.5.6) · [SHA-256](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.5.6/SHA256SUMS.txt)

Windows uygulaması dijital imza taşımıyor. Yeni sürümlerden haberdar olmak için GitHub’da **Watch → Custom → Releases** seçeneğini işaretle.

<img src="assets/limits-tr.png" width="780" alt="Örnek hesaplarla uygulama ekranı" />

## Windows x64 kurulumu

1. Eski Pusula açıksa **Çıkış**’a bas. Başlat menüsü, masaüstü kısayolu ve güncellemeler için kurucuyu çalıştır. Taşınabilir sürüm için ZIP’i çıkarıp `Codex-Pusula.exe` dosyasını aç.
2. Microsoft Edge WebView2 Runtime gerekir. Dil seçimi sağ üsttedir. Windows ile tepside başlatmayı **Ayarlar** bölümünden açabilirsin.
3. Kullanım bilgileri için Codex’te oturum aç. Pusula, Codex ile gelen CLI’ı veya PATH üzerindeki `codex.exe` dosyasını kullanır.

**Ayarlar → Güncellemeleri otomatik denetle** varsayılan olarak açıktır. Pusula açılıştan 15 saniye sonra ve altı saatte bir GitHub’ı kontrol eder. Bir hata olursa önce 5, ardından 30 dakika sonra tekrar dener. Kurulu kopya doğrulanan paketi **Çıkış** sırasında veya **Şimdi güncelle** ile kurar. X yalnızca pencereyi gizler. Taşınabilir ZIP sürümü bildirim gösterir. Kurucu, GitHub’daki SHA-256 değeriyle doğrulanır. GitHub’a sohbet veya hesap bilgisi gönderilmez.

### Windows’ta WebView2

Uygulama ilk açılışta Microsoft Edge WebView2 Runtime’ı denetler. Kullanılabilir bir sürüm varsa kurulum ve indirme adımlarını atlar. Eksikse onayını ister, Microsoft’un küçük kurucusunu indirip dijital imzasını doğrular. Kurulum bitince kendiliğinden açılır. WebView2 için WinGet gerekmez.

İnternet bağlantısı olmayan bir PC için [Microsoft’un tam x64 kurucusunu](https://go.microsoft.com/fwlink/?linkid=2124701) başka bir bilgisayarda indir, taşı ve çalıştır. Sonra uygulamayı yeniden aç.

## Hesap havuzu

**0.5.6** · Kota hatasından sonra 10 saniyeden fazla bekleyip yalnızca “devam et” yazdıysan ve bu istek de kotaya takıldıysa Pusula, kuyruk boşken doğrulanmış sohbete hesap değişiminden sonra tek bir devam komutu gönderebilir. Yazdığın isteği ayrıca göndermez.

**0.5.5** · Otomatik algılama açıksa Pusula, kota yüzünden duran tek bir sohbeti doğruladığında yeni hesaptan o sohbete bir kez devam komutu gönderir. Bekleyen mesaj gerekmez. Sohbet hesaba özel kuyruk listesinde görünmese bile son işlem doğrudan kontrol edilir.

**Genel bakış → Hesap havuzu** bölümünde aktif oturum üstte kalır. Kayıtlı kişisel hesapların limitlerini geçiş yapmadan karşılaştırabilirsin. **Yenile** her hesabı ayrı Codex profilinde kontrol eder. Havuzda kalan yüzdeler, yerel yenilenme saatleri ve son ölçüm görünür. Kontrol başarısız olursa **Önceki ölçüm** etiketi eski veriyi belirtir. **Kapat ve geç** sonrasında Codex tepside kalırsa 60 saniye içinde tepsiden çıkış yap ve ayrı CLI oturumlarını kapat. Beklerken geçişi iptal edebilirsin. Pusula kapandığında bu ölçümler silinir. Üç veya daha fazla alternatif hesap listelendiğinde arama alanı açılır.

**Hesap ekle** ile her kişisel hesaba bir defa tarayıcıdan giriş yap. Yerel modda ekleme aktif hesabı değiştirmez. Geçiş yapmak için Codex masaüstü ve CLI oturumlarını kapat, **Geç** düğmesi etkinleşince tıkla ve doğrulamanın ardından Codex’i aç. Oturum süresi dolarsa tekrar giriş gerekebilir.

**Oto geçiş** varsayılan olarak kapalıdır. İki veya daha fazla yerel kişisel hesapla açtığında Pusula, yaklaşık 90 saniyede bir etkin hesabı kontrol eder. Kota gerçekten tükendiyse yeni ölçümle kullanım hakkı doğrulanan ilk kayıtlı hesabı seçer. Pusula açık kalmalı. **Geçişte Codex’i kapatıp aç** seçeneği, Windows Yeniden Başlatma Yöneticisi üzerinden doğrulanmış tek Codex masaüstü işleminden çıkmasını ister. Pusula, Codex ve CLI oturumları tamamen kapanmadan hesap değiştirmez. Otomatik kapatma için yakın zamanda kota nedeniyle duran bir işlem gerekir. Kapanmayan pencere, başka CLI oturumları veya belirsiz durumlar geçişi bekletebilir. Uygulama zorla kapatılmaz. Geçişten sonra Windows’tan Codex’i açması istenir.

Pusula kotanın dolduğunu izlerken **Geç** düğmesini kendin kullansan da son bir saat içinde kota yüzünden duran tek bir sohbet doğrulanırsa otomatik algılama önce o sohbeti sürdürür. Hedef olarak yalnızca seçtiğin hesap kullanılır. Pusula kapalıyken duran eski işler kendiliğinden başlatılmaz.

**Oto geçiş → Bekleyen mesajları sırayla gönder** seçeneği varsayılan olarak kapalıdır. Açarsan Pusula, elle veya otomatik yerel hesap geçişinden önce Codex Desktop kuyruğunu kontrol eder. Otomatik devam için doğrulanan bir sohbet varsa yalnızca o sohbete bakar ve önce yarım kalan işi sürdürür. Elle geçişte tek bir sohbetin kuyruğu varsa göndermeye başlar. Hesap eklemek gönderim başlatmaz.

Pusula açık, Codex masaüstü ve diğer CLI oturumları kapalı kalsın. Yeni hesabın kullanım hakkı, proje, son işlem ve kuyruk sırası doğrulandıktan sonra Codex kendi kuyruğunu işler. İlerleme hesap havuzunda görünür. Yeniden açma etkinse Codex kuyruk işlemi bitince açılır. Yeni hesap geçmişi ve mesajları kullanır, kota harcayabilir ve proje dosyalarını değiştirebilir. Taslaklar gönderilmez.

**Hesap havuzu → Son geçiş** bölümünde devam isteğinin ve her mesajın durumunu ayrı ayrı görebilirsin. Pusula, işlenen mesajların kimliklerini ve tamamlanma sırasını Codex kayıtlarından doğrular. Sohbet Git deposu dışında da sürdürülebilir. Codex’in mevcut izin kuralları geçerlidir.

**Oto geçiş** altında otomatik devam ve kuyruk gönderimi birlikte açıksa, Pusula aynı sohbette peş peşe kota hatası almış metin mesajlarını da kurtarmayı dener. Önce yarım kalan iş sürer, ardından doğrulanan metinler ve hâlâ bekleyen mesajlar sırayla işlenir. Bu işlem yeni hesabın kotasını ve sohbet geçmişini kullanabilir, proje dosyalarını değiştirebilir. Kuyruk kontrolü için Pusula bellekte kısa özet değerleri tutar. Mesajlar Codex’in kendi yerel kayıtlarında kalır.

Deneysel Codex kuyruk desteği gerekir. En fazla 100 bekleyen mesaj kontrol edilir. Geçmişten kurtarma yalnızca kimliği doğrulanmış, araç çalıştırmamış ve yanıt üretmemiş metinlerle sınırlıdır. Belirsiz sonuçlarda Pusula otomatik tekrar denemez veya izin vermez. Codex kendi kuyruğunda bir hata sonrasında ilerleyebilir. Yeniden göndermeden önce sohbeti kontrol et.

**Oto geçiş → Geçişten sonra sohbete devam et → Kota nedeniyle duran sohbeti algıla** seçeneğini bir kez kaydet. Pusula açıkken aynı hesabın önce kullanılabilir olduğunu, ardından kotasının dolduğunu doğrular. Son bir saat içinde kota hatasıyla durmuş tek bir güncel Codex Desktop sohbetini bulursa geçişten sonra aynı projede Codex uygulama sunucusuyla bir kez devam etmeyi dener. Sohbeti her seferinde seçmen gerekmez.

Başka bir iş sürüyorsa, daha yeni bir işlem varsa veya hangi sohbetin durduğu belirsizse otomatik devam atlanır. Pusula kapalıyken yaşanan eski hatalar yeniden çalıştırılmaz. Otomatik algılama varsayılan olarak kapalıdır. Yeni hesap sohbet geçmişini kullanır, kota harcayabilir ve proje dosyalarını değiştirebilir.

**Seçili sohbeti bir kez sürdür** ile yerel bir sohbet seç ve kaydet. İlk otomatik geçişte yalnızca seçimden sonra kota nedeniyle duran, bir saatten yeni son işlem için aynı projede Codex uygulama sunucusu kullanılır. Yeni hesap sohbet geçmişini kullanır, kotası harcanabilir ve proje dosyaları değişebilir. İşlem tamamlandığında sonucu sohbette kontrol et. Başka bilgisayara şifreli yedeği taşıyabilirsin. Açılan metin dosyası Codex’e canlı sohbet olarak eklenmez.

Yerel geçiş, tek çalışma alanlı ve dosya tabanlı kişisel hesaplarla çalışır.

## Günlük kullanım

Pencere 90 saniye boyunca gizli veya simge durumunda kalırsa Pusula, WebView2’den bellek kullanımını azaltmasını ister. Yeniden açtığında aynı pencere normal moda döner. Bellek tasarrufu sisteme göre değişir.

- **Genel bakış** ekranı yenilenme saatlerini yerel saate göre gösterir. **Önceki ölçüm** son başarılı kontrolün değeridir. X ile uygulama sistem tepsisine gizlenir.
- **Sohbet yedeği** ile 100 sohbete ve 96 MiB metne kadar seç. En az 12 karakterli benzersiz bir parola kullan. Yedek açılırken şifresiz bir metin dosyası oluşturulur. Geçmiş Codex’e geri yüklenmez. Kayıp parola kurtarılamaz.

## Gizlilik

Yerel hesap geçişi bilgisayardaki Codex oturum dosyasını değiştirir. Oturum dosyalarını paylaşma. Yedek, seçilen sohbetlerin başlıkları ile kullanıcı ve asistan mesajlarını içerir. Oturum dosyaları, resimler ve bekleyen işler yedeklenmez. Codex oturum ve kullanım sorgularında internete bağlanır.

## Paketi kontrol et

İndirdiğin paketin SHA-256 değerini sürümdeki `SHA256SUMS.txt` ile karşılaştır. Windows’ta `Get-FileHash .\dosya.zip -Algorithm SHA256` komutunda örnek adı indirdiğin dosyayla değiştir.

Bu bağımsız uygulama OpenAI ürünü değildir. Depo dağıtım ve destek içindir. Sorun bildirirken hesap bilgisi, sohbet içeriği veya ham günlük paylaşma.

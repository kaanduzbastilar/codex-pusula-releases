# Codex Pusula

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/codex-pusula-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/codex-pusula-releases/issues/new/choose)

Windows’ta Codex kullanım haklarını ve yenilenme saatlerini izle. Kişisel hesapların arasında geçiş yap ve seçtiğin sohbetleri şifreli metin yedeğine aktar.

**[Windows x64 kurucu · 0.4.0](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.4.0/Codex-Pusula-0.4.0-Windows-x64-Setup.exe)** · [Taşınabilir ZIP](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.4.0/Codex-Pusula-0.4.0-Windows-x64.zip) · [Sürüm notları](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/tag/v0.4.0) · [SHA-256](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.4.0/SHA256SUMS.txt)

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

**Genel bakış → Hesap havuzu** bölümünde aktif oturum üstte kalır. Diğer hesapların son bilinen limitleri, varsa ölçüm saatiyle gösterilir. Pusula kapandığında bu ölçümler silinir. Üç veya daha fazla alternatif hesap listelendiğinde arama alanı açılır.

**Hesap ekle** ile her kişisel hesaba bir defa tarayıcıdan giriş yap. Yerel modda ekleme aktif hesabı değiştirmez. Geçiş yapmak için Codex masaüstü ve CLI oturumlarını kapat, **Geç** düğmesi etkinleşince tıkla ve doğrulamanın ardından Codex’i aç. Oturum süresi dolarsa tekrar giriş gerekebilir. Pusula kota dolduğunda kendi başına hesap değiştirmez.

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

# Codex Pusula

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/codex-pusula-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/codex-pusula-releases/issues/new/choose)

Windows’ta Codex kullanım haklarını ve yenilenme saatlerini izle. Kişisel hesapların arasında geçiş yap ve seçtiğin sohbetleri şifreli metin yedeğine aktar.

**[Windows x64 kurucu · 0.3.2](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.3.2/Codex-Pusula-0.3.2-Windows-x64-Setup.exe)** · [Taşınabilir ZIP](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.3.2/Codex-Pusula-0.3.2-Windows-x64.zip) · [Sürüm notları](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/tag/v0.3.2) · [SHA-256](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.3.2/SHA256SUMS.txt)

Windows uygulaması dijital imza taşımıyor. Yeni sürümlerden haberdar olmak için GitHub’da **Watch → Custom → Releases** seçeneğini işaretle.

<img src="assets/limits.png" width="780" alt="Örnek hesaplarla uygulama ekranı" />

## Windows x64 kurulumu

1. Eski Pusula açıksa **Çıkış**’a bas. Başlat menüsü, masaüstü kısayolu ve güncellemeler için kurucuyu çalıştır. Taşınabilir sürüm için ZIP’i çıkarıp `Codex-Pusula.exe` dosyasını aç.
2. Microsoft Edge WebView2 Runtime gerekir. Dil seçimi sağ üsttedir. Windows ile tepside başlatmayı **Ayarlar** bölümünden açabilirsin.
3. Kullanım bilgileri için Codex’te oturum aç. Pusula, Codex ile gelen CLI’ı veya PATH üzerindeki `codex.exe` dosyasını kullanır.

**Ayarlar → Güncellemeleri denetle** ile yeni sürümü kontrol et. Otomatik denetim açıkken Pusula açılışta ve altı saatte bir GitHub'a bağlanır. Kurulu kopya yeni kurucuyu indirip SHA-256 değerini doğrular ve çıkışta yükler. Taşınabilir kopya indirme bağlantısı gösterir. GitHub’a sohbet veya hesap bilgisi gönderilmez.

### Windows’ta WebView2

Uygulama ilk açılışta Microsoft Edge WebView2 Runtime’ı denetler. Kullanılabilir bir sürüm varsa kurulum ve indirme adımlarını atlar. Eksikse onayını ister, Microsoft’un küçük kurucusunu indirip dijital imzasını doğrular. Kurulum bitince kendiliğinden açılır. WebView2 için WinGet gerekmez.

İnternet bağlantısı olmayan bir PC için [Microsoft’un tam x64 kurucusunu](https://go.microsoft.com/fwlink/?linkid=2124701) başka bir bilgisayarda indir, taşı ve çalıştır. Sonra uygulamayı yeniden aç.

## Günlük kullanım

Pencere 90 saniye boyunca gizli veya simge durumunda kalırsa Pusula, WebView2’den bellek kullanımını azaltmasını ister. Yeniden açtığında aynı pencere normal moda döner. Bellek tasarrufu sisteme göre değişir.

- **Genel bakış** ekranı yenilenme saatlerini yerel saate göre gösterir. **Önceki ölçüm** son başarılı kontrolün değeridir. X ile uygulama sistem tepsisine gizlenir.
- **Hesap ekle** ile ikinci kişisel hesaba tarayıcıdan giriş yap. Yerel geçiş için önce Codex ve CLI oturumlarını tamamen kapat. **Geç** düğmesine basıp onayı bekle, sonra Codex’i aç. Yerel mod tek çalışma alanlı, dosya tabanlı kişisel hesapları destekler.
- **Sohbet yedeği** ile 100 sohbete ve 96 MiB metne kadar seç. En az 12 karakterli benzersiz bir parola kullan. Yedek açılırken şifresiz bir metin dosyası oluşturulur. Geçmiş Codex’e geri yüklenmez. Kayıp parola kurtarılamaz.

## Gizlilik

Yerel hesap geçişi bilgisayardaki Codex oturum dosyasını değiştirir. Oturum dosyalarını paylaşma. Yedek, seçilen sohbetlerin başlıkları ile kullanıcı ve asistan mesajlarını içerir. Oturum dosyaları, resimler ve bekleyen işler yedeklenmez. Codex oturum ve kullanım sorgularında internete bağlanır.

## Paketi kontrol et

İndirdiğin paketin SHA-256 değerini sürümdeki `SHA256SUMS.txt` ile karşılaştır. Windows’ta `Get-FileHash .\dosya.zip -Algorithm SHA256` komutunda örnek adı indirdiğin dosyayla değiştir.

Bu bağımsız uygulama OpenAI ürünü değildir. Depo dağıtım ve destek içindir. Sorun bildirirken hesap bilgisi, sohbet içeriği veya ham günlük paylaşma.

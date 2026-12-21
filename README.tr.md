# Codex Pusula

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/codex-pusula-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/codex-pusula-releases/issues/new/choose)

Windows’ta Codex kullanım haklarını ve yenilenme saatlerini izle. Kişisel hesapların arasında geçiş yap ve seçtiğin sohbetleri şifreli metin yedeğine aktar.

**[Windows x64 için Codex Pusula 0.2.3’ü indir (ZIP)](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.2.3/Codex-Pusula-0.2.3-Windows-x64.zip)** · [Sürüm notları](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/tag/v0.2.3) · [SHA-256](https://github.com/kaanduzbastilar/codex-pusula-releases/releases/download/v0.2.3/SHA256SUMS.txt)

Windows uygulaması dijital imza taşımıyor. Yeni sürümlerden haberdar olmak için GitHub’da **Watch → Custom → Releases** seçeneğini işaretle.

<img src="assets/limits.png" width="780" alt="Örnek hesaplarla uygulama ekranı" />

## Windows x64 kurulumu

1. Sürümler sayfasından `Windows-x64.zip` ile biten paketi indir. Önceki sürüm açıksa **Çıkış** düğmesini kullan.
2. ZIP’i bir klasöre çıkar ve `Codex-Pusula.exe` dosyasını çalıştır. Microsoft Edge WebView2 Runtime gerekir. Dil seçimi sağ üsttedir.
3. Kullanım bilgileri için Codex’te oturum aç. Pusula, Codex ile gelen CLI’ı veya PATH üzerindeki `codex.exe` dosyasını kullanır.

## Günlük kullanım

- **Genel bakış** ekranı yenilenme saatlerini yerel saate göre gösterir. **Önceki ölçüm** son başarılı kontrolün değeridir. X ile uygulama sistem tepsisine gizlenir.
- **Hesap ekle** ile ikinci kişisel hesaba tarayıcıdan giriş yap. Yerel geçiş için önce Codex ve CLI oturumlarını tamamen kapat. **Geç** düğmesine basıp onayı bekle, sonra Codex’i aç. Yerel mod tek çalışma alanlı, dosya tabanlı kişisel hesapları destekler.
- **Sohbet yedeği** ile 100 sohbete ve 96 MiB metne kadar seç. En az 12 karakterli benzersiz bir parola kullan. Yedek açılırken şifresiz bir metin dosyası oluşturulur. Geçmiş Codex’e geri yüklenmez. Kayıp parola kurtarılamaz.

## Gizlilik

Yerel hesap geçişi bilgisayardaki Codex oturum dosyasını değiştirir. Oturum dosyalarını paylaşma. Yedek, seçilen sohbetlerin başlıkları ile kullanıcı ve asistan mesajlarını içerir. Oturum dosyaları, resimler ve bekleyen işler yedeklenmez. Codex oturum ve kullanım sorgularında internete bağlanır.

## Paketi kontrol et

İndirdiğin paketin SHA-256 değerini sürümdeki `SHA256SUMS.txt` ile karşılaştır. Windows’ta `Get-FileHash .\dosya.zip -Algorithm SHA256` komutunda örnek adı indirdiğin dosyayla değiştir.

Bu bağımsız uygulama OpenAI ürünü değildir. Depo dağıtım ve destek içindir. Sorun bildirirken hesap bilgisi, sohbet içeriği veya ham günlük paylaşma.

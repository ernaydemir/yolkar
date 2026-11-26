# YolKâr
Türkçe, tek araç ve tek sürücü için bağımlılıksız PWA. İlk açılışta kayıt yoktur.

## Kurulum
1. ZIP içindeki dosyaları bir klasöre çıkar. `index.html` dosyasını bilgisayar tarayıcısında açarak deneyebilirsin (dosya modunda kalıcılık tarayıcıya bağlıdır).
2. GitHub'da public bir `yolkar` deposu aç; bu klasörün dosyalarını doğrudan depo köküne yükle. Kişisel kayıt/yedek yükleme.
3. Settings > Pages > Deploy from a branch > main > /(root) > Save. Sayfanın HTTPS adresini aç.
4. Android Chrome menüsünde Uygulamayı yükle / Ana ekrana ekle. İlk çevrimiçi açılıştan sonra uygulama kabuğu service worker ile önbelleğe alınır.

## Kullanım
Çalışma tarihini seç. Mesai başlat; yolculuk ve gider ekle; mesai sonunda bitiş km, saat ve mola dakikasını gir. Gece yarısını geçen vardiya başlangıç gününe aittir. Raporlar seçili tarihin gün/hafta/ay/tüm kayıtlarını gösterir.

Yakıt gideri/km yakıt alım tutarına dayanır. Gerçek tüketim için iki tam dolum ve aradaki bütün kısmi dolumlar litre ve kilometreyle girilmelidir. Net nakit, kaydedilmiş gelir eksi giderdir; girilmemiş amortisman, vergi vb. dahil değildir.

Ayarlar > JSON yedeği indir: düzenli yedek al. Geri yükleme mevcut kayıtların tamamını değiştirir. CSV, günlük özet tablosudur. Bir tarayıcı/profil/alan adı içinde yerel depolama kullanır; otomatik eşitleme yoktur. Kaydı sürüş sırasında değil, park halinde gir.

## Geliştirme
Dış bağımlılık yok. Yerel sunucu için klasörde `python -m http.server 8000` çalıştır ve `http://localhost:8000` aç. PWA çevrimdışı işlevi HTTPS veya localhost gerektirir. Güncelleme yaparken sw.js içindeki cache sürümünü değiştir.

Hesap ve JavaScript sözdizimi kontrolleri yapıldı. Ortam tarayıcı navigasyonunu engellediği için uçtan uca tarayıcı / Android yükleme ve offline testi tamamlanmadı.

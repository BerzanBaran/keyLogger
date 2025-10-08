# Gamer Keylogger

Bu proje, .NET 9 ve C# 13 ile geliştirilmiş bir klavye dinleyici ve loglayıcı Windows Forms uygulamasıdır. Belirli tuşlara basıldığında log tutulur ve belirli bir karakter sayısına ulaşıldığında log e-posta ile gönderilir.

## Özellikler
- Klavye tuşlarını dinler ve loglar
- Logu belirli bir e-posta adresine gönderir (Gmail SMTP ile)
- Otomatik olarak Windows başlangıcına eklenir

## Kurulum
1. Projeyi klonlayın:
   ```bash
   git clone https://github.com/kullaniciadi/gamer.git
   ```
2. Visual Studio ile açın.
3. Gerekirse NuGet paketlerini yükleyin.

4. ## Tanıtım Videosu
[YouTube'da İzle](https://youtu.be/egMEvgLsgZY)

## Mail Ayarları
- Gmail SMTP kullanılır.
- Gmail hesabınızda "Uygulama Şifresi" oluşturmanız gerekir.
- `Form1.cs` dosyasındaki `Mail()` fonksiyonunda kendi Gmail adresinizi ve uygulama şifrenizi girin.

## Derleme ve Çalıştırma
- Visual Studio'da `Build > Rebuild Solution` ile derleyin.
- Çalıştırmak için F5 veya `Debug > Start Debugging` seçin.

## Güvenlik
Bu uygulama kişisel verileri toplayabilir. Yasal ve etik kurallara uygun şekilde kullanınız.

## Katkı
Pull request ve issue açabilirsiniz.

## Lisans
MIT

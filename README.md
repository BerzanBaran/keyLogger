# Gamer Keylogger

Bu proje, .NET 9 ve C# 13 ile geliþtirilmiþ bir klavye dinleyici ve loglayýcý Windows Forms uygulamasýdýr. Belirli tuþlara basýldýðýnda log tutulur ve belirli bir karakter sayýsýna ulaþýldýðýnda log e-posta ile gönderilir.

## Özellikler
- Klavye tuþlarýný dinler ve loglar
- Logu belirli bir e-posta adresine gönderir (Gmail SMTP ile)
- Otomatik olarak Windows baþlangýcýna eklenir

## Kurulum
1. Projeyi klonlayýn:
   ```bash
   git clone https://github.com/kullaniciadi/gamer.git
   ```
2. Visual Studio ile açýn.
3. Gerekirse NuGet paketlerini yükleyin.

## Mail Ayarlarý
- Gmail SMTP kullanýlýr.
- Gmail hesabýnýzda "Uygulama Þifresi" oluþturmanýz gerekir.
- `Form1.cs` dosyasýndaki `Mail()` fonksiyonunda kendi Gmail adresinizi ve uygulama þifrenizi girin.

## Derleme ve Çalýþtýrma
- Visual Studio'da `Build > Rebuild Solution` ile derleyin.
- Çalýþtýrmak için F5 veya `Debug > Start Debugging` seçin.

## Güvenlik
Bu uygulama kiþisel verileri toplayabilir. Yasal ve etik kurallara uygun þekilde kullanýnýz.

## Katký
Pull request ve issue açabilirsiniz.

## Lisans
MIT

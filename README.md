# BSAT Kulüp Sunucusu

- **Ad Soyad:** Taha Kemal Karakurt
- **Yayın Portu:** 8018

## Adımlarda Yapılan İşlemler

- **Adım 0 (Depo Kurulumu):** GitHub üzerinde `bsat-kulup-sunucu` deposu oluşturuldu, SSH anahtarı tanımlanarak Ubuntu ortamına klonlandı ve `kanitlar/` dizini açıldı.
- **Adım 1 (Makine Bilgileri):** `free`, `df`, `nproc` ve `ip` komutları ile sistemin bellek, disk, çekirdek ve ağ bilgileri incelenerek kaydedildi.
- **Adım 2 (Kulüp Klasörü):** `kulup` grubu oluşturuldu, kullanıcı gruba eklendi ve `/srv/kulup` dizininin sahipliği ile `775` erişim izinleri yapılandırıldı.
- **Adım 3 (Web Sunucusu):** Nginx kuruldu, varsayılan site yapılandırması `8018` portunu dinleyecek ve `/srv/kulup` dizinini sunacak şekilde güncellendi.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` içeriğini HTML sayfasına dönüştüren `duyuru.sh` betiği tamamlandı ve `cron` ile her 5 dakikada bir otomatik çalışacak şekilde ayarlandı.
- **Adım 5 (Ağ Kontrolü):** `ss` ile `8018` portunun dinlendiği ve `curl -I` ile yerel sunucudan `200 OK` HTTP yanıtı alındığı doğrulandı.
- **Adım 6 (Günlük İncelemesi):** `journalctl` üzerinden Nginx servis kayıtları ve `/var/log/nginx/access.log` üzerinden HTTP erişim kayıtları incelendi.
- **Adım 7 (Yedekleme):** `/srv/kulup` dizini `tar` komutu ile tarih damgalı sıkıştırılmış arşiv olarak `~/yedek` klasörüne yedeklendi ve içeriği listelendi.

## Yapay Zekâ Kullanımı

Bu ödevde yapılandırma adımlarını doğrulamak, Nginx ayar satırlarını kontrol etmek ve komut çıktılarının yönergeyle uyumluluğunu denetlemek amacıyla yapay zekâ desteğinden yararlanılmıştır; tüm komutlar tarafımdan çalıştırılıp çıktıları incelenmiştir.

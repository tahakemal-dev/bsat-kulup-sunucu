# BSAT Kulüp Sunucusu

- **Öğrenci:** Taha Kemal Karakurt
- **Web Sunucusu:** Nginx (Port: `8018`, Kök Dizin: `/srv/kulup`)
- **Otomasyon:** `duyuru.sh` betiği `cron` ile her 5 dakikada bir (`*/5 * * * *`) `duyurular.txt` içeriğini HTML sayfasına dönüştürür.
- **Kanıtlar:** Tüm kurulum, izin, port, log ve yedekleme çıktıları `kanitlar/` klasöründe yer almaktadır.

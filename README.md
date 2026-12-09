cat > README.md << 'EOF'
# Bilişim Kulübü Sunucusu

Ad Soyad: Pınar Topçu
Port: 8042

## Yaptıklarım

- **Adım 0:** GitHub'da herkese açık `bsat-kulup-sunucu` deposunu açtım. Ubuntu'yu (WSL) kurdum, SSH anahtarı üretip GitHub'a ekledim ve depoyu `kulup-sunucu` adıyla indirdim. Ağım 22. portu engellediği için SSH'ı 443 portundan kullanacak şekilde `~/.ssh/config` dosyası yazdım.
- **Adım 1:** `free`, `df`, `nproc` ve `ip` komutlarıyla makinenin belleğini, kök diskini, çekirdek sayısını ve IP adresini öğrenip `kanitlar/1-makine.txt` dosyasına yazdım.
- **Adım 2:** `kulup` grubunu oluşturup kendimi ekledim. `/srv/kulup` klasörünü açıp sahibini ben, grubunu `kulup` yaptım. İzinleri 775 (`drwxrwxr-x`) olarak ayarladım.
- **Adım 3:** Nginx'i kurdum. Ayar dosyasında portu 8042, kök klasörü `/srv/kulup` yaptım. `nginx -t` ile denetleyip yeniden başlattım ve açılışta kendiliğinden başlayacak şekilde etkinleştirdim.
- **Adım 4:** `duyurular.txt` dosyasından `/srv/kulup/index.html` üreten `duyuru.sh` betiğini yazdım. `SAYI` değişkeni için `cat` ve `wc -l`, `ZAMAN` değişkeni için `date` kullandım. Betiği cron ile 5 dakikada bir çalışacak şekilde ekledim. Yeni bir duyuru ekleyip sayfanın kendiliğinden güncellendiğini gördüm.
- **Adım 5:** `ss -tln | grep 8042` ile portun dinlendiğini, `curl -I` ile sunucunun `200 OK` döndüğünü doğruladım. Tarayıcıda `localhost:8042` sayfası da açıldı.
- **Adım 6:** `journalctl` ile nginx servisinin günlüğüne, `access.log` dosyasında da son isteklere baktım. Bir satırdan isteği yapanın IP'sini, zamanını, istenen sayfayı ve yanıt kodunu okudum.
- **Adım 7:** `/srv/kulup` klasörünü `kulup-2026-12-09.tar.gz` adlı tarihli bir arşive yedekledim ve arşivin içini açmadan listeledim.
- **Adım 8:** Bu README'yi yazıp her adımı ayrı commit ile GitHub'a gönderdim.

## Yapay zekâ kullanımı

Bu ödevde yapay zekâ aracı olarak **Claude** kullandım. Kullandığım yerler:

- Ödev yönergesini adım adım anlamak ve her adımda hangi komutu çalıştıracağımı öğrenmek.
- Komutların ne işe yaradığını sorup açıklamalarını almak (`chmod 775`, `tar -czf`, cron satırının alanları gibi).
- Aldığım hataları çözmek: WSL kurulum hatası, SSH'ın 22. portta zaman aşımına uğraması (443 portuna geçtim) ve cron'da `bad minute` hatası.
- `duyuru.sh` betiğinde `SAYI` ve `ZAMAN` satırlarını tamamlamak ve README taslağını hazırlamak.

Komutların hepsini kendi bilgisayarımda kendim çalıştırdım ve çıktıları kendim okudum. Claude'dan çıktıların ne anlama geldiğini de açıklamasını istedim. Duyuru konularını ben seçtim.
EOF

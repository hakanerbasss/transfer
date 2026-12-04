# Transfer — kodla dosya/metin transferi

Bir kod yaz, metin/foto/ses/video/dosya yükle; başka cihazda aynı kodu girince
görür ve indirir (geçmişli). `https://transfer.wizaicorp.com/` adresinde
yayınlanır (CV'deki "Transfer" sekmesi).

Bu repo daha önce `hakanerbasss.github.io` monorepo'sunun bir alt klasörüydü
(`transfer/`); git geçmişiyle birlikte buraya ayrıştırıldı.

- **Sunucu:** TİS/Bathonea sunucusu `31.77.69.130`, port `8004` (yalnız
  `127.0.0.1`), sadece bu servise ait ayrı bir systemd servisi (`transfer`)
- **Python ortamı:** kendi `.venv`'i (`setup.sh` kurar). Sistem Python'una
  `pip install` yok.
- **Parola/ayar (repo dışı):** `/root/kodbox.env` (`KODBOX_PASS`). **Veri:**
  `/root/kodbox-data`.
- **Kurulum/güncelleme (sunucuda elle):**
  `DOMAIN=transfer.wizaicorp.com bash setup.sh`
- **GitHub Actions ile deploy:** `.github/workflows/transfer-deploy.yml`
  (sadece elle tetiklenir — Actions → Transfer Deploy → Run workflow).
  Çalışması için bu reponun **Settings → Secrets and variables → Actions**
  kısmına sunucunun SSH bilgilerinin eklenmesi gerekir: `SSH_HOST`,
  `SSH_USER`, `SSH_KEY` (ve isteğe bağlı `TRANSFER_DOMAIN` değişkeni; yoksa
  `transfer.wizaicorp.com` kullanılır).

## Dosyalar

- `app.py` — Flask uygulaması (tüm mantık burada)
- `setup.sh` — kurulum/güncelleme script'i (venv, systemd, nginx)
- `deploy/systemd/transfer.service`, `deploy/nginx/transfer.conf` —
  `setup.sh`'ın doldurup kurduğu şablonlar
- `requirements.txt` — Flask + gunicorn

# buluta-yedekle

`rclone` kullanarak Obsidian yedeklerini ve seçilen dosya veya klasörleri Google Drive'a yükleyen Bash aracıdır.

## Gereksinimler

- Yapılandırılmış `gdrive` adlı bir `rclone` bağlantısı
- `rclone`, `flock`, `sha256sum`, `awk`, `grep`
- ZIP sağlamlık denetimi için `unzip` veya `python3`
- `--zip` kullanımı için `zip`

Bağlantı gerekirse `rclone config` komutuyla yapılandırılabilir.

## Kurulum

```bash
sudo install -m 755 buluta-yedekle /usr/local/bin/buluta-yedekle
```

## Kullanım

```bash
# En yeni Obsidian_*.zip dosyasını yükle
buluta-yedekle

# Dosya veya klasörleri ZIP yapmadan yükle
buluta-yedekle ~/Belgeler/rapor.pdf ~/Resimler

# Her öğeyi ayrı bir ZIP olarak yükle
buluta-yedekle --zip ~/Belgeler/Proje

# Tüm seçenekleri ve örnekleri göster
buluta-yedekle --help
```

Parametreyle verilen öğeler `gdrive:Backups/External` altına gönderilir. Aynı anda yalnızca bir yedekleme işlemi çalışabilir.

## Obsidian yedeği

Parametresiz çalıştırıldığında `~/Belgeler/ManuelBackups` içindeki en yeni `Obsidian_*.zip` dosyası `gdrive:Backups/Obsidian` konumuna yüklenir. Klasörünüz farklıysa (ör. İngilizce sistemde `~/Documents`) `BULUTA_KAYNAK` ile belirtin:

```bash
BULUTA_KAYNAK=~/Documents/Backups buluta-yedekle
```

Dosya adları tarihle sıralanır, bu yüzden `Obsidian_YYYY-MM-DD_HH-MM-SS.zip` biçiminde olmalıdır.

Buluttaki eski yedekler yalnızca şu koşullarda silinir:

- Yerel ZIP bozuk değilse. Bozuk ZIP hiç yüklenmez.
- Buluttaki kopya yerel dosyayla aynıysa.
- Silinecek yedek, yüklenenden daha eskiyse. Başka bir bilgisayardan yüklenen daha yeni yedeklere dokunulmaz.

Bağlantı adı ve bulut klasörü, betiğin başındaki `RCLONE_REMOTE` ve `CLOUD_ROOT` değişkenlerinden değiştirilebilir.

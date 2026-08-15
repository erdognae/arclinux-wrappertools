# buluta-yedekle

`rclone` kullanarak Obsidian yedeklerini ve seçilen dosya veya klasörleri Google Drive'a yükleyen Bash aracıdır.

## Gereksinimler

- Yapılandırılmış `gdrive` adlı bir `rclone` bağlantısı
- `rclone`, `sha256sum`, `flock` ve standart GNU araçları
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

Parametresiz çalıştırıldığında `/home/kullanici/Belgeler/ManuelBackups` içindeki en yeni Obsidian yedeği `gdrive:Backups/Obsidian` konumuna yüklenir. Başarılı aktarımın ardından eski Obsidian ZIP'leri buluttan silinir ve yalnızca güncel yedek tutulur.

Parametreyle verilen öğeler `gdrive:Backups/External` altına gönderilir. Aynı anda yalnızca bir yedekleme işlemi çalışabilir. Kaynak ve hedef ayarları betiğin başındaki değişkenlerden düzenlenebilir.

# rftw

[reconFTW](https://github.com/six2dez/reconftw) projesi için bir Docker
wrapper'ı. Güvenli bir arayüzle keşif (recon) taramalarını çalıştırır,
API sırlarını ve entegrasyon dosyalarını yönetir.

## Özellikler

- Docker üzerinde resmi `six2dez/reconftw` imajını çalıştırır
- Kolay ve güvenli `scan` arayüzü (modlar, profiller, hız sınırları)
- Ham `raw` moduyla reconFTW argümanlarını değiştirmeden geçirme
- API sırlarını `chmod 600` env dosyasında gizli tutar, imaja yazmaz
- Subfinder/Amass/Notify entegrasyonlarını ve token dosyalarını yönetir
- Aktif/müdahaleci taramalar için `--ack-scope` / `--ack-intrusive` onay zorunluluğu
- Konteynır yönetimi (jobs, logs, stop, remove)

## Hızlı Başlangıç

Önce Docker ve `curl` kurulu olmalıdır: [Docker kurulumu](../README.md#docker-kurulumu).

```bash
# Wrapper kurulumu ve hazırlık
./rftw self-install
rftw setup
rftw doctor

# Pasif tarama (izinli hedef)
rftw scan -d example.com --mode passive

# Aktif tarama (açık yetki onayıyla)
rftw scan -d example.com --mode recon --ack-scope
```

## Ana Komutlar

| Komut | Açıklama |
|-------|----------|
| `setup` | Dizinleri oluşturur, imajı çeker, config indirir |
| `scan` | Kolay ve güvenli tarama arayüzü |
| `raw` | reconFTW argümanlarını değiştirmeden geçirir |
| `doctor` | Docker, imaj, yapılandırma ve izinleri denetler |
| `health` | İmaj içindeki sağlık denetimini çalıştırır |
| `check-tools` | Araç kurulumlarını doğrular |
| `pull` | İmajı günceller |
| `config` | Ana yapılandırmayı gösterir/düzenler/indirir |
| `secrets` | API sırlarını güvenli env dosyasında yönetir |
| `integrations` | Subfinder/Amass/Notify ve token dosyalarını yönetir |
| `functions` | `-c` ile çağrılabilen özel işlevleri listeler |
| `jobs` | Başlatılan konteynırları listeler |
| `logs <ad>` | Tarama günlüklerini gösterir |
| `stop <ad>` / `remove <ad>` | Konteynırı durdurur/kaldırır |
| `results [hedef]` | Sonuç dizinlerini gösterir |
| `shell` | İmajda Bash açar |
| `self-install` | Scripti `~/.local/bin/rftw` olarak kurar |

## Tarama Modları

| Mod | Açıklama |
|-----|----------|
| `recon` | Standart keşif (varsayılan, aktif) |
| `subdomains` | Alt alan keşfi ve DNS çözümleme |
| `passive` | Pasif OSINT, hedefe doğrudan tarama yok |
| `all` | Tam keşif + XSS/SQLi/SSRF vb. (müdahaleci, `--ack-intrusive` gerekli) |
| `web` | `-l` ile URL listesinde web analizi |
| `osint` | WHOIS, e-posta, dork, meta veri |
| `zen` | Sade terminal çıktılı standart keşif |

### Örnekler

```bash
rftw scan -d example.com --mode passive --profile stealth
rftw scan -d example.com --mode recon --rate 30 --export all --ack-scope
rftw scan -l ./targets.txt --project proje --mode recon --ack-scope
rftw scan -d lab.example --mode all --deep --rate 10 --ack-scope --ack-intrusive
rftw scan -d example.com --function screenshot --ack-scope

# Arka planda izleme
rftw scan -d example.com --mode recon --monitor \
  --monitor-interval 60 --monitor-cycles 24 --detach --ack-scope
rftw jobs
rftw logs -f <konteynır-adı>
```

## API Sırları

```bash
rftw secrets set SHODAN_API_KEY      # gizli giriş
printf '%s\n' "$KEY" | rftw secrets set SHODAN_API_KEY --stdin
rftw secrets list                    # değerleri değil yalnız durumu gösterir
rftw secrets unset SHODAN_API_KEY
```

Değerler `~/.config/rftw/secrets.env` içinde `chmod 600` ile saklanır ve
`docker --env-file` üzerinden çalışma anında aktarılır; imaja yazılmaz.

## Entegrasyonlar

```bash
rftw integrations edit subfinder   # provider-config.yaml
rftw integrations edit amass       # config.ini
rftw integrations edit notify      # provider-config.yaml
rftw integrations edit github      # satır başına bir token
rftw integrations edit gitlab
```

## Güvenlik Notları

- `--` sonrasında verilen reconFTW bayrakları da denetlenir: `-- -a` veya
  `-- -c sqli` için `--ack-intrusive` gerekir. rftw'nin tanımadığı bir `-c`
  işlevi müdahaleci sayılır.
- SELinux etkinse (ör. Fedora) konteynır `label=disable` ile çalışır. Aksi hâlde
  yapılandırma ve sonuç dizinlerine erişemez.
- Yalnızca sahibine ait veya açıkça yazılı izin alınmış hedefler taranmalıdır.
- `--mode all` saldırı payloadları gönderir; WAF/IDS uyarısı oluşturabilir.
- Docker grubu host üzerinde kök yetkisine yakın güç sağlar; rootless Docker önerilir.
- API anahtarları komut satırına yazılmamalıdır; `rftw secrets set` kullanın.

## Yollar

```
Ana config:      ~/.config/rftw/reconftw.cfg
Sırlar:          ~/.config/rftw/secrets.env
Entegrasyonlar:  ~/.config/rftw/integrations/
Sonuçlar:        ~/.local/share/rftw/Recon/
```

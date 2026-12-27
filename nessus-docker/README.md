# nessus-docker

Tenable Nessus'u Docker konteyneri olarak kuran, yöneten ve yedekleyen bir Bash betiği.

## Özellikler

- Docker'ı dağıtımın paket yöneticisiyle kurar, servisini yönetir
- Nessus konteynerini kurar, başlatır, durdurur ve yeniden başlatır
- Konteyner silinmeden önce dosya sistemi anlık görüntüsünü (snapshot) yedekler
- Docker grubundan çıkarma seçeneğiyle parolasız erişimi sınırlayan "koruma modu"
- Etkileşimli menü ve doğrudan komut desteği

> **Güvenlik notu:** root veya sudo yetkisine sahip birinin Docker'a doğrudan
> müdahalesi teknik olarak engellenemez. Koruma modu yalnızca kazara/parolasız
> erişimi azaltır; mutlak bir güvenlik sınırı değildir.

## Gereksinimler

- `sudo`, `flock`, `gzip`, `sha256sum`
- systemd veya OpenRC
- Docker. Kurulu değilse `install` komutu kurar:

| Paket yöneticisi | Kurulan paket |
|------------------|---------------|
| `apt` (Debian, Ubuntu) | `docker.io`, varsa `docker-cli` |
| `dnf` (Fedora) | `moby-engine`, `docker-cli` |
| `pacman` (Arch) | `docker` |
| `zypper` (openSUSE) | `docker` |
| `apk` (Alpine) | `docker` |

RHEL, Rocky ve AlmaLinux depolarında Docker bulunmaz. Bu sistemlerde önce
[Docker'ın kendi deposu](https://docs.docker.com/engine/install/) eklenmelidir.
Podman'ın `docker` uyumluluk komutu desteklenmez.

## Kurulum

```bash
install -Dm755 nessus-docker ~/.local/bin/nessus-docker
```

## Kullanım

```bash
./nessus-docker [komut]
```

### Komutlar

| Komut | Açıklama |
|-------|----------|
| `install` | Docker ve Nessus konteynerini kurar |
| `start` | Nessus konteynerini başlatır |
| `stop` | Nessus konteynerini durdurur (verileri silmez) |
| `restart` | Nessus konteynerini yeniden başlatır |
| `status` | Docker/Nessus durumunu gösterir |
| `logs` | Nessus loglarını canlı izler |
| `open` | `https://localhost:8834` adresini tarayıcıda açar |
| `pull` | En yeni resmi imajı indirir |
| `backup` | Konteyneri durdurup yedekler, sonra durumunu geri getirir |
| `restore [dosya]` | Verilen veya en yeni yedeği geri yükler |
| `remove` | Zorunlu yedekten sonra konteyneri kaldırır |
| `engine-start` | Docker motorunu başlatır |
| `engine-stop` | Onaydan sonra Docker motorunu durdurur |
| `engine-uninstall` | Konteyner yoksa Docker paketini kaldırır |
| `protect` | Kullanıcıyı docker grubundan çıkarır |
| `unprotect` | Kullanıcıyı docker grubuna yeniden ekler |
| `help` | Yardım metnini gösterir |

Komut verilmezse etkileşimli menü açılır.

Değişiklik yapan komutlar aynı anda çalışmaz. `status`, `logs` ve `open` her
zaman kullanılabilir.

### Örnekler

```bash
./nessus-docker install
./nessus-docker start
./nessus-docker status
./nessus-docker backup
./nessus-docker restore
```

## Yedekleme

Yedekler `~/.local/state/nessus-docker-yonet/backups/` altında
`nessus-snapshot_<ZAMAN>.tar.gz` olarak saklanır ve SHA-256 özetleriyle
doğrulanır. Yedek Nessus verileri ve yapılandırması içerebilir; güvenli saklanmalıdır.

## Konumlar

- Konteyner adı: `nessus`
- İmaj: `tenable/nessus:latest-ubuntu`
- Web arayüzü: `https://localhost:8834`
- Bağlama adresi: `127.0.0.1`

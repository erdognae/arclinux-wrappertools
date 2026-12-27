# ipinfo

Genel IP adresinizi, yaklaşık konumunuzu, internet sağlayıcınızı ve bağlantının TLS bilgilerini gösteren Bash aracıdır. İsteğe bağlı olarak internet hız testi de yapar.

## Gereksinimler

`curl`, `jq` ve `awk`. Eksik olan varsa araç, dağıtımın paket yöneticisiyle (`apt`, `dnf`, `pacman`, `zypper`, `apk`) kurmayı önerir ve onay ister.

## Kurulum

```bash
install -Dm755 ipinfo ~/.local/bin/ipinfo
```

## Kullanım

| Komut | İşlev |
|---|---|
| `ipinfo` | IP, konum, sağlayıcı ve TLS raporu |
| `ipinfo test` | Rapora ek olarak gecikme, jitter, indirme ve yükleme testi |
| `ipinfo --help` | Yardım |

Hız testi, bağlantı hızına göre birkaç yüz MB veri harcayabilir.

## Ayarlar

| Ortam değişkeni | Varsayılan | Anlamı |
|---|---|---|
| `SPEED_STREAMS` | `4` | Paralel bağlantı sayısı |
| `SPEED_SECONDS` | `10` | İndirme ve yükleme testlerinin süresi (sn) |
| `PING_COUNT` | `10` | Gecikme ölçümü sayısı |
| `SPEED_URL` | `https://speed.cloudflare.com` | Hız testi sunucusu |
| `NO_COLOR` | | Doluysa renkler kapanır |

```bash
SPEED_SECONDS=5 ipinfo test
```

## Gizlilik

Araç hiçbir şeyi diske kaydetmez. IP adresinizi şu servisler görür: `api.ipify.org` (IP), `ipwho.is` (konum) ve hız testinde `speed.cloudflare.com`. Konum yaklaşıktır; VPN kullanıyorsanız VPN sunucusunu gösterir.

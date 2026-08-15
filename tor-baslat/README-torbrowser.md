# Tor Browser Docker Yöneticisi

`tor-browser.sh`, Kasm tarafından sağlanan Tor Browser Docker image'ını yerel
bir web arayüzü üzerinden çalıştırmak için hazırlanmış etkileşimli bir Bash
betiğidir. Konteyner yalnızca `127.0.0.1:6901` adresinde yayımlanır; dolayısıyla
varsayılan yapılandırmada ağdaki diğer cihazlara açılmaz.

## Temel özellikler

- Tor Browser konteynerini başlatma ve durdurma
- VNC parolasını ekranda göstermeden alma
- Web arayüzünün hazır olmasını bekleme
- Varsayılan masaüstü tarayıcısını açma
- Konteyner durumunu ve son günlük kayıtlarını gösterme
- `quit`, `Ctrl+C` ve terminal kapanışında güvenli temizleme
- Betikten önce çalışmakta olan konteyneri yanlışlıkla kapatmama
- Terminal kullanılmadığında renksiz ve temiz çıktı üretme

## Kullanılan yapılandırma

| Ayar | Değer |
|---|---|
| Docker image | `kasmweb/tor-browser:1.19.0` |
| Konteyner adı | `tor-browser` |
| Yerel adres | `https://127.0.0.1:6901` |
| Kullanıcı adı | `kasm_user` |
| Paylaşılan bellek | `512 MiB` |
| Konteyner türü | Geçici (`--rm`) |

## Gereksinimler

Zorunlu bileşenler:

- Bash
- Docker
- Çalışan Docker servisi
- Docker komutlarını kullanma yetkisi

İsteğe bağlı bileşenler:

- `curl`: Web arayüzünün hazır olup olmadığını kontrol eder.
- `xdg-open`: `open` komutuyla adresi varsayılan tarayıcıda açar.

Arch Linux üzerinde gerekli paketler şu şekilde kurulabilir:

```bash
sudo pacman -S docker curl xdg-utils
sudo systemctl enable --now docker.service
```

Docker komutları yalnızca `sudo` ile çalışıyorsa kullanıcı Docker grubuna
eklenebilir:

```bash
sudo usermod -aG docker "$USER"
```

Grup değişikliğinin geçerli olması için oturumun kapatılıp yeniden açılması
gerekir. Docker grubunun sisteme yönetici düzeyinde erişim sağlayabildiği
unutulmamalıdır.

## Kurulum

Betiği kullanıcıya özel komut dizinine kurmak için:

```bash
mkdir -p ~/.local/bin
install -m 755 tor-browser.sh ~/.local/bin/tor-browser
```

`~/.local/bin`, `PATH` içinde değilse Bash yapılandırmasına eklenebilir:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Ardından betik doğrudan çalıştırılabilir:

```bash
tor-browser
```

Kurulum yapılmadan bulunduğu dizinden çalıştırmak da mümkündür:

```bash
chmod +x tor-browser.sh
./tor-browser.sh
```

## İlk çalıştırma

Betik başlatıldığında bir VNC parolası ister:

```text
VNC parolası:
```

Girilen karakterler terminalde gösterilmez. Parola boş bırakılamaz. Image
sistemde yoksa Docker ilk çalıştırmada image'ı indirir; sonraki çalıştırmalarda
yerel kopya kullanılır.

Web arayüzü hazır olduğunda aşağıdaki bilgilerle giriş yapılır:

```text
Adres:     https://127.0.0.1:6901
Kullanıcı: kasm_user
Parola:    Betik başlatılırken girilen parola
```

Kasm arayüzü HTTPS kullandığından tarayıcı, yerel ve kendinden imzalı sertifika
için uyarı gösterebilir.

## Etkileşimli komutlar

Betik çalışırken komutlar `tor>` istemine yazılır.

| Komut | Açıklama |
|---|---|
| `open` | Web arayüzünü varsayılan tarayıcıda açar. |
| `status` | Konteyner durumunu, image adını ve bağlantı adresini gösterir. |
| `logs` | Son 50 günlük satırını gösterir. |
| `logs N` | Son `N` günlük satırını gösterir; örneğin `logs 100`. |
| `stop` | Konteyneri durdurur, ancak betiği açık bırakır. |
| `start` | Konteyneri yeni bir VNC parolasıyla yeniden başlatır. |
| `help` | Komut listesini gösterir. |
| `quit` | Komut döngüsünden çıkar ve gerekiyorsa konteyneri durdurur. |

Örnek kullanım:

```text
tor> status
tor> logs 100
tor> open
tor> stop
tor> start
tor> quit
```

## `stop`, `quit` ve `Ctrl+C` farkı

| İşlem | Konteyner | Betik | Normal çıkış kodu |
|---|---|---|---:|
| `stop` | Hemen durdurulur | Açık kalır | Betik henüz çıkmaz |
| `quit` | Betik başlattıysa durdurulur | Normal kapanır | `0` |
| `Ctrl+C` | Betik başlattıysa durdurulur | Kesilerek kapanır | `130` |
| Terminalin kapanması | Betik başlattıysa durdurulur | `HUP` ile kapanır | `143` |

Konteyner `--rm` ile oluşturulduğundan durdurulduğunda otomatik olarak silinir.
Docker image'ı silinmez ve sonraki başlatmada yeniden kullanılabilir.

### Önceden çalışan konteynerin korunması

Betik açıldığında `tor-browser` adlı konteyner zaten çalışıyorsa mevcut
konteyner kullanılır. Bu durumda konteyneri betik başlatmadığı için `quit`,
`Ctrl+C` veya terminalin kapanması onu durdurmaz. Ancak kullanıcı açıkça
`stop` komutunu verirse mevcut konteyner durdurulur.

## Verilerin kalıcılığı

Betiğin oluşturduğu konteyner geçicidir ve herhangi bir Docker volume'u
bağlamaz. Bu nedenle konteyner silindiğinde konteyner içindeki tarayıcı profili,
indirmeler ve oturum değişiklikleri de kaybolur. Docker image'ı ise sistemde
kalır.

Bu davranış temiz ve geçici oturumlar için uygundur. Kalıcı veri isteniyorsa
önce Kasm image'ının dizin yapısı ve izinleri doğrulanmalı, ardından uygun bir
Docker volume'u ayrıca bağlanmalıdır.

## Güvenlik notları

- Port, `127.0.0.1` üzerinde yayımlandığı için yalnızca yerel sistemden
  erişilebilir.
- VNC parolası `docker run` komutunun argümanlarına doğrudan yazılmaz; standart
  giriş üzerinden `--env-file` seçeneğine aktarılır.
- Parola konteyner ortam değişkeni olarak kullanıldığından Docker yönetim
  yetkisine sahip kullanıcılar tarafından incelenebilir.
- Betik root olarak çalıştırılmamalıdır. Kullanıcının Docker erişimi doğru
  şekilde yapılandırılmalıdır.
- Image sürümü sabitlenmiştir. Sürüm değişikliği yapılmadan önce yeni image'ın
  sürüm notları ve uyumluluğu kontrol edilmelidir.

## Hata yönetimi

Betik aşağıdaki durumları denetler:

- Docker komutunun bulunmaması
- Docker servisine erişilememesi
- Boş VNC parolası girilmesi
- Aynı isimli durmuş bir konteyner bulunması
- Konteynerin başlatılamaması
- Konteynerin açılıştan hemen sonra durması
- Web arayüzünün 30 saniye içinde yanıt vermemesi
- `logs` komutuna geçersiz satır sayısı verilmesi
- `open` komutu sırasında `xdg-open` aracının bulunmaması

`status`, `logs` ve `open` gibi etkileşimli komutlarda oluşan beklenen hatalar
ana komut döngüsünü kapatmaz.

## Sorun giderme

### Docker servisine erişilemiyor

Servis durumu kontrol edilmelidir:

```bash
systemctl status docker.service
```

Gerekirse servis başlatılabilir:

```bash
sudo systemctl start docker.service
```

Kullanıcı yetkisi şu komutla sınanabilir:

```bash
docker info
```

### Aynı isimli durmuş konteyner var

Betik güvenlik amacıyla mevcut durmuş konteyneri kendiliğinden silmez. Durum
incelendikten sonra konteyner kaldırılabilir:

```bash
docker ps -a --filter name=tor-browser
docker rm tor-browser
```

### 6901 numaralı port kullanımda

Portu kullanan süreç veya konteyner kontrol edilebilir:

```bash
ss -ltnp 'sport = :6901'
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

Farklı bir port kullanmak için betikteki aşağıdaki değer değiştirilebilir:

```bash
readonly PORT="6902"
```

### Web arayüzü açılmıyor

Önce durum ve günlükler incelenmelidir:

```text
tor> status
tor> logs 100
```

Komut satırından bağlantı da sınanabilir:

```bash
curl -kI https://127.0.0.1:6901
```

### Konteyneri betik dışında durdurma

```bash
docker stop tor-browser
```

Konteyner `--rm` ile oluşturulmuşsa durduktan sonra otomatik silinir.

## Yapılandırmayı değiştirme

Betiğin başındaki sabitler düzenlenerek image, konteyner adı, adres ve port
değiştirilebilir:

```bash
readonly CONTAINER_NAME="tor-browser"
readonly IMAGE="kasmweb/tor-browser:1.19.0"
readonly HOST="127.0.0.1"
readonly PORT="6901"
```

Güvenlik gereksinimi yoksa bile `HOST` değerinin `0.0.0.0` yapılması önerilmez;
bu değişiklik arayüzü yerel ağ arabirimlerine açabilir.

## Kaldırma

Kurulan komut kaldırılabilir:

```bash
rm ~/.local/bin/tor-browser
```

Docker image'ını da kaldırmak için önce çalışan konteyner bulunmadığından emin
olunmalı, ardından aşağıdaki komut uygulanmalıdır:

```bash
docker image rm kasmweb/tor-browser:1.19.0
```

Bu son komut yalnızca Docker image'ını siler; betik dosyasını etkilemez.

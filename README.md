# Linux komut satırı araçları

Günlük işleri tek komuta indiren yedi bağımsız Bash aracı. Belirli bir dağıtıma bağlı değildir: Fedora, Debian, Ubuntu, Arch, openSUSE ve benzeri sistemlerde çalışır. Her araç tek dosyadır; yalnızca istediğinizi kurabilirsiniz.

## Araçlar

| Araç | Ne işe yarar? | Gerekenler |
|---|---|---|
| [`ipinfo`](ipinfo/README.md) | Genel IP, konum, sağlayıcı ve TLS raporu; isteğe bağlı hız testi | `curl`, `jq` |
| [`not`](not/README.md) | Terminalde klasörlü ve etiketli not defteri | `python3` (yazma ekranı için) |
| [`buluta-yedekle`](buluta-yedekle/README.md) | Obsidian yedeklerini ve dosyaları Google Drive'a yükler | `rclone` |
| [`rftw`](rftw/README.md) | reconFTW ile alan adı keşfi ve güvenlik taraması | Docker, `curl` |
| [`nessus-docker`](nessus-docker/README.md) | Nessus zafiyet tarayıcısını kurar, yönetir, yedekler | Docker |
| [`kubuntu-webtop`](kubuntu-webtop/kubuntu-webtop-README.md) | Tarayıcıda açılan KDE masaüstü konteynerini yönetir | Docker |
| [`tor-browser`](tor-baslat/README-torbrowser.md) | Tor Browser'ı geçici bir konteynerde açar | Docker |

### ipinfo

İnternete hangi IP adresiyle çıktığınızı, bu adresin yaklaşık konumunu ve sağlayıcısını gösterir. VPN'in çalışıp çalışmadığını görmek için kullanışlıdır. `ipinfo test` indirme, yükleme ve gecikmeyi de ölçer.

### not

Notları kendi bilgisayarınızda klasörler hâlinde tutar. Ekleme, düzenleme, arama, etiketleme, sabitleme ve Markdown olarak dışa aktarma yapar. İlk çalıştırmada boş başlar.

### buluta-yedekle

Parametresiz çalışınca en yeni Obsidian ZIP yedeğini Google Drive'a yükler. Yüklenen kopyayı doğruladıktan sonra daha eski yedekleri siler. Dosya veya klasör verirseniz onları, `--zip` ile sıkıştırarak da, yükler.

### rftw

Bir alan adının alt alanlarını, açık servislerini ve olası zafiyetlerini bulan [reconFTW](https://github.com/six2dez/reconftw) aracını Docker içinde çalıştırır. Tarama modlarını, API anahtarlarını ve sonuçları yönetir. Aktif taramalar için izniniz olduğunu `--ack-scope` ile onaylamanızı ister.

### nessus-docker

Tenable Nessus'u yalnızca kendi bilgisayarınızdan erişilen bir konteyner olarak kurar. Başlatma, durdurma, günlük izleme, yedek alma ve geri yükleme yapar. Docker kurulu değilse onu da kurar.

### kubuntu-webtop

Tarayıcı üzerinden kullanılan LinuxServer Webtop (Ubuntu + KDE) konteynerini başlatır, durdurur, günceller ve siler. Konteyneri kendisi oluşturmaz; önceden var olmalıdır.

### tor-browser

Tor Browser'ı kapatınca silinen bir konteynerde başlatır ve tarayıcınızdan erişmenizi sağlar. Yalnızca kendi bilgisayarınızdan açılır. Oturum verisi kalıcı değildir.

## Kurulum

```bash
git clone https://github.com/erdognae/arclinux-wrappertools.git
cd arclinux-wrappertools
mkdir -p ~/.local/bin

# İstediğiniz araçları seçin
install -m 755 ipinfo/ipinfo not/not buluta-yedekle/buluta-yedekle rftw/rftw \
  nessus-docker/nessus-docker kubuntu-webtop/kubuntu-webtop tor-baslat/tor-browser \
  ~/.local/bin/
```

Komut bulunamazsa `~/.local/bin` dizinini `PATH` değişkenine ekleyin:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

Her aracın yardımı: `araç-adı --help`. `tor-browser` ise açıldıktan sonra `help` yazılarak yardım verir.

## Docker kurulumu

Yalnızca `rftw`, `nessus-docker`, `kubuntu-webtop` ve `tor-browser` için gerekir.

| Dağıtım | Komut |
|---|---|
| Debian 13 ve üstü | `sudo apt install docker.io docker-cli` |
| Ubuntu, Debian 12 | `sudo apt install docker.io` |
| Fedora | `sudo dnf install moby-engine docker-cli` |
| Arch, Manjaro | `sudo pacman -S docker` |
| openSUSE | `sudo zypper install docker` |
| RHEL, Rocky, AlmaLinux | [Docker'ın kendi deposu](https://docs.docker.com/engine/install/) |

Ardından servisi başlatın:

```bash
sudo systemctl enable --now docker.service
```

Docker'ı `sudo` olmadan kullanmak için aşağıdaki komutu çalıştırıp oturumu yeniden açın. `rftw` ve `tor-browser` bunu gerektirir; diğer ikisi gerektiğinde `sudo` kullanır.

```bash
sudo usermod -aG docker "$USER"
```

> `docker` grubu, root yetkisine yakın güç verir. Yalnızca güvendiğiniz hesapları ekleyin.

## Uyumluluk

Araçların Docker veya internet gerektirmeyen komutları şu sistemlerin konteyner imajlarında denendi: Fedora 45, Debian 13, Ubuntu 26.04, openSUSE Tumbleweed, openSUSE Leap 16.1, Arch Linux ve Alpine 3.25.

- Alpine'da önce `bash` kurulmalıdır. `nessus-docker protect` ve `kubuntu-webtop permissions` için `shadow` paketi de gerekir.
- Docker araçları Podman ile denenmedi.
- macOS desteklenmez.

## Güvenlik ve sorumluluk

- `rftw` ve `nessus-docker` yalnızca size ait veya yazılı izin aldığınız sistemlerde kullanılmalıdır.
- Repoda kişisel veri, parola veya API anahtarı yoktur. Araçlar ayarlarını ve verilerini kendi ev dizininizde, `~/.config` ve `~/.local` altında tutar.

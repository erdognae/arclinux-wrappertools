# Kubuntu Webtop Yöneticisi

`kubuntu-webtop`, mevcut `ubuntu-kde` adlı LinuxServer Webtop konteynerini
başlatmak, durdurmak, açmak, incelemek, güncellemek ve silmek için hazırlanmış
bir Bash wrapper’ıdır. Betik yeni konteyner oluşturmaz.

## Gereksinimler

- Bash
- Docker ([kurulum](../README.md#docker-kurulumu))
- Mevcut `ubuntu-kde` konteyneri
- Tarayıcıyı otomatik açmak için `xdg-open`
- Hazır olma kontrolü için isteğe bağlı `curl`

## Kurulum

```bash
install -Dm755 kubuntu-webtop ~/.local/bin/kubuntu-webtop
```

Yardım metnini görüntülemek için:

```bash
kubuntu-webtop help
```

## Temel komutlar

| Komut | İşlev |
|---|---|
| `kubuntu-webtop` | Konteyneri başlatır ve web arayüzünü açar. |
| `kubuntu-webtop start` | Konteyneri başlatır. |
| `kubuntu-webtop stop` | Konteyneri düzgün biçimde durdurur. |
| `kubuntu-webtop restart` | Konteyneri yeniden başlatır. |
| `kubuntu-webtop status` | Durum, image, sağlık ve port bilgilerini gösterir. |
| `kubuntu-webtop ports` | Yayımlanan portları gösterir. |
| `kubuntu-webtop logs 200` | Son 200 günlük satırını gösterir. |
| `kubuntu-webtop follow` | Günlükleri canlı izler. |
| `kubuntu-webtop shell` | Konteyner içinde terminal açar. |

## Güncelleme

```bash
kubuntu-webtop update
```

Konteyner Docker Compose ile oluşturulmuşsa betik yeni image’ı indirir ve
servisi aynı Compose yapılandırmasıyla yeniden oluşturur. Konteyner güncelleme
öncesinde kapalıysa işlem sonunda tekrar kapatılır.

Doğrudan `docker run` ile oluşturulmuş konteynerlerde yeni image indirilir,
ancak port ve volume ayarlarını kaybetmemek için konteyner otomatik olarak
yeniden oluşturulmaz.

Yalnızca image’ı indirmek için:

```bash
kubuntu-webtop update --pull-only
```

## Konteyneri silme

Onaylı silme:

```bash
kubuntu-webtop remove
```

Onayı atlama:

```bash
kubuntu-webtop remove --yes
```

Silme işlemi konteyneri ve yazılabilir katmanını kaldırır. Docker image’ı ve
haricen bağlı volume’lar korunur. Volume’a aktarılmamış konteyner içi veriler
kaybolabilir.

## Yapılandırma

Farklı bir konteyner adı geçici olarak belirtilebilir:

```bash
KUBUNTU_CONTAINER=benim-konteynerim kubuntu-webtop status
```

Web arayüzü bekleme süresi değiştirilebilir:

```bash
KUBUNTU_READY_TIMEOUT=60 kubuntu-webtop open
```

Docker erişim izni için:

```bash
kubuntu-webtop permissions
```

Docker grubu sisteme yönetici düzeyine yakın erişim sağladığından bu seçenek
yalnızca güvenilir kullanıcı hesaplarında kullanılmalıdır.

## Kaynak

[LinuxServer Webtop belgeleri](https://docs.linuxserver.io/images/docker-webtop/)

# not

Terminalde renkli ve hızlı not almak için Bash aracıdır. Notları klasörlere ayırır, etiketler, arar, sabitler ve Markdown olarak dışa aktarır.

## Gereksinimler

- Bash 4 veya üstü, `awk`, `sed`
- Uzun metin yazma ekranı için `python3` ve curses modülü. Çoğu dağıtımda Python ile gelir; openSUSE'de `python3-curses` paketi gerekir. Yoksa `-E` ile kendi editörünüzü kullanabilirsiniz.
- `flock` (isteğe bağlı): aynı notlar iki terminalde açıkken değişiklik kaybını önler.

## Kurulum

```bash
install -Dm755 not ~/.local/bin/not
```

## Kullanım

| Komut | İşlev |
|---|---|
| `not` | Etkin klasördeki notları listeler |
| `not ekle` | Başlık, etiket ve metni sorarak not ekler |
| `not ekle -b "Toplantı" -e iş "Metin"` | Notu tek satırda ekler |
| `not goster 2` | 2 numaralı notu gösterir |
| `not duzenle 2` | Notu düzenler (`-E`: kendi editörünüzle) |
| `not sil 2` | Onay alıp siler |
| `not ara "metin"` | Etkin klasörde arar |
| `not sabitle 2` | Sabitlemeyi açar veya kapatır |
| `not klasor` | Klasörleri listeler |
| `not -k "okul"` | Klasöre geçer, yoksa oluşturur |
| `not disa notlar.md` | Markdown olarak dışa aktarır |
| `not iceri notlar.md` | Dışa aktarılan dosyayı geri yükler |
| `not menu` | Etkileşimli menüyü açar |
| `not --help` | Tüm komutlar ve kısaltmalar |

Yazma ekranında `Ctrl+S` kaydeder, `Ctrl+Q` iptal eder.

Panodan not eklemek için:

```bash
wl-paste | not ekle                       # Wayland
xclip -o -selection clipboard | not ekle  # X11
```

## Notların yeri

Notlar yalnızca kendi bilgisayarınızda, `~/.local/state/notlar/` altında tutulur ve sadece sizin hesabınız okuyabilir. Araç ilk çalıştırmada boş bir depo oluşturur; bu repoda hiçbir not bulunmaz. Silinen klasörler ve boşaltılan notlar aynı yerdeki `gecmis/` dizinine yedeklenir; `not sil` ile silinen tek bir not yedeklenmez.

Notlar şifrelenmez. Parola gibi bilgileri buraya yazmayın.

| Ortam değişkeni | Anlamı |
|---|---|
| `NOT_DIZINI` | Notların tutulacağı dizin |
| `NOT_KLASOR` | Yalnızca o komut için kullanılacak klasör |
| `VISUAL`, `EDITOR` | `-E` ile açılacak editör |

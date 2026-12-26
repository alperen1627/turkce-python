# Türkçe Python (`.trpy`)

Tamamen Türkçe anahtar kelimeler, fonksiyonlar ve hata mesajlarıyla çalışan **Türkçe Python** programlama dili.

- **Güncel sürüm:** `2.1`
- **Dosya uzantısı:** `.trpy` *(yalnızca `.trpy` desteklenir)*
- **Terminal / REPL:** `tpy` (kendi `tpy.exe` terminaliyle çalışır)
- **VS Code eklentisi:** Kurulumda otomatik kurulur, kaldırırken otomatik silinir
- **Geliştirici:** Alperen SAĞDIÇ
- **Repo:** [alperen1627/turkce-python](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Falperen1627%2Fturkce-python)

---

## Kurulum ve Güncelleme

1. [Releases](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Falperen1627%2Fturkce-python%2Freleases%2Flatest) sayfasından en güncel `TurkcePython-2.1-Kurulum.exe` dosyasını indir.
2. Kurulum sihirbazını çalıştır.
3. Yeni bir terminal açıp `tpy` yazarak etkileşimli terminali (REPL) başlatabilir veya `.trpy` dosyalarına çift tıklayabilirsin.

Mevcut kurulumu güncellemek için terminalde:

```cmd
tpy --guncelle
```

*(Ya da Başlat Menüsü'ndeki **Türkçe Python Updater** kısayolunu aç.)*

---

## İlk Programın (`merhaba.trpy`)

Dosyayı `.trpy` uzantısıyla kaydet:

```trpy
isim = sor("Adın ne: ")

eğer isim == "Alperen":
    yazdır("Hoş geldin", isim.büyük_harf())
değilse_eğer isim == "":
    yazdır("Bir isim girmedin.")
değilse:
    yazdır("Merhaba", isim)
```

Çalıştırmak için:

```cmd
tpy merhaba.trpy
```

Pencereyi beklemeden anında kapatmak için **`kapat()`** komutunu kullanabilirsin:

```trpy
eğer doğru:
    kapat()
```

---

## Terminal Komutları

| Komut | Açıklama |
|---|---|
| `tpy` | Etkileşimli terminali (REPL) başlatır |
| `tpy dosya.trpy` | `.trpy` dosyasını çalıştırır |
| `tpy -c "yazdır(2 + 3)"` | Tek satırlık kodu doğrudan çalıştırır |
| `tpy --baytkod dosya.trpy` | *(v2.x)* Bytecode VM buyruklarını gösterir |
| `tpy --guncelle` | GitHub üzerinden yeni sürümü kontrol edip kurar |
| `tpy --surum` | Kurulu sürümü gösterir |
| `tpy --yardim` | Yardım metnini gösterir |

---

## PyPI ve Hazır Kütüphaneler (v2.1)

### PyPI'dan paket indirme (`tpy indir`)
```cmd
tpy indir requests
tpy indir --liste
```
*(Sistemde Python/`pip` kurulu olmalıdır; indirilen paketler `%LOCALAPPDATA%\TurkceDil\py_paketler` klasörüne kaydedilir ve doğrudan `içe_aktar <paket>` ile kullanılır.)*

### Hazır gelen standart kütüphaneler ve Türkçe takma adlar
| Türkçe Ad | Orijinal Modül | Kullanım Örneği |
|---|---|---|
| `sistem` | `os` | `sistem.getcwd()`, `sistem.path.exists(".")`, `sistem._exit(0)` |
| `matematik` | `math` | `matematik.sqrt(16)` → `4.0` |
| `rastgele` | `random` | `rastgele.randint(1, 10)` |
| `zaman` | `time` | `zaman.sleep(1)` |
| `tarih` | `datetime` | `tarih.datetime.now()` |
| `metin_desen` | `re` | `metin_desen.findall(...)` |
| `istatistik` | `statistics` | `istatistik.mean([10, 20, 30])` |
| `tablo` | `csv` | CSV okuma / yazma |
| `dosya_yolu` | `pathlib` | `dosya_yolu.Path(".")` |
| `islem` | `subprocess` | Alt işlem çalıştırma |
| `ag` | `urllib.request` | HTTP istekleri |

---

## Yerel `.trpy` Paket Yöneticisi (`tpy paket`)

| Komut | Açıklama |
|---|---|
| `tpy paket liste` | Kurulu `.trpy` paketlerini listeler |
| `tpy paket kur mat.trpy` | Yerel `.trpy` dosyasını paket olarak kurar |
| `tpy paket kur <URL>` | URL üzerinden `.trpy` paketi indirip kurar |
| `tpy paket kaldir mat` | Kurulu paketi kaldırır |
| `tpy-paket ...` | `tpy paket` komutunun kısa yolu |

Örnek modül (`mat.trpy`):

```trpy
PI = 3.14159

işlev kare(x):
    ver x * x
```

Kurduktan sonra başka bir dosyada:

```trpy
içe_aktar mat
yazdır("kare(7) =", mat.kare(7), "PI =", mat.PI)
```

---

## Temel Komut Karşılıkları

### Anahtar Kelimeler
| Türkçe | Karşılığı | Türkçe | Karşılığı |
|---|---|---|---|
| `eğer` | `if` | `ve` | `and` |
| `değilse_eğer` | `elif` | `veya` | `or` |
| `değilse` | `else` | `değil` | `not` |
| `her` | `for` | `doğru` | `True` |
| `içinde` | `in` | `yanlış` | `False` |
| `iken` | `while` | `hiç` | `None` |
| `işlev` | `def` | `içe_aktar` | `import` |
| `ver` | `return` | `dene` | `try` |
| `sınıf` | `class` | `hata_olursa` | `except` |
| `dur` | `break` | `sonunda` | `finally` |
| `devam` | `continue` | `fırlat` | `raise` |
| `geç` | `pass` | `ile` | `with` |

### Yerleşik Fonksiyonlar ve Metotlar
- **Fonksiyonlar:** `yazdır`, `sor`, `kapat`, `uzunluk`, `aralık`, `tamsayı`, `ondalık`, `metin`, `liste`, `sözlük`, `küme`, `demet`, `mantık`, `toplam`, `en_büyük`, `en_küçük`, `sırala`, `ters`, `mutlak`, `yuvarla`, `tür`, `aç`, `numarala`, `eşle`
- **Metotlar:** `.ekle`, `.çıkar`, `.at`, `.sırala`, `.büyük_harf`, `.küçük_harf`, `.böl`, `.birleştir`, `.değiştir`, `.anahtarlar`, `.değerler`, `.öğeler`, `.oku`, `.yazdır`

---

## v1.1 ve v2.1 Farkı

- **v1.1:** Token tabanlı çevirici (transpiler) motoru.
- **v2.1:** Kendi sözcükleştirici, ayrıştırıcı, bytecode derleyici, sanal makine (VM), `tpy paket`, `tpy indir` (PyPI köprüsü) ve Türkçe standart kütüphane takma adları.

---

## Lisans

**Alperen SAĞDIÇ** tarafından geliştirilmiştir.

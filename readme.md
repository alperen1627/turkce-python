# Türkçe Python (`.trpy`)

Tamamen Türkçe anahtar kelimeler, fonksiyonlar ve hata mesajlarıyla çalışan **Türkçe Python** programlama dili.

- **Dosya uzantısı:** `.trpy` *(eski `.tr` uzantısı desteklenmez)*
- **Terminal / REPL:** `tpy` (kendi `tpy.exe` terminaliyle çalışır)
- **VS Code desteği:** Kurulum sırasında eklenti otomatik kurulur, kaldırırken otomatik silinir
- **Geliştirici:** Alperen SAĞDIÇ

---

## Kurulum

1. [Releases](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Falperen1627%2Fturkce-python%2Freleases%2Flatest) sayfasından en güncel `TurkcePython-*-Kurulum.exe` dosyasını indir.
2. Kurulum sihirbazını çalıştır.
3. Yeni bir terminal açıp `tpy` yazarak etkileşimli terminali (REPL) başlatabilir veya `.trpy` dosyalarına çift tıklayabilirsin.

> Mevcut kurulumu güncellemek için terminalde `tpy --guncelle` veya Başlat Menüsü'ndeki **Türkçe Python Updater** kısayolunu kullanabilirsin.

---

## İlk Programın (`merhaba.trpy`)

Dosyayı `.trpy` uzantısıyla kaydet ve çalıştır:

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

---

## Terminal Komutları

| Komut | Açıklama |
|---|---|
| `tpy` | Etkileşimli terminali (REPL) başlatır |
| `tpy dosya.trpy` | `.trpy` dosyasını çalıştırır |
| `tpy -c "yazdır(2 + 3)"` | Tek satırlık kodu doğrudan çalıştırır |
| `tpy --baytkod dosya.trpy` | *(v2.0)* Bytecode buyruklarını gösterir |
| `tpy --guncelle` | GitHub üzerinden yeni sürümü kontrol edip kurar |
| `tpy --surum` | Kurulu sürümü gösterir |
| `tpy --yardim` | Yardım metnini gösterir |

---

## Paket Yöneticisi ve Modül İçe Aktarma (v2.0)

v2.0 sürümünde `pip` benzeri yerel/URL paket yöneticisi ve `içe_aktar` desteği bulunur:

| Komut | Açıklama |
|---|---|
| `tpy paket liste` | Kurulu paketleri listeler |
| `tpy paket kur mat.trpy` | Yerel `.trpy` dosyasını paket olarak kurar |
| `tpy paket kur <URL>` | URL üzerinden paket indirip kurar |
| `tpy paket kaldir mat` | Kurulu paketi kaldırır |
| `tpy-paket ...` | `tpy paket` komutunun kısa yolu |

Örnek modül (`mat.trpy`):

```trpy
PI = 3.14159

işlev kare(x):
    ver x * x
```

Kurduktan sonra başka bir dosyada kullanmak için:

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

*(v1.1 ayrıca `den`, `olarak`, `küresel`, `sil`, `üret`, `doğrula`, `anonim`, `eşzamansız`, `bekle` kelimelerini de destekler.)*

### Yerleşik Fonksiyonlar ve Metotlar
- **Fonksiyonlar:** `yazdır`, `sor`, `uzunluk`, `aralık`, `tamsayı`, `ondalık`, `metin`, `liste`, `sözlük`, `küme`, `demet`, `mantık`, `toplam`, `en_büyük`, `en_küçük`, `sırala`, `ters`, `mutlak`, `yuvarla`, `tür`, `aç`, `numarala`, `eşle`
- **Metotlar:** `.ekle`, `.çıkar`, `.at`, `.sırala`, `.büyük_harf`, `.küçük_harf`, `.böl`, `.birleştir`, `.değiştir`, `.anahtarlar`, `.değerler`, `.öğeler`, `.oku`, `.yazdır`

---

## v1.1 ve v2.0 Farkı

- **v1.1:** Token tabanlı çevirici (transpiler) motoru.
- **v2.0:** Kendi sözcükleştirici, ayrıştırıcı, bytecode derleyici, sanal makine (VM) ve `tpy paket` yöneticisine sahiptir.

---

## Python İçinde Karışık Kullanım (PyPI Paketi)

Orijinal Python komutlarını engellemeden aynı `.py` dosyasında Türkçe + Python yazmak istersen PyPI paketini kullanabilirsin:

```bash
pip install trpy-cevirici
```

Repo: [alperen1627/pytr--cevirici](https://github.com/alperen1627/pytr--cevirici)

---

## Lisans

Bu proje **Alperen SAĞDIÇ** tarafından geliştirilmiştir.

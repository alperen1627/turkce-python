# trpy-cevirici

Orijinal Python komutlarını **engellemeden** Türkçe ve Python söz dizimini aynı `.py` dosyasında birlikte yazıp çalıştırmanı sağlayan hafif çevirici kütüphane.

- **PyPI:** `pip install trpy-cevirici`
- **Sürüm:** `1.1.2`
- **Geliştirici:** Alperen SAĞDIÇ
- **Repo:** [alperen1627/pytr--cevirici](https://github.com/alperen1627/pytr--cevirici)

---

## Kurulum ve Güncelleme

```bash
pip install trpy-cevirici
```

Mevcut kurulumu güncellemek için:

```bash
pip install --upgrade --no-cache-dir trpy-cevirici
```

---

## 1. En Kolay Kullanım: `# coding: trpy`

Dosyanın **1. veya 2. satırına** `# coding: trpy` yazman yeterli. Sonra hiçbir ekstra komut olmadan normal `python dosya.py` veya VS Code **Run (▶)** butonuyla çalıştırabilirsin.

```python
# coding: trpy

q1 = sor("Lütfen bir selam yaz: ")

eğer q1 == "merhaba":
    yazdır("Merhaba! Nasılsınız?")
değilse_eğer q1 == "selam":
    yazdır("Selam!")
else:
    print("Bilinmeyen giriş.")
```

> `#coding: trpy`, `#coding:trpy`, `# coding=trpy` ve `# -*- coding: trpy -*-` yazımlarının hepsi aynı şekilde çalışır. Tüm orijinal Python kelimeleri (`if`, `for`, `def`, `print`, `len`, `True` vb.) olduğu gibi geçerlidir.

---

## 2. Kütüphane Olarak Kullanım

### `calistir(kod)` — Metin içindeki kodu çalıştır
```python
import trpy_cevirici

trpy_cevirici.calistir("""
puanlar = liste([70, 85])
puanlar.ekle(100)
yazdır("Ortalama:", toplam(puanlar) / uzunluk(puanlar))
""")
```

### `cevir(kod)` — Standart Python koduna çevir
```python
import trpy_cevirici

py_kodu = trpy_cevirici.cevir('eğer doğru: yazdır(uzunluk([1, 2, 3]))')
print(py_kodu)  # if True: print(len([1, 2, 3]))
```

### `etkinlestir()` — Türkçe+Python `.py` modüllerini `import` et
```python
# main.py
import trpy_cevirici
trpy_cevirici.etkinlestir()

import benim_modulum  # içinde hem if/print hem eğer/yazdır olabilir
```

---

## 3. Komut Satırı (CLI) Kullanımı

```bash
# Karışık Türkçe + Python dosyasını çalıştır
trpy-cevirici dosya.py

# Scripts klasörü PATH içinde değilse
python -m trpy_cevirici dosya.py

# Dosyayı standart Python koduna çevirip ekrana yaz
trpy-cevirici --cevir dosya.py

# Standart Python koduna çevirip yeni dosyaya kaydet
trpy-cevirici --cevir dosya.py saf.py

# Tek satır çalıştır
trpy-cevirici -c "for i in aralık(3): yazdır(i)"

# Etkileşimli terminal (REPL)
trpy-cevirici
```

---

## Komut Karşılıkları

### Anahtar Kelimeler
| Türkçe | Python | Türkçe | Python |
|---|---|---|---|
| `eğer` | `if` | `ve` | `and` |
| `değilse_eğer` | `elif` | `veya` | `or` |
| `değilse` | `else` | `değil` | `not` |
| `her` | `for` | `doğru` | `True` |
| `içinde` | `in` | `yanlış` | `False` |
| `iken` | `while` | `hiç` | `None` |
| `işlev` | `def` | `aynı` | `is` |
| `ver` | `return` | `içe_aktar` | `import` |
| `sınıf` | `class` | `den` | `from` |
| `dur` | `break` | `olarak` | `as` |
| `devam` | `continue` | `dene` | `try` |
| `geç` | `pass` | `hata_olursa` | `except` |
| `küresel` | `global` | `sonunda` | `finally` |
| `sil` | `del` | `fırlat` | `raise` |
| `üret` | `yield` | `ile` | `with` |
| `doğrula` | `assert` | `anonim` | `lambda` |
| `eşzamansız` | `async` | `bekle` | `await` |

### Yerleşik Fonksiyonlar
`yazdır` (`print`), `sor` (`input`), `uzunluk` (`len`), `aralık` (`range`), `tamsayı` (`int`), `ondalık` (`float`), `metin` (`str`), `liste` (`list`), `sözlük` (`dict`), `küme` (`set`), `demet` (`tuple`), `mantık` (`bool`), `toplam` (`sum`), `en_büyük` (`max`), `en_küçük` (`min`), `sırala` (`sorted`), `ters` (`reversed`), `mutlak` (`abs`), `yuvarla` (`round`), `tür` (`type`), `aç` (`open`), `numarala` (`enumerate`), `eşle` (`zip`)

### Metotlar
`.ekle` (`.append`), `.çıkar` (`.remove`), `.at` (`.pop`), `.sırala` (`.sort`), `.büyük_harf` (`.upper`), `.küçük_harf` (`.lower`), `.böl` (`.split`), `.birleştir` (`.join`), `.değiştir` (`.replace`), `.anahtarlar` (`.keys`), `.değerler` (`.values`), `.öğeler` (`.items`), `.oku` (`.read`), `.yazdır` (`.write`)

---

## Lisans

MIT © 2026 **Alperen SAĞDIÇ**

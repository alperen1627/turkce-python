Türkçe Python (.trpy)Tamamen Türkçe anahtar kelimeler, fonksiyonlar ve hata mesajlarıyla çalışan Türkçe Python programlama dili.Dosya uzantısı: .trpy (eski .tr uzantısı desteklenmez)Terminal / REPL: tpy (kendi tpy.exe terminaliyle çalışır)VS Code desteği: Kurulum sırasında eklenti otomatik kurulur, kaldırırken otomatik silinirGeliştirici: Alperen SAĞDIÇKurulumReleases sayfasından en güncel TurkcePython-*-Kurulum.exe dosyasını indir.Kurulum sihirbazını çalıştır.Yeni bir terminal açıp tpy yazarak etkileşimli terminali (REPL) başlatabilir veya .trpy dosyalarına çift tıklayabilirsin.Mevcut kurulumu güncellemek için terminalde tpy --guncelle veya Başlat Menüsü'ndeki Türkçe Python Updater kısayolunu kullanabilirsin.İlk Programın (merhaba.trpy)Dosyayı .trpy uzantısıyla kaydet ve çalıştır:isim = sor("Adın ne: ")

eğer isim == "Alperen":
    yazdır("Hoş geldin", isim.büyük_harf())
değilse_eğer isim == "":
    yazdır("Bir isim girmedin.")
değilse:
    yazdır("Merhaba", isim)
Çalıştırmak için:tpy merhaba.trpy
Terminal KomutlarıKomutAçıklamatpyEtkileşimli terminali (REPL) başlatırtpy dosya.trpy.trpy dosyasını çalıştırırtpy -c "yazdır(2 + 3)"Tek satırlık kodu doğrudan çalıştırırtpy --baytkod dosya.trpy(v2.0) Bytecode buyruklarını gösterirtpy --guncelleGitHub üzerinden yeni sürümü kontrol edip kurartpy --surumKurulu sürümü gösterirtpy --yardimYardım metnini gösterirPaket Yöneticisi ve Modül İçe Aktarma (v2.0)v2.0 sürümünde pip benzeri yerel/URL paket yöneticisi ve içe_aktar desteği bulunur:KomutAçıklamatpy paket listeKurulu paketleri listelertpy paket kur mat.trpyYerel .trpy dosyasını paket olarak kurartpy paket kur <URL>URL üzerinden paket indirip kurartpy paket kaldir matKurulu paketi kaldırırtpy-paket ...tpy paket komutunun kısa yoluÖrnek modül (mat.trpy):PI = 3.14159

işlev kare(x):
    ver x * x
Kurduktan sonra başka bir dosyada kullanmak için:içe_aktar mat
yazdır("kare(7) =", mat.kare(7), "PI =", mat.PI)
Temel Komut KarşılıklarıAnahtar KelimelerTürkçeKarşılığıTürkçeKarşılığıeğerifveanddeğilse_eğerelifveyaordeğilseelsedeğilnotherfordoğruTrueiçindeinyanlışFalseikenwhilehiçNoneişlevdefiçe_aktarimportverreturndenetrysınıfclasshata_olursaexceptdurbreaksonundafinallydevamcontinuefırlatraisegeçpassilewith(v1.1 ayrıca den, olarak, küresel, sil, üret, doğrula, anonim, eşzamansız, bekle kelimelerini de destekler.)Yerleşik Fonksiyonlar ve MetotlarFonksiyonlar: yazdır, sor, uzunluk, aralık, tamsayı, ondalık, metin, liste, sözlük, küme, demet, mantık, toplam, en_büyük, en_küçük, sırala, ters, mutlak, yuvarla, tür, aç, numarala, eşleMetotlar: .ekle, .çıkar, .at, .sırala, .büyük_harf, .küçük_harf, .böl, .birleştir, .değiştir, .anahtarlar, .değerler, .öğeler, .oku, .yazdırv1.1 ve v2.0 Farkıv1.1: Token tabanlı çevirici (transpiler) motoru.v2.0: Kendi sözcükleştirici, ayrıştırıcı, bytecode derleyici, sanal makine (VM) ve tpy paket yöneticisine sahiptir.Python İçinde Karışık Kullanım (PyPI Paketi)Orijinal Python komutlarını engellemeden aynı .py dosyasında Türkçe + Python yazmak istersen PyPI paketini kullanabilirsin:pip install trpy-cevirici
Repo: alperen1627/pytr--ceviriciLisansBu proje Alperen SAĞDIÇ tarafından geliştirilmiştir.

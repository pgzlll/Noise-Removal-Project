# Gürültü Giderme ve Ses Temizleme Projesi

Bu proje, verilen bir ses dosyasını okuyarak gürültü giderme işlemlerini uygular, temizlenmiş ses çıktısını kaydeder ve orijinal ile temizlenmiş sinyallere ait dalga formu ve spektrogram analizlerini görselleştirir.

---

## Klasör Yapısı

```text
Proje_Sinyal/
│
├── veriler/
│   ├── Kayit.wav          → Orijinal ses dosyası (girdi)
│   └── temiz.wav          → Temizlenmiş ses dosyası (çıktı)
│
├── frekans_analizi.py     → Gürültü giderme algoritmalarını içeren modül
├── grafikler.py           → Dalga formu ve spektrogram grafiklerini üreten modül
└── main.py                → Uygulamayı başlatan ana dosya
```

---

## Gereksinimler ve Kurulum

Projenin çalışması için **Python 3.x** ve aşağıdaki kütüphanelerin yüklü olması gerekir:

* `numpy`
* `scipy`
* `matplotlib`
* `soundfile`

Kütüphaneleri kurmak için terminalde şu komutu çalıştırın:

```bash
pip install numpy scipy matplotlib soundfile
```

*(macOS/Linux ortamlarında `pip3 install numpy scipy matplotlib soundfile` kullanabilirsiniz.)*

---

## Kullanım

1. Proje dizini içinde `veriler/` klasörü oluşturun (veya mevcut klasörü kullanın).
2. İşlenecek ses dosyasını `veriler/Kayit.wav` adıyla bu klasöre yerleştirin *(mono veya stereo desteklenir)*.
3. Uygulamayı başlatın:

```bash
python main.py
```

### Çalışma Adımları

Program çalıştırıldığında sırasıyla şu işlemler gerçekleşir:

1. `frekans_analizi.py` içindeki `ses_temizle` fonksiyonu çağrılır ve `veriler/Kayit.wav` dosyası işlenir.
2. Elde edilen temizlenmiş ses `veriler/temiz.wav` olarak kaydedilir.
3. `grafikler.py` aracılığıyla analiz pencereleri sırayla açılır.

---

## Grafik Analizleri

Uygulama tamamlandığında gösterilen grafiklerin sırası şu şekildedir:

1. Orijinal sesin dalga formu
2. Orijinal sesin spektrogramı
3. Temizlenmiş sesin dalga formu
4. Temizlenmiş sesin spektrogramı
5. Orijinal ve temizlenmiş dalga formlarının üst üste karşılaştırılması
6. Orijinal ve temizlenmiş spektrogramların yan yana karşılaştırılması
7. Dalga formu farkı
8. Spektrogram farkı

---

## Notlar

* Girdi sesinin aşırı bozuk veya ağır gürültülü olması, temizleme kalitesini ve verimliliğini etkileyebilir.
* `frekans_analizi.py` (`ses_temizle` fonksiyonu) içindeki sabit parametreler, ses kaydının karakteristiğine göre düzenlenebilir.

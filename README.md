# python-process
# Python: Threading ve Multiprocessing Farkları

Bu proje; Python'da eşzamanlı programlama (concurrency) ve paralellik (parallelism) kavramlarını, **Threading** ve **Multiprocessing** kütüphaneleri üzerinden açıklamayı ve aralarındaki temel farkları somut örneklerle göstermeyi amaçlar.

Proje içerisinde 3 farklı senaryo (dosya) bulunmaktadır.

## 📁 Dosya İçerikleri ve Amaçları

### 1. Threading (İş Parçacıkları)
Bu kodun temel amacı, programın boşta geçirdiği süreleri (I/O bekleme süreleri) değerlendirmektir.

* **Nasıl Çalışır?** Kod içindeki `time.sleep(1)` komutu bekleme yaratır. Threading sayesinde bilgisayar, "Biri uyurken diğer işi yapayım" mantığıyla çalışır.
* **Teknik Detay:** Tek bir çalışan (işlemci/core) kullanılır. İşler sıraya konur ve geçişler o kadar hızlı yapılır ki, hepsi aynı anda çalışıyormuş gibi hissedilir.
* **Kullanım Alanı:** Dosya indirmek, web scraping (veri çekme) gibi işlemleri beklerken işlemciyi boş tutmamak için idealdir.

### 2. Multiprocessing (Çoklu İşlem)
Bu kodun amacı, bilgisayarın sahip olduğu tüm işlemci çekirdeklerini (CPU cores) sonuna kadar kullanmaktır.

* **Nasıl Çalışır?** İşletim sistemi her bir görev için yepyeni ve bağımsız bir program (process) açar. Sanki aynı kodu 5 kere ayrı ayrı açmışsınız gibi çalışır.
* **Teknik Detay:** İşlemler birbirini beklemez, fiziksel olarak **aynı anda** gerçekleşir.
* **Kullanım Alanı:** Ağır matematiksel hesaplamalar, görüntü işleme ve işlemciyi yoran (CPU bound) işler için kullanılır.

### 3. Kıyaslama ve Kanıt
Bu kod, yukarıdaki iki yöntemi aynı anda çalıştırarak teknik farkı kanıtlar.

* **Threading Kısmı:** ID'ler (Process ID) genellikle ana programla aynıdır veya çok yakındır; çünkü hepsi aynı çatı altındadır (Hafiftir, kaynak paylaşır).
* **Multiprocessing Kısmı:** Her işlemin ID'si tamamen farklıdır; çünkü her işe özel bellek ve işlemci ayrılır (Ağırdır, kaynak tüketimi yüksektir).

---

## 🍳 Özet: Mutfak Analojisi

Konunun daha iyi anlaşılması için iki yöntem arasındaki farkı bir mutfak örneği ile özetleyebiliriz:

> **Threading (1. Kod):**
> Mutfakta **tek bir aşçı** vardır. Aşçı çorbanın kaynamasını beklerken (bekleme süresi) boş durmaz, o arada salatayı doğrar. Aynı anda tek bir iş yapar ama boşlukları doldurduğu için işler hızlı biter.

> **Multiprocessing (2. Kod):**
> Mutfakta **birden fazla aşçı** vardır. Biri çorbayı yaparken, diğeri aynı saniyede salatayı yapar. İşler gerçekten aynı anda yürür ama mutfak daha kalabalık olur ve kaynak tüketimi artar.

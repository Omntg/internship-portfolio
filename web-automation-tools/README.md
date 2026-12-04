# Web İçeriği Otomasyonları

Web sayfalarında tekrarlanan görsel ve içerik işlerini otomatikleştirmek için geliştirdiğim küçük araçlar. Bazıları tek seferlik toplu işler için komut satırından çalışır. Bazıları sayfa yüklendiğinde veya sayfaya yeni öğe eklendiğinde çalışır.

| Araç | Çözdüğü iş | Nasıl çalışır ve ne üretir? |
| :--- | :--- | :--- |
| **Toplu WebP dönüştürücü** | Bir sayfadaki görselleri tek tek indirip dönüştürme işini otomatikleştirir. | Python ve Pillow ile WebP dosyaları oluşturur. Önceki ve sonraki dosya boyutlarını CSV’ye yazar. Selenium sürümü tarayıcıda yüklenen görselleri de inceler. |
| **Alternatif metin yardımcısı** | `alt` alanı tamamen eksik olan görseller için bir başlangıç metni sağlar. | JavaScript dosya adından metin türetir ve sayfaya sonradan eklenen görselleri gözlemler. Editör, önerilen metni görselin sayfadaki amacına göre gözden geçirir. |
| **E-posta bağlantısı maskeleme** | İletişim adresinin sayfada nasıl görüntülendiğini düzenler. | JavaScript ile mevcut ve sonradan eklenen e-posta bağlantılarını işler. Bağlantılar tıklanabilir kalır. |
| **Instagram görsel toplama denemesi** | Gönderi görsellerini daha sonra incelemek için yerelde bir araya getirir. | Selenium ile sayfada karşılaşılan gönderi görsellerini yerel klasöre kaydeder. |

Bu çalışma şirket içi bir staj projesidir. Bu nedenle kaynak kodu paylaşılmıyor.

[Portföye dön](../README.md)

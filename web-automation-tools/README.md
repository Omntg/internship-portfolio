# Web İçeriği Otomasyonları

Staj sırasında görsel optimizasyonu, erişilebilirlik ve web içeriği inceleme işleri için hazırlanan küçük araçlar.

| Araç | İş akışı | Çıktı |
| --- | --- | --- |
| Toplu WebP dönüştürücü | Sayfadaki görselleri bulur, WebP olmayanları Pillow ile dönüştürür. Selenium sürümü tarayıcıda yüklenen görselleri de inceler. | WebP dosyaları ve boyut karşılaştırmasını içeren CSV raporu |
| Alternatif metin yardımcısı | `alt` niteliği eklenmemiş görsellerde dosya adından bir başlangıç metni türetir. Sayfaya sonradan eklenen görselleri de işler. | Örneğin `seramik-atolyesi.jpg` için dosya adından türetilen bir alternatif metin |
| E-posta bağlantısı maskeleme | JavaScript ile e-posta bağlantılarının sayfadaki gösterimini düzenler ve tıklanabilirliği korur. | Statik ve dinamik sayfa içeriğinde çalışan e-posta bağlantıları |
| Instagram görsel toplama denemesi | Selenium tabanlı prototip, gönderi görsellerini incelemek üzere yerel olarak kaydeder. | Yerel görsel koleksiyonu |

Dosya adından türetilen alternatif metin, görselin sayfadaki amacına göre editör tarafından gözden geçirilir.

[Portföye dön](../README.md)

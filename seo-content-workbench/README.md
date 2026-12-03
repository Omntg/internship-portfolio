# SEO Blog İçeriği Prototipleri

Editörün konu, hedef kitle ve anahtar kelime seçimlerini bir blog yazısı brief’ine dönüştüren iki staj prototipi.

| Prototip | Girdi ve işlev | Çıktı |
| --- | --- | --- |
| Blog brief API’si | FastAPI ve Pydantic ile konu, hedef kitle, ton, anahtar kelimeler, dil, uzunluk ve referans URL’lerini yapılandırır. | Modele verilecek yazım talimatı |
| Yerel blog yazarı | Python komut satırı uygulaması, brief’ten bir istem oluşturup Ollama üzerinden yerel dil modeline iletir. | Blog yazısı taslağı |

## Örnek brief

- **Konu** · Küçük balkonlarda yetiştirilebilecek bitkiler
- **Hedef kitle** · İlk kez balkon bahçesi kuranlar
- **Anahtar kelimeler** · Balkon bahçeciliği, saksıda bitki yetiştirme
- **Örnek yazım talimatı** · Yeni başlayanlara uygun bir Türkçe rehber oluştur. Önce güneş alma süresini değerlendirmeyi anlat, ardından saksı seçimi ve sulama için uygulanabilir öneriler ver.

[Portföye dön](../README.md)

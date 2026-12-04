# SEO Blog İçeriği Prototipleri

Editörün konu, hedef kitle ve anahtar kelime seçimlerini bir blog yazısı brief’ine dönüştüren iki staj prototipi.

| Prototip | Girdi ve işlev | Çıktı |
| --- | --- | --- |
| Blog brief API’si | FastAPI ve Pydantic ile konu, hedef kitle, ton, anahtar kelimeler, dil, uzunluk ve referans URL’lerini yapılandırır. | Modele verilecek yazım talimatı |
| Yerel blog yazarı | Python komut satırı uygulaması, brief’ten bir istem oluşturup Ollama üzerinden yerel dil modeline iletir. | Blog yazısı taslağı |

## Çalışma akışı

Brief API’si form verisi gönderildiğinde alanları normalleştirir ve yapılandırılmış yazım talimatı döndürür. Komut satırı prototipi ayrı çalışır. Başlık, konu açıklaması ve anahtar kelimelerden bir istem oluşturup yerel modele gönderir. Böylece editör hazırlık aşamasında yazım talimatını, üretim aşamasında makale taslağını inceleyebilir.

[Portföye dön](../README.md)

# SEO Blog İçeriği Prototipleri

Bir blog yazısı hazırlarken editörün konu, hedef kitle, yazı dili ve anahtar kelimelerle ilgili kararlarını modele açık biçimde iletmesi gerekir. Bu işin iki aşamasını ayrı prototiplerle ele aldım. İlkinde yazım talimatı hazırlanıyor, ikincisinde yerel bir modelle taslak üretiliyor.

## Yazım talimatı hazırlayan API

FastAPI, editörün girdiği konu, hedef kitle, ton, dil, uzunluk, anahtar kelimeler ve notları Pydantic ile doğrular. Alanlar düzenlenir ve giriş ile alt başlık yapısını tarif eden bir yazım istemine dönüştürülür. API’nin çıktısı editörün inceleyebileceği yazım talimatıdır.

## Yerel taslak üreticisi

Komut satırı uygulaması başlık, konu açıklaması, anahtar kelimeler, ton ve uzunluğu alır. Bu bilgilerden bir istem oluşturur ve Ollama üzerinden Gemma’ya gönderir. Terminalde hem oluşan istem hem de modelin yazdığı makale taslağı gösterilir.

**Teknolojiler** · Python, FastAPI, Pydantic, Ollama ve Gemma.

Bu çalışma şirket içi bir staj projesidir. Bu nedenle kaynak kodu paylaşılmıyor.

[Portföye dön](../README.md)

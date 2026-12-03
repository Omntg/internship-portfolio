# Çok Modlu Sosyal Medya İçerik Aracı

Bir konu veya yüklenen görselden sosyal medya gönderisi taslağı, metin tarifinden ise görsel üreten staj projesi. Web arayüzü içerik ekibine başlık, gönderi metni, etiket ve görsel seçeneklerini tek yerden sunar.

Görselden gönderi akışı iki aşamalı çalışır. LLaVA görseli betimler, Gemma bu betimlemeyi seçilen metin uzunluğuna göre bir gönderi taslağına dönüştürür.

## Örnek görsel ve gönderi

<img src="generated-coast.png" alt="Yapay zekâyla üretilmiş siyah beyaz kayalık sahil manzarası" width="480">

*Projenin kayıtlı görsel üretim çıktılarından bir örnek.*

Aşağıdaki kurgusal gönderi, başlık, metin ve etiketlerin kullanıcıya nasıl sunulduğunu göstermek için portföyde hazırlandı.

| Alan | Örnek |
| --- | --- |
| Brief | Instagram’da doğa fotoğrafçılığına yeni başlayanlara hitap eden, kısa ve samimi bir gönderi |
| Başlık | Kayalık kıyıda bir sabah |
| Gönderi metni | Dalgalar kayaların arasından çekilirken kıyıda bambaşka çizgiler beliriyor. Bir dahaki yürüyüşünde aynı manzarayı siyah beyaz kadrajlamayı dene. |
| Etiketler | #DoğaFotoğrafçılığı · #SiyahBeyazFotoğraf · #KıyıManzarası |

## Kullanım akışları

| Girdi | İşlem | Çıktı |
| --- | --- | --- |
| Konu, platform, hedef kitle ve ton | Dil modeli brief’e göre metin üretir. | Başlık, gönderi metni ve etiketler |
| Görsel tarifi | Tarif zenginleştirilir. SDXL görseli üretir ve isteğe bağlı rafine eder. | Üretilen görsel |
| Yüklenen görsel | LLaVA görseli betimler. Gemma betimlemeyi gönderi metnine dönüştürür. | Görsel betimlemesi, başlık, metin ve etiketler |
| Örnek Instagram gönderileri | Komut satırındaki analiz akışı, yazı üslubu ve etiket kullanımını özetler. | Yeni taslağa yön veren üslup özeti |

```mermaid
flowchart TD
    A["İçerik brief’i"] --> D["Gemma / Ollama"]
    B["Yüklenen görsel"] --> C["LLaVA ile betimleme"]
    C --> D
    D --> E["Başlık, metin ve etiketler"]
    F["Görsel tarifi"] --> G["Görsel istemi hazırlama"]
    G --> H["SDXL ile üretim"]
    H -->|"İsteğe bağlı"| I["SDXL Refiner"]
```

## Teknik yapı

- **FastAPI ve JavaScript** metin üretimi, görsel üretimi, görsel yükleme ve iyileştirme akışlarını arayüze bağlar.
- **Ollama, Gemma ve LLaVA** metin üretimi ve yüklenen görselin betimlenmesini yürütür.
- **Hugging Face Inference ve Diffusers** SDXL ile görsel üretimi ve isteğe bağlı iyileştirme için kullanılır.
- **Python ile çıktı ayrıştırma ve değerlendirme** model yanıtını başlık, gönderi metni ve etiketlere ayırır. Komut satırı akışı metin uzunluğu ve giriş cümlesi gibi ölçütleri değerlendirir.

## English summary

Built a multimodal content tool with three flows: brief to social copy, prompt to image, and uploaded image to post. FastAPI connects a web interface to Gemma and LLaVA on Ollama and to an SDXL generation and refinement pipeline.

[Portföye dön](../README.md)

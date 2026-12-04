# Çok Modlu Sosyal Medya İçerik Aracı

Sosyal medya içeriği hazırlarken bazen elde bir konu, bazen de kullanılacak bir görsel olur. Bu projede her iki başlangıç noktası için ayrı iş akışı geliştirdim. Araç ayrıca metinle tarif edilen bir sahneden gönderide kullanılabilecek görsel üretir.

## Kullanıcı ne yapabilir?

| Başlangıç noktası | Uygulama ne yapar? | Sonuç |
| :--- | :--- | :--- |
| Konu, platform, hedef kitle ve ton | Gemma brief’i işler ve metni seçilen kitle ile tona göre yazar. | Başlık, gönderi metni ve etiketler |
| Yüklenen görsel | LLaVA görseli betimler. Gemma betimlemeyi seçilen uzunlukta bir gönderiye dönüştürür. | Görsel betimlemesi ve gönderi taslağı |
| Üretilecek görselin tarifi | Sistem tarifi görsel modele uygun bir isteme dönüştürür. SDXL görüntüyü üretir, kullanıcı isterse iyileştirme adımı uygulanır. | Üretilen görsel |

## Uygulamanın ürettiği görsel

<img src="generated-coast.png" alt="Uygulamanın ürettiği siyah beyaz kayalık sahil manzarası" width="480">

## Teknik yapı

```mermaid
flowchart LR
    A["İçerik brief’i"] --> D["Gemma"]
    B["Yüklenen görsel"] --> C["LLaVA · betimleme"] --> D
    D --> E["Gönderi metni ve etiketler"]
    F["Görsel tarifi"] --> G["Görsel istemi"] --> H["SDXL · görsel üretimi"]
```

**Uygulama.** JavaScript arayüzü, kullanıcının seçtiği işlemi ilgili FastAPI uç noktasına gönderir. Metin yanıtları başlık, içerik ve etiket alanlarına ayrılarak ekrana taşınır.

**Model katmanı.** Gemma ve LLaVA, Ollama üzerinden çalışır. Görsel üretiminde Hugging Face Inference, isteğe bağlı SDXL iyileştirmesinde Diffusers kullanılır.

**Üslup analizi.** Ayrı komut satırı akışı, referans Instagram gönderilerindeki yazı üslubunu ve etiket kullanımını özetleyerek taslağa girdi sağlar.

## English summary

A content tool with three workflows: drafting posts from a brief, turning an uploaded image into a post, and generating an image from a text description. It uses FastAPI, Gemma and LLaVA on Ollama, and SDXL for image generation.

Bu çalışma şirket içi bir staj projesidir. Bu nedenle kaynak kodu paylaşılmıyor.

[Portföye dön](../README.md)

# RAG Tabanlı Sosyal Medya İçerik Prototipi

Web sayfalarından derlenen bilgiyi kullanarak sosyal medya gönderileri hazırlayan bir Retrieval-Augmented Generation (RAG) prototipi. Kullanıcı bir konu ve kaynak URL’leri girer, platformu, tonu, hedef kitleyi ve metin uzunluğunu seçer.

Prototipin odağı, seçilen web sayfalarındaki ilgili bilgiyi metin üretiminden önce bulmaktır. Model, aynı kaynak bağlamını taslak oluştururken ve taslağı değerlendirirken kullanır.

## Nasıl çalışıyor?

```mermaid
flowchart TD
    A["Web sayfaları"] --> B["Metin çıkarma ve bölümleme"]
    B --> C["Embedding ve ChromaDB"]
    D["Kullanıcı brief’i"] --> E["İlgili bölümleri getirme"]
    C --> E
    E --> F["Taslak üretimi"]
    F --> G["Modelle değerlendirme"]
    G --> H["Revizyon ve son taslak"]
```

- **İndeksleme.** Web sayfaları temizlenir ve bölümlere ayrılır. Sentence Transformers ile elde edilen vektörler, kaynak bilgileriyle birlikte ChromaDB’de saklanır.
- **Bilgi getirme.** İlgili metin parçaları sorguya göre seçilir. Birden fazla URL olduğunda sonuçların kaynaklar arasında dengelenmesi hedeflenir.
- **Taslak ve revizyon.** Dil modeli önce taslağı yazar, sonra sorunları ve düzeltme önerilerini çıkarır. Son aşama, bu önerileri ve bulunan bağlamı kullanarak gönderiyi revize eder.

## Örnek çıktı

Kurgusal bir kütüphane duyurusu üzerinden taslak ile revizyon arasındaki fark:

| Aşama | Örnek |
| --- | --- |
| Kaynak bağlamı | Cumartesi günü ücretsiz kitap takası var. Her katılımcı en fazla üç kitap getirebilir. |
| İlk taslak | Bu hafta sonu kitap takasında buluşalım! |
| Değerlendirme | Etkinliğin günü, katılım koşulu ve ücret bilgisi eksik. |
| Revize taslak | Cumartesi günü ücretsiz kitap takasında buluşalım. Okuduğun en fazla üç kitabı getir ve yeni bir hikâyeyle eve dön. |

**Teknolojiler** · Python, ChromaDB, Sentence Transformers, LangChain, Ollama, Playwright

[Portföye dön](../README.md)

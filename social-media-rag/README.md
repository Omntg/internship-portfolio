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

## İndeks ve taslak ne zaman oluşturulur?

URL’ler işlendiğinde temizlenen sayfa içerikleri kaynak bilgileriyle birlikte ChromaDB’ye yazılır. Kullanıcı bir gönderi brief’i verdiğinde ilgili parçalar aranır. Aynı istek içinde taslak, değerlendirme ve revizyon aşamaları çalışır. Çıktı, revize edilmiş gönderi metni ve iyileştirme bulgularıdır.

**Teknolojiler** · Python, ChromaDB, Sentence Transformers, LangChain, Ollama, Playwright

[Portföye dön](../README.md)

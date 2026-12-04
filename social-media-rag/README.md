# Kaynaklı Sosyal Medya İçeriği · RAG Prototipi

Bir gönderinin ürün, hizmet veya etkinlikle ilgili belirli bilgilere dayanması gerektiğinde içerik ekibi önce ilgili sayfaları okur ve kullanılacak ayrıntıları seçer. Bu prototipte kullanıcı bir konu ve kaynak adresleri verir. Sistem sayfalardan konuyla ilgili parçaları bulur, taslağı bu bilgilerle yazar ve revize eder.

## Kullanıcıdan alınan bilgiler

Gönderinin konusu ve kaynak URL’leri. Kullanıcı ayrıca platformu, hedef kitleyi, tonu ve metin uzunluğunu belirler. Çıktı, revize edilmiş gönderi metni, etiketler ve taslakta iyileştirilen noktaların dökümüdür.

## Kaynak bilgisi taslağa nasıl giriyor?

```mermaid
flowchart LR
    A["Kaynak sayfalar"] --> B["Metin parçaları"]
    B --> C[("ChromaDB")]
    D["Konu ve yayın tercihleri"] --> E["İlgili parçaları getir"]
    C --> E
    E --> F["Taslak"]
    F --> G["Değerlendirme ve revizyon"]
```

1. **İndeksleme.** Sayfa metni çıkarılır, temizlenir ve bölümlere ayrılır. Sentence Transformers ile hesaplanan vektörler kaynak bilgileriyle birlikte ChromaDB’ye yazılır.
2. **Bilgi getirme.** Gönderi konusu arama sorgusuna dönüşür. Birden fazla URL verildiğinde arama, ilgili parçaları kaynaklar arasında dengelemeye çalışır.
3. **Yazım ve kontrol.** Dil modeli getirilen parçalarla taslağı yazar. Ayrı bir model çağrısı taslağı aynı bağlama göre değerlendirir. Son çağrı, tespit edilen sorunları ve kaynak metni kullanarak taslağı revize eder.

**Teknolojiler** · Python, Playwright, Sentence Transformers, ChromaDB, LangChain ve Ollama.

Bu çalışma şirket içi bir staj projesidir. Bu nedenle kaynak kodu paylaşılmıyor.

[Portföye dön](../README.md)

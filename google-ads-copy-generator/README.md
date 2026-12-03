# Google Ads Reklam Metni Üreticisi

Bir veya daha fazla web sayfasından Türkçe Google Ads başlık ve açıklama taslakları üreten staj projesi. Arayüz, alternatifleri karşılaştırıp seçilen metinleri CSV olarak indirmeyi sağlar.

## Problem

Bir açılış sayfasındaki hizmeti, avantajları ve eylem çağrısını kısa reklam metinlerine sığdırmak tekrar gerektirir. Bu araç sayfa içeriğini analiz eder, her başlık türü için seçenek üretir ve metinleri kullanıcıya göstermeden önce uygulama kurallarıyla denetler.

## Nasıl çalışıyor?

```mermaid
flowchart LR
    A["Web sayfası URL’leri"] --> B["İçerik çıkarma ve temizleme"]
    B --> C["Hizmet ve fayda özeti"]
    C --> D["Başlık ve açıklama adayları"]
    D --> E{"Kural denetimi"}
    E -->|"Düzeltme geri bildirimi"| D
    E -->|"Geçerli seçenekler"| F["Önizleme, seçim ve CSV"]
```

1. **İçeriği çıkarma.** Sayfa metni Playwright ve BeautifulSoup ile alınır. Tekrarlar ve menü ya da altbilgi gibi reklamla ilgisiz bölümler ayıklanır.
2. **Özetleme ve üretim.** Ollama üzerinden çalışan dil modeli, temiz metinden hizmet ve fayda özetini çıkarır. LangChain ile hazırlanan istemler hizmet, avantaj ve eylem çağrısı başlıkları ile açıklamalar üretir.
3. **Doğrulama ve yeniden deneme.** Python kuralları başlıkları 15–30, açıklamaları 70–90 karakter aralığında denetler. Büyük harf kullanımı, tekrar, özel karakterler ve bazı yanıltıcı vaatler de kontrol edilir. Başarısız adaylar için hata geri bildirimiyle yeni üretim denenir.
4. **İnsan onayı.** Kullanıcı başlık ve açıklama alternatiflerini görür, seçtiklerini reklam önizlemesinde inceler ve dışa aktarır. Açıklamalar için eylem çağrısı (CTA) seçenekleri de sunulur.

## Örnek çıktı

**Senaryo.** Kurgusal bir seramik atölyesi başlangıç seviyesine uygun dersler sunuyor. Aşağıdaki metinler portföy için hazırlandı ve projenin yerel doğrulayıcısından geçirildi.

| Alan | Reklam metni | Karakter |
| --- | --- | ---: |
| Hizmet başlığı | Seramik Atölyesi Dersleri | 25 |
| Avantaj başlığı | Küçük Gruplarla Öğrenin | 23 |
| Eylem çağrısı başlığı | Ders Takvimini İnceleyin | 24 |
| Açıklama | Başlangıç seviyesine uygun seramik derslerinde kendi parçanızı şekillendirin. | 77 |
| CTA içeren açıklama | Küçük gruplarla seramik yapımını öğrenin. Size uygun bir ders seçmek için takvime bakın. | 88 |

## Teknik yapı

| Katman | Teknoloji ve görevi |
| --- | --- |
| İçerik toplama | Playwright ve BeautifulSoup ile sayfa metnini çıkarma |
| Üretim | LangChain, Ollama ve Gemma ile özetleme ve aday üretimi |
| API ve doğrulama | FastAPI, Pydantic ve Python kuralları ile yapılandırılmış yanıt ve aday kontrolü |
| Arayüz | HTML, CSS ve JavaScript ile seçenekleri inceleme, önizleme ve CSV dışa aktarma |

Stajdaki erken sürümlerden biri Streamlit ile içerik özeti, anahtar kelime çıkarımı ve reklam üretimini bir araya getiriyordu. Sonraki prototip, FastAPI ve LangChain ile API ve dışa aktarma akışını geliştirdi.

## English summary

Built a Turkish Google Ads copy pipeline that extracts landing-page content, generates headlines and descriptions through a local LLM, and retries drafts using rule-based validation feedback. A web interface lets users preview, select, and export drafts to CSV.

[Portföye dön](../README.md)

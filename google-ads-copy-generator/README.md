# Google Ads Reklam Metni Üreticisi

Bir veya daha fazla açılış sayfasından Türkçe Google Ads başlık ve açıklama taslakları üreten staj projesi. Web arayüzünde alternatifler karşılaştırılır, seçilen reklam önizlenir ve CSV olarak indirilir.

Modelin ürettiği metinler, arayüze sunulmadan önce Python kurallarıyla denetlenir. Uygulama geçerli adayları toplar ve istenen sayıya ulaşmak için üretimi tekrarlar.

## Ekran görüntüleri

Deneme verileriyle çekilen tam sayfa görüntüleri büyütmek için görsele tıklayın.

| Reklam ayarları | Başlık seçimi | Önizleme ve dışa aktarma |
| --- | --- | --- |
| <a href="screenshots/reklam-ayarlari.jpg"><img src="screenshots/reklam-ayarlari.jpg" alt="Reklam ayarları ve boş önizlemeyi gösteren tam sayfa görüntü" width="240"></a> | <a href="screenshots/baslik-secimi.jpg"><img src="screenshots/baslik-secimi.jpg" alt="Başlık seçimi ve canlı reklam önizlemesini gösteren tam sayfa görüntü" width="240"></a> | <a href="screenshots/reklam-onizleme.jpg"><img src="screenshots/reklam-onizleme.jpg" alt="Tamamlanan reklamı, arama sonuçları önizlemesini ve dışa aktarma seçeneklerini gösteren tam sayfa görüntü" width="240"></a> |

## Nasıl çalışıyor?

```mermaid
flowchart LR
    A["Web sayfası URL’leri"] --> B["İçerik çıkarma ve temizleme"]
    B --> C["Hizmet ve fayda özeti"]
    C --> D["Başlık ve açıklama adayları"]
    D --> E{"Kural denetimi"}
    E -->|"Daha fazla aday gerekli"| D
    E -->|"Geçerli seçenekler"| F["Önizleme, seçim ve CSV"]
```

1. **İçeriği çıkarma.** Sayfa metni Playwright ve BeautifulSoup ile alınır. Tekrarlar ve menü ya da altbilgi gibi reklamla ilgisiz bölümler ayıklanır.
2. **Özetleme ve üretim.** Ollama üzerinden çalışan dil modeli, temiz metinden hizmet ve fayda özetini çıkarır. LangChain ile hazırlanan istemler hizmet, avantaj ve eylem çağrısı başlıkları ile açıklamalar üretir.
3. **Doğrulama ve yeniden deneme.** Python kuralları başlıkları 15–30, açıklamaları 70–90 karakter aralığında denetler. Büyük harf kullanımı, tekrar, özel karakterler ve bazı yanıltıcı vaatler de kontrol edilir. Uygulama, geçerli adayları biriktirir ve eksik seçenekler için yeni üretim dener.
4. **İnsan onayı.** Kullanıcı başlık ve açıklama alternatiflerini görür, seçtiklerini reklam önizlemesinde inceler ve dışa aktarır. Açıklamalar için eylem çağrısı (CTA) seçenekleri de sunulur.

## Girdi ve çıktı

Kullanıcı açılış sayfası adresini ve istediği taslak sayısını girip üretimi başlatır. Arka uç içeriği çıkarır, reklam adaylarını oluşturur ve geçerli adayların sayısı yetersizse üretimi tekrarlar. Kullanıcı seçim yaptığında önizleme güncellenir. Dışa aktarma yalnız seçilen metinleri içerir.

## Teknik yapı

| Katman | Teknoloji ve görevi |
| --- | --- |
| İçerik toplama | Playwright ve BeautifulSoup ile sayfa metnini çıkarma |
| Üretim | LangChain, Ollama ve Gemma ile özetleme ve aday üretimi |
| API ve doğrulama | FastAPI, Pydantic ve Python kuralları ile yapılandırılmış yanıt ve aday kontrolü |
| Arayüz | HTML, CSS ve JavaScript ile seçenekleri inceleme, önizleme ve CSV dışa aktarma |

Stajdaki erken sürümlerden biri Streamlit ile içerik özeti, anahtar kelime çıkarımı ve reklam üretimini bir araya getiriyordu. Sonraki prototip, FastAPI ve LangChain ile API ve dışa aktarma akışını geliştirdi.

## English summary

Built a Turkish Google Ads copy pipeline that extracts landing-page content, generates headlines and descriptions through a local LLM, and generates additional candidates when too few pass rule-based validation. A web interface lets users preview, select, and export drafts to CSV.

[Portföye dön](../README.md)

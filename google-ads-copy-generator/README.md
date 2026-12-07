# Google Ads Reklam Metni Üreticisi

Bir reklam metni hazırlarken önce açılış sayfasını okuyup hizmeti, müşteriye sağladığı faydayı ve istenen eylemi ayırmak gerekir. Bu staj projesi, o hazırlığı bir web arayüzüne taşıyor. Kullanıcı bir veya daha fazla sayfa adresi giriyor, Türkçe başlık ve açıklama seçeneklerini inceliyor ve kendi reklam taslağını oluşturuyor.

## Kullanım akışı

1. **Reklamı tanımla.** Sayfa adresini ve kaç seçenek istediğini gir. Gerektiğinde hedef kitleyi ve yazım tonunu belirt.
2. **Metinleri seç.** Hizmet tanımı, avantaj ve eylem çağrısı için ayrı başlık seçeneklerini incele. Kullanmak istediğin açıklamaları seç.
3. **Önizle ve indir.** Seçilen metinleri arama sonucu görünümünde birlikte kontrol et. Taslağı CSV, JSON veya TXT olarak dışa aktar.

## Ekran görüntüleri

### Reklam sonucu ve önizleme

Solda deneme verileriyle seçilen üç başlık ve açıklama, sağda bunların arama sonucu önizlemesi yer alıyor.

[![Solda seçilen reklam başlıkları ve açıklama, sağda arama sonucu önizlemesi](screenshots/reklam-onizleme.png)](screenshots/reklam-onizleme.png)

- Reklam ayarları · [Açık tema](screenshots/reklam-ayarlari-acik.png) · [Koyu tema](screenshots/reklam-ayarlari-koyu.png)
- [Başlık seçimi](screenshots/baslik-secimi.jpg)
- [Kullanıcı rehberi](screenshots/kullanici-rehberi.png)
- [Site altbilgisi](screenshots/site-altbilgisi.png)

## Teknik yapı

```mermaid
flowchart LR
    A["Açılış sayfası"] --> B["Metni çıkar ve temizle"]
    B --> C["Hizmet ve fayda özeti"]
    C --> D["Reklam metni adayları"]
    D --> E{"Kural denetimi"}
    E -->|"Seçenek eksikse"| D
    E -->|"Geçerli seçenekler"| F["Seçim ve dışa aktarma"]
```

- **Sayfayı işleme.** Playwright ve BeautifulSoup sayfa metnini alır. Temizleme adımı, menü ve altbilgi gibi reklamla ilgisi olmayan parçaları ve tekrar eden metinleri ayıklar.
- **Taslak üretimi.** LangChain, temizlenmiş bilgiyi Ollama üzerinde çalışan Gemma modeline iletir. Hizmet ve fayda özeti, farklı amaçlara göre başlık ve açıklama üretimine girdi olur.
- **Doğrulama.** Python kuralları, başlıkları 15–30 ve açıklamaları 70–90 karakter aralığında kontrol eder. Büyük harf kullanımı, tekrar ve bazı yanıltıcı vaatler de denetlenir. FastAPI, doğrulamadan geçen seçenekleri arayüze yapılandırılmış olarak döndürür.

**Teknolojiler** · Python, FastAPI, Pydantic, Playwright, BeautifulSoup, LangChain, Ollama ve JavaScript.

## English summary

A Turkish Google Ads copy tool that turns landing pages into headline and description options. A rule-based validator checks the drafts before users select, preview, and export their copy.

Bu çalışma şirket içi bir staj projesidir. Bu nedenle kaynak kodu paylaşılmıyor.

[Portföye dön](../README.md)

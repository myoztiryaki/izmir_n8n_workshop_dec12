# Sonra Bakarım 🤖
## Aşama 1: Kural Tabanlı Workflow

> "Sonra bakarım" deyip bir daha hiç açmadığımız linkler için bir bot yapıyoruz.
> Telegram'a link ya da not atıyoruz, bot onu etiketleyip tabloya kaydediyor.

**Bu aşamada yapay zekâ yok.** Her adımı biz belirliyoruz.

---

## Bugün ne kuruyoruz?

```
Telegram'dan mesaj gelir
   ↓
Link ile not ayrılır
   ↓
Link var mı?
   ├─ Evet → Sayfayı çek → Başlığı al → Kurallara göre etiketle
   └─ Hayır → "Not" olarak etiketle
   ↓
Tabloya kaydet
   ↓
Telegram'dan "Kaydedildi ✅" cevabı
```

![Ekran görüntüsü: Workflow'un tamamı](../images/00-workflow-tamami.png) 

---

## Hazırlık

### 1. n8n hesabı
- n8n Cloud deneme hesabını aç. (Sunum)
- Giriş yap ve yeni, boş bir workflow oluştur.
- Github'dan json dosyalarını indir.
- Sonra Bakarım - Asama 1 isimli json dosyasını yükle

![Ekran görüntüsü: Boş workflowa yükleme](../images/01-bos-workflow.png)

### 2. Tabloyu oluştur
n8n'in kendi tablosunu kullanacağız. Google Sheets gibi ayrı bir hesap bağlamaya gerek yok.

1. Projende **Data tables** sekmesine git.
2. **Create Data table** seç.
3. Tablo adı: `sonra_bakarim`
4. Şu sütunları ekle (hepsi metin / string):

| Sütun | Ne tutuyor? |
|---|---|
| `tarih` | Kaydın zamanı |
| `tur` | `link` ya da `not` |
| `url` | Gönderilen link |
| `baslik` | Sayfanın başlığı |
| `metin` | Linkin yanına yazdığın not |
| `etiket` | Video, Kod, Instagram, Etkinlik, Makale ya da Not |
| `ozet` | Şimdilik boş. Aşama 2'de yapay zekâ dolduracak |

![Ekran görüntüsü: Data table oluşturma](../images/03-1data-table.png)

> 💡 Kısa yol: Sana verilen CSV dosyasını **Import CSV** ile yüklersen tablo hazır gelir. 
[CSV](sonra_bakarim.csv)

![Ekran görüntüsü: Data table oluşturma](../images/03-2data-table.png)

### 3. Telegram botu (BotFather)
1. Telegram'da **@BotFather**'ı bul ve sohbeti başlat.
2. `/newbot` yaz.
3. Botuna bir isim ver. Örnek: `Sonra Bakarım`
4. Bir kullanıcı adı ver. Sonu `bot` ile bitmeli. Örnek: `sonrabakarim_merve_bot`
5. BotFather sana bir **token** verecek. Bunu kopyala, birazdan lazım olacak.

> ⚠️ Token bir şifre gibidir. Kimseyle paylaşma, ekran görüntüsünde gösterme.

![Ekran görüntüsü: BotFather sohbeti](../images/02-botfather.png)

---

## Adım adım kurulum

### Adım 1: Telegram Trigger
Workflow'u başlatan tetikleyici. Bota her mesaj geldiğinde çalışır.

- Node ekle: **Telegram Trigger**
- **Credential:** Yeni credential oluştur, BotFather'dan aldığın token'ı **Access Token** alanına yapıştır.

![Ekran görüntüsü: Telegram Trigger ayarları](../images/04-1telegram-credential.png)

- **Trigger On:** `Message`

![Ekran görüntüsü: Telegram Trigger ayarları](../images/04-2telegram-trigger.png)
 

---

### Adım 2: Mesajı Hazırla (Edit Fields)
Gelen mesajdan ihtiyacımız olan 2 bilgiyi alıyoruz.

- Node ekle: **Edit Fields (Set)**, adını `Mesajı Hazırla` yap.
- Sol taraftaki **Input** panelinden alanları sürükleyip bırak:

| Alan adı | Sürükle |
|---|---|
| `mesaj` | `message` → `text` |
| `chat_id` | `message` → `chat` → `id` |

> 💡 Sürükleyip bıraktığında n8n `{{ $json.message.text }}` gibi bir ifadeyi kendisi yazar. Senin bir şey yazmana gerek yok.

**Neden?** Telegram çok fazla bilgi gönderiyor. Biz sadece mesajın kendisini ve cevabı kime göndereceğimizi tutuyoruz.

![Ekran görüntüsü: Mesajı Hazırla](../images/05-mesaji-hazirla.png)

---

### Adım 3: Link var mı? (If)
Mesaj bir link mi, yoksa düz bir not mu?

- Node ekle: **If**, adını `Link var mı?` yap.
- Koşul: `mesaj` alanını sürükle → **String** → **contains** → `http`

İki çıkış oluşur:
- **true** → link
- **false** → not

![Ekran görüntüsü: If koşulu](../images/06-if.png)

---

### Adım 4: Sayfayı Çek (HTTP Request)
*true* çıkışına bağla. Linkteki sayfayı indiriyoruz.

- Node ekle: **HTTP Request**, adını `Sayfayı Çek` yap.
- **Method:** `GET`
- **URL:** Input panelinde **Telegram Trigger**'ı aç, `message` → `link_preview_options` → `url` alanını sürükle
- **Options → Response → Response Format:** `Text`
- **Settings → On Error:** `Continue`

> 💡 Linki neden mesajdan değil de buradan alıyoruz? Telegram mesajdaki linki önizleme için zaten ayırıyor. Mesaja link ile birlikte not da yazılsa, burada sadece temiz link gelir.

> 💡 Neden "Continue"? Bazı siteler (örneğin Instagram) içeriğini vermez. O zaman bile kayıt yapılsın, akış durmasın istiyoruz.

![Ekran görüntüsü: HTTP Request ayarları](../images/07-http-request.png)

---

### Adım 5: Başlığı Al (HTML)
İndirdiğimiz sayfadan sadece başlığı alıyoruz.

- Node ekle: **HTML**, adını `Başlığı Al` yap.
- **Operation:** `Extract HTML Content`
- **Source Data:** `JSON`, **JSON Property:** `data`
- **Extraction Values:**
  - Key: `baslik`
  - CSS Selector: `title`
  - Return Value: `Text`
- **Settings → On Error:** `Continue`

![Ekran görüntüsü: HTML node çıktısı](../images/08-html.png)

---

### Adım 6: Etiket Kuralları (Switch)
İşte kurallarımız. Linke bakıp etiketi biz belirliyoruz.

- Node ekle: **Switch**, adını `Etiket Kuralları` yap.
- Mode: **Rules**
- Her kuralda **Rename Output**'u aç ve çıkışa isim ver.
- **Options → Ignore Case:** açık (büyük/küçük harf fark etmesin)

Karşılaştırdığımız değer `mesaj`. Input panelinde **Mesajı Hazırla** node'unu açıp oradan sürükle.

| Çıkış | Kural |
|---|---|
| **Video** | `mesaj` **contains** `youtu` |
| **Kod** | `mesaj` **contains** `github` |
| **Instagram** | `mesaj` **contains** `instagram` |
| **Etkinlik** | Aşağıdaki koşullardan **herhangi biri** (OR) |
| **Makale** | Hiçbiri değilse: **Options → Fallback Output → Extra Output**, adını `Makale` yap |

**Etkinlik kuralı:** Koşulları ekledikten sonra aralarındaki **AND**'i **OR** yap.

| Değer | Operatör | Kelime |
|---|---|---|
| `mesaj` | contains | `lu.ma` |
| `mesaj` | contains | `eventbrite` |
| `mesaj` | contains | `meetup` |
| `baslik` | contains | `etkinlik` |
| `baslik` | contains | `workshop` |
| `baslik` | contains | `webinar` |

![Ekran görüntüsü: Switch kuralları](../images/09-switch1.png)
![Ekran görüntüsü: Switch kuralları](../images/09-switch2.png)
![Ekran görüntüsü: Switch kuralları](../images/09-switch3.png)

---

### Adım 7: Etiketleri yaz (Edit Fields)
Switch'in her çıkışına küçük bir Edit Fields node'u bağlıyoruz.

| Node adı | Bağlandığı yer | Alan |
|---|---|---|
| `Etiket: Video` | Switch → Video | `etiket` = `Video` |
| `Etiket: Kod` | Switch → Kod | `etiket` = `Kod` |
| `Etiket: Instagram` | Switch → Instagram | `etiket` = `Instagram` |
| `Etiket: Etkinlik` | Switch → Etkinlik | `etiket` = `Etkinlik` |
| `Etiket: Makale` | Switch → Makale | `etiket` = `Makale` |

Her birinde **Include Other Input Fields** açık olsun, böylece başlık bilgisi kaybolmaz.

> 💡 İlkini kurduktan sonra kopyala yapıştır yap, sadece adını ve etiketi değiştir.

![Ekran görüntüsü: Etiket node'larından bir örnek, diğerleri aynı](../images/10-etiketler.png)

---

### Adım 8: Linki Kaydet (Data Table)
5 etiket node'unun hepsini bu node'a bağla.

- Node ekle: **Data Table**, adını `Linki Kaydet` yap.
- **Resource:** `Row`, **Operation:** `Insert`
- **Data table:** listeden `sonra_bakarim` seç
- **Mapping:** `Map Each Column Manually`

| Sütun | Değer |
|---|---|
| `tarih` | Input panelinin altındaki **Variables and context** bölümünden `$now`'ı sürükle |
| `tur` | `link` yaz |
| `url` | **Telegram Trigger** → `message` → `link_preview_options` → `url` alanını sürükle |
| `baslik` | `baslik` alanını sürükle |
| `metin` | **Mesajı Hazırla** → `mesaj` alanını sürükle |
| `etiket` | `etiket` alanını sürükle |

`ozet` boş kalabilir, Aşama 2'de dolacak.

![Ekran görüntüsü: Linki Kaydet eşleme](../images/11-linki-kaydet.png)

---

### Adım 9: Notu Kaydet (Data Table)
*Link var mı?* node'unun **false** çıkışına bağla.

- Node ekle: **Data Table**, adını `Notu Kaydet` yap.
- **Resource:** `Row`, **Operation:** `Insert`
- **Data table:** `sonra_bakarim`
- **Mapping:** `Map Each Column Manually`

| Sütun | Değer |
|---|---|
| `tarih` | **Variables and context** bölümünden `$now`'ı sürükle |
| `tur` | `not` yaz |
| `metin` | `mesaj` alanını sürükle |
| `etiket` | `Not` yaz |

![Ekran görüntüsü: Notu Kaydet eşleme](../images/12-notu-kaydet.png)

---

### Adım 10: Telegram'a Cevap
*Linki Kaydet* ve *Notu Kaydet* node'larının ikisini de buna bağla.

- Node ekle: **Telegram** → **Send a text message**, adını `Telegram'a Cevap` yap.
- **Credential:** Adım 1'deki credential
- **Chat ID:** Input panelinde **Mesajı Hazırla**'yı aç, `chat_id` alanını sürükle
- **Text:** `Kaydedildi ✅ Etiket: ` yaz, arkasına `etiket` alanını sürükle
- **Additional Fields → Append n8n Attribution:** kapalı

![Ekran görüntüsü: Telegram cevap ayarları](../images/13-telegram-cevap.png)

---

## 🧪 Test zamanı

1. **Execute workflow**'a bas.
2. Bota sırayla şunları gönder ve her seferinde sonucu izle:

| Gönder | Beklenen etiket |
|---|---|
| Bir YouTube linki | Video |
| `bunu sonra izlerim` + bir YouTube linki | Video (not `metin` sütununa yazılır) |
| Bir GitHub linki | Kod |
| Bir Instagram linki | Instagram |
| Bir etkinlik linki | Etkinlik |
| Bir haber ya da blog linki | Makale |
| `yarın kitap önerisine bak` | Not |

3. **Data tables** sekmesinde `sonra_bakarim` tablosunu aç, kayıtları gör.

![Ekran görüntüsü: Telegram'da bot cevapları](../images/14-telegram-test.png)
![Ekran görüntüsü: Dolu tablo](../images/15-tablo-dolu.png)

---

## Takılırsan

| Sorun | Çözüm |
|---|---|
| Bot cevap vermiyor | "Execute workflow"a basıp basmadığını kontrol et. Test modunda her mesaj için tekrar basman gerekir. |
| Bir node kırmızı | Node'a tıkla, **Input** ve **Output** panellerine bak. Hata mesajı genelde ne olduğunu söyler. |
| Başlık boş geldi | Site içeriğini vermiyor olabilir. Akış yine çalışır, kayıt yapılır. |
| `url` boş geldi | Telegram o link için önizleme oluşturmamış olabilir. Telegram'da linkin altında önizleme kutusu çıkıp çıkmadığına bak. |
| Tablo bulunamadı | Data Table node'unda tabloyu listeden yeniden seç. |
| Etiket yanlış | Kuralların bunu yakalayamıyor. Bunu konuşacağız 👇 |
| Hiçbir şey çalışmıyor | Hazır JSON'u boş bir workflow'a yapıştır (Ctrl/Cmd + V), credential'ları seç. |

---

## Ne öğrendik?

- **Trigger:** Workflow'u başlatan olay
- **Node:** Tek bir iş yapan kutu
- **Veri akışı:** Her node bir öncekinin çıktısını alır
- **Sürükle-bırak:** Veriyi bir node'dan diğerine taşımak
- **If / Switch:** Kurala göre yol seçmek
- **Execution log:** Her adımda ne olduğunu görmek

---

## 🤔 Peki kurallar her şeyi yakalayabiliyor mu?

Şunları dene:
- Başlığında "etkinlik" geçmeyen bir etkinlik linki
- Bir tarif blogu linki
- Bir kariyer yazısı
- `fırın makarna tarifi` + bir tarif linki

Ne oldu?
- Hepsi **Makale** oldu. Kurallar linkin **nereden** geldiğine bakıyor ama **ne anlattığını** anlamıyor.
- Son mesajda "tarif" yazdığımız halde etiket değişmedi. `metin` sütununa da notla link birlikte yazıldı.

Teknik biri bu sorunları kod ve regex yazarak çözebilir. Peki kod yazmadan?

**Aşama 2'de** akışa bir yapay zekâ adımı ekleyeceğiz. İçeriği okuyacak, doğru etiketi koyacak, özet çıkaracak ve notu linkten kendisi ayıracak.

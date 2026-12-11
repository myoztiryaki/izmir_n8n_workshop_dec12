# Sonra Bakarım 🤖
## Aşama 2: Workflow + Bir Yapay Zekâ Adımı

> Aşama 1'de kurallar yazdık. Kurallar linkin **nereden** geldiğine baktı ama **ne anlattığını** anlamadı.
> Şimdi akışa tek bir yapay zekâ adımı ekliyoruz.

**Bu aşamada adımları hâlâ biz belirliyoruz.** Yapay zekâ sadece tek bir işi yapıyor: mesajı ve sayfayı okuyup ne olduğunu anlamak.

---

## Bugün ne kuruyoruz?

```
Telegram'dan mesaj gelir
   ↓
Link var mı?
   ├─ Evet → Sayfayı çek → Başlık ve kısa açıklamayı al ─┐
   └─ Hayır ─────────────────────────────────────────────┤
                                                         ↓
                                      🤖 AI: Bilgi Çıkar
                                   (etiket, başlık, özet, not)
                                                         ↓
                                              Tabloya kaydet
                                                         ↓
                                Telegram'dan etiket + başlık + özet
```

![Ekran görüntüsü: Aşama 2 workflow'u](../images/16-asama2-workflow.png)

### Aşama 1'den farkı ne?

| | Aşama 1 | Aşama 2 |
|---|---|---|
| Etiketi kim belirliyor? | Bizim yazdığımız kurallar | Yapay zekâ |
| Etiketleme için kaç node? | 1 Switch + 5 Edit Fields | 1 AI node |
| Not ile link aynı mesajda | Not ayrılmıyor | AI notu ayırıyor |
| Sadece not gönderince | Hep "Not" etiketi | İçeriğe göre etiket (Kitap, Tarif...) |
| Her seferinde aynı sonuç? | Evet | Adımlar aynı, AI'ın cevabı değişebilir |

---

## Hazırlık

### 1. Groq API anahtarı
Yapay zekâ modelini Groq üzerinden kullanacağız.
- https://console.groq.com/ 

1. **console.groq.com** adresine git ve giriş yap.
2. **API Keys** bölümüne gir.
3. **Create API Key** ile yeni bir anahtar oluştur.
4. Anahtarı kopyala, connect kısmına ekle.

> ⚠️ API anahtarı da bir şifre gibidir. Kimseyle paylaşma, ekran görüntüsünde gösterme.

![Ekran görüntüsü: Groq API anahtarı](../images/17-groq-api-key.png)
![Ekran görüntüsü: Groq API anahtarı](../images/17-groq-api-key2.png)

### 2. Workflow'u yükle
- Yeni, boş bir workflow oluştur.
- `Sonra Bakarım - Aşama 2` JSON dosyasını yükle.
- Telegram node'larında Aşama 1'de oluşturduğun credential'ı seç.

> 💡 Aşama 1'deki tabloyu (`sonra_bakarim`) kullanmaya devam ediyoruz. Yeni tablo oluşturmana gerek yok.

> ⚠️ **Telegram botu hakkında:** İki workflow da aynı botu kullanıyor. Telegram bir bot için aynı anda tek bir dinleyiciye izin verir. Aşama 2'yi test ederken Aşama 1 mesaj almaz. Bu normal. İkisinden birini yayına alırsan (Publish), diğeri test modunda çalışmaz.

---

## Adım adım: Ne değişti?

İlk 4 node Aşama 1 ile aynı:
**Telegram Trigger → Mesajı Hazırla → Link var mı? → Sayfayı Çek**

Değişen node'lar aşağıda.

> Mesaj hazırla, Link var mı, Sayfayı Çek nodeları aynı. 


![Ekran görüntüsü: AI: Bilgi Çıkar ayarları](../images/18-metinhazırla.png)
![Ekran görüntüsü: AI: Bilgi Çıkar ayarları](../images/19-linkvarmi.png)
![Ekran görüntüsü: AI: Bilgi Çıkar ayarları](../images/20-sayfayicek.png)

> ⚠️ **Tek bağlantı değişikliği:** *Link var mı?* node'unun **false** çıkışı Aşama 1'de *Notu Kaydet*'e gidiyordu. Aşama 2'de bu çıkış **AI: Bilgi Çıkar** node'una bağlanıyor. Notlar da yapay zekâdan geçiyor.

---

### Adım 1: Sayfa Bilgisini Al (HTML)
Aşama 1'de sayfanın sadece başlığını alıyorduk. Şimdi bir de sayfanın kısa açıklamasını alıyoruz.

- **Operation:** `Extract HTML Content`
- **Extraction Values:**

| Key | CSS Selector | Return Value | Attribute |
|---|---|---|---|
| `baslik` | `title` | Text | |
| `aciklama` | `meta[name="description"]` | Attribute | `content` |

- **Settings → On Error:** `Continue`

> 💡 **Neden sayfanın tamamı değil?** Amacımız uzun metinleri özetletmek değil, kaydettiklerimizi düzenlemek. Başlık ve kısa açıklama bunun için yeterli. Hem hızlı, hem ucuz, hem de ücretsiz limitlere takılmıyor.

![Ekran görüntüsü: Sayfa Bilgisini Al](../images/21-sayfa-bilgisi.png)

---

### Adım 2: AI: Bilgi Çıkar (Information Extractor)
Aşama 1'deki **Switch** ve **5 Etiket** node'unun yerine geçen tek node.

- Node ekle: **Information Extractor**, adını `AI: Bilgi Çıkar` yap.
- **Bağlantılar:** *Sayfa Bilgisini Al* çıkışını **ve** *Link var mı?* node'unun **false** çıkışını bu node'a bağla. Notlar da yapay zekâdan geçecek.

**Text alanı:** Etiketleri yaz, değerleri sürükle:

```
Mesaj: [Mesajı Hazırla → mesaj]
Sayfa başlığı: [baslik]
Sayfa açıklaması: [aciklama]
```

**Schema Type:** `From Attribute Descriptions`

**Attributes:** Her biri için ad, tip (String) ve açıklama yaz. Açıklama, yapay zekâya verdiğimiz talimat.

| Ad | Zorunlu | Açıklama |
|---|---|---|
| `tur` | ✅ | Mesajda bir link varsa 'link', yoksa 'not' yaz. |
| `etiket` | ✅ | Şu listeden tam olarak birini seç: Video, Kod, Tarif, Etkinlik, Kariyer, Teknik, Kitap, Haber, Diğer. Karar verirken hem kullanıcının notuna hem sayfa bilgisine bak. |
| `baslik` | ✅ | Kayıt için kısa bir Türkçe başlık. Sayfa başlığı varsa sadeleştir. Sadece not varsa notu 3-6 kelimelik bir başlığa çevir. |
| `ozet` | | İçeriğin ne olduğunu anlatan en fazla 2 cümlelik Türkçe açıklama. Yeterli bilgi yoksa uydurma, boş bırak. |
| `not` | | Kullanıcının mesajında linkin dışında yazdığı not. Link yoksa mesajın tamamı. Not yoksa boş bırak. |

> 💡 **Kural yazmak yerine tarif ediyoruz.** Aşama 1'de "youtu içeriyorsa Video" diye her durumu tek tek yazdık. Burada ne istediğimizi cümleyle anlatıyoruz.

![Ekran görüntüsü: AI: Bilgi Çıkar ayarları](../images/22-ai-bilgi-cikar1.png)
![Ekran görüntüsü: AI: Bilgi Çıkar ayarları](../images/22-ai-bilgi-cikar2.png)
![Ekran görüntüsü: AI: Bilgi Çıkar ayarları](../images/22-ai-bilgi-cikar3.png)

---

### Adım 3: Groq Chat Model
AI node'unun altındaki **Model** girişine bağlanan küçük node.

- **Model** girişindeki **+** işaretine tıkla, **Groq Chat Model** seç.
- **Credential:** Yeni credential oluştur, Groq API anahtarını yapıştır.
- **Model:** `openai/gpt-oss-120b`
- **Options → Sampling Temperature:** `0.5`

> 💡 **Temperature nedir?** Yapay zekânın ne kadar "yaratıcı" olacağı. Düşük değer daha tutarlı, yüksek değer daha çeşitli cevaplar verir.

![Ekran görüntüsü: Groq Chat Model](../images/23-groq-model.png)

---

### Adım 4: Tabloya Kaydet (Data Table)
Aşama 1'de link ve not için iki ayrı kayıt node'u vardı. Şimdi tek node yetiyor, çünkü hangi bilginin nereye yazılacağını yapay zekâ belirliyor.

- **Resource:** `Row`, **Operation:** `Insert`
- **Data table:** `sonra_bakarim`
- **Mapping:** `Map Each Column Manually`

| Sütun | Değer |
|---|---|
| `tarih` | **Variables and context** bölümünden `$now`'ı sürükle |
| `tur` | AI çıktısından `output` → `tur` |
| `url` | **Telegram Trigger** → `message` → `link_preview_options` → `url` |
| `baslik` | AI çıktısından `output` → `baslik` |
| `metin` | AI çıktısından `output` → `not` |
| `etiket` | AI çıktısından `output` → `etiket` |
| `ozet` | AI çıktısından `output` → `ozet` |

![Ekran görüntüsü: Tabloya Kaydet eşleme](../images/24-tabloya-kaydet.png)

---

### Adım 5: Telegram'a Cevap
Artık sadece etiketi değil, başlığı ve özeti de gönderiyoruz.

- **Chat ID:** **Mesajı Hazırla** → `chat_id`
- **Text:** Aşağıdaki gibi yaz, alanları sürükle:

```
Kaydedildi ✅
🏷️ [etiket]
📌 [baslik]
📝 [ozet]
```

![Ekran görüntüsü: Telegram cevabı](../images/25-telegram-cevap.png)
![Ekran görüntüsü: Telegram cevabı](../images/25-telegram-cevap2.png)
---

## 🧪 Test zamanı

1. **Execute workflow**'a bas.
2. Bota şunları gönder:

| Gönder | Aşama 1'de ne oldu? | Aşama 2'de beklenen |
|---|---|---|
| `fırın makarna tarifi` + bir tarif linki | Makale | Tarif, not ayrı kaydedilir |
| Başlığında "etkinlik" geçmeyen bir etkinlik linki | Makale | Etkinlik |
| Bir kariyer yazısı | Makale | Kariyer |
| `yarın kitap önerisine bak` | Not | Kitap, kısa bir başlıkla |

3. **Aynı linki iki kez gönder.** Özet ve başlık birebir aynı mı geldi?

![Ekran görüntüsü: Telegram'da AI cevapları](../images/26-telegram-test.png)
![Ekran görüntüsü: Tablo](../images/27-tablo.png)

> 💡 **Yapay zekâ bilmediğini tahmin eder.** Medium gibi bazı siteler sayfayı vermez. Bu durumda model sadece linkteki kelimelere bakıp konuyu tahmin eder. Tahmin çoğu zaman tutar, ama dayandığı bilgi sadece link. Bu yüzden yapay zekânın çıktısına körü körüne güvenmiyoruz, neye dayandığını biliyoruz.

---

## Takılırsan

| Sorun | Çözüm |
|---|---|
| AI node'u kırmızı, "model" hatası | Groq Chat Model'de credential'ı ve model adını kontrol et. Model çalışmıyorsa listeden başka bir model seç. |
| "Rate limit" hatası | Groq'un ücretsiz limitine takıldın. Biraz bekleyip tekrar dene. |
| Bot cevap vermiyor | Aşama 1 açık bir sekmede test modunda dinliyor olabilir. Bir bot aynı anda tek workflow'a bağlanır. |
| Özet boş geldi | Sayfa açıklama vermiyor olabilir. Talimatta "bilgi yoksa uydurma" dediğimiz için AI boş bırakıyor. |
| Etiket listede olmayan bir şey | AI talimata her zaman uymayabilir. Attribute açıklamasını daha net yazmayı dene. |

---

## Ne öğrendik?

- **AI adımı:** Akışın içinde tek bir işi yapay zekâya vermek
- **Information Extractor:** Serbest metinden yapılandırılmış bilgi çıkarmak
- **Talimat yazmak:** Kural yerine ne istediğini tarif etmek
- **Sub-node:** AI node'una bağlanan model
- **Belirsizlik:** Adımlar aynı kalsa da AI'ın cevabı değişebilir

> 💡 **Teknik biri** linki ve notu regex yazarak ayırabilir, etiketleri yüzlerce kuralla yakalamaya çalışabilir. **Kod yazmayan biri** aynı işi bir cümlelik talimatla yapay zekâya yaptırabilir.

---

## 🤔 Peki kaydettiklerimizi nasıl bulacağız?

Artık her şey düzenli kaydediliyor. Ama şunu sorsak:

> "Geçen ay kaydettiğim yapay zekâ makalesi neydi?"
> "Dünkü makarna tarifine 'pazar yapılacak' notunu ekle."

Bu workflow buna cevap veremez. Çünkü her soru farklı, her seferinde farklı adımlar gerekiyor: önce aramak, bulmak, belki güncellemek.

**Aşama 3'te** adımları bizim yerimize kendisi seçen bir **agent** kuracağız.

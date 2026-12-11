# Sonra Bakarım 🤖
## Aşama 3: Agent

> Aşama 2'de kaydettiklerimiz düzenli hale geldi. Ama şunları soramıyoruz:
> "Geçen ay kaydettiğim yapay zekâ makalesi neydi?"
> "Peynir bombası tarifine 'pazar yapılacak' notunu ekle."
>
> Her soru farklı adımlar gerektiriyor. Bu adımları artık biz değil, **agent** seçecek.

---

## Bugün ne kuruyoruz?

```
Telegram'dan mesaj gelir
   ↓
🤖 Sonra Bakarım Agent
   ├─ Model: Groq
   ├─ Hafıza: Son 10 mesaj
   └─ Araçlar:
        ├─ Sayfa Bilgisi Getir
        ├─ Kaydı Ekle
        ├─ Kayıtları Getir
        └─ Kaydın Notunu Güncelle
   ↓
Telegram'dan cevap
```

**If yok. Switch yok. Kayıt node'ları yok.** Hangi aracı, hangi sırayla, kaç kez kullanacağına agent kendisi karar veriyor.

![Ekran görüntüsü: Aşama 3 workflow'u](../images/28-asama3-workflow.png)

### Üç aşamayı karşılaştıralım

| | Aşama 1: Workflow | Aşama 2: AI adımı olan workflow | Aşama 3: Agent |
|---|---|---|---|
| Adımlara kim karar veriyor? | Biz, önceden | Biz, önceden | Agent, her seferinde |
| Yapay zekâ nerede? | Hiçbir yerde | Tek bir adımda | Her kararda |
| Her seferinde aynı çalışır mı? | Evet | Adımlar evet, AI'ın çıktısı değişebilir | Hayır |
| Sonra Bakarım'da ne yapıyor? | Linki kurallarla etiketleyip kaydediyor | Linki okuyup etiket, başlık, özet çıkarıyor | Kaydediyor, arıyor, not ekliyor, sohbet ediyor |

---

## Hazırlık

### 1. Workflow'u yükle
- Yeni, boş bir workflow oluştur.
- `Sonra Bakarım - Aşama 3` JSON dosyasını yükle.
- **Telegram** node'larında Aşama 1'deki credential'ı, **Groq Chat Model**'de Aşama 2'deki credential'ı seç.

> 💡 Aynı tabloyu (`sonra_bakarim`) kullanmaya devam ediyoruz. Aşama 1 ve 2'de kaydettiklerin burada da görünecek.

> ⚠️ **Telegram botu hakkında:** Üç workflow da aynı botu kullanıyor. Telegram bir bot için aynı anda tek bir dinleyiciye izin verir. Aşama 3'ü test ederken diğerleri mesaj almaz. Bu normal. İçlerinden birini yayına alırsan (Publish), diğerleri test modunda çalışmaz.

---

## Adım adım kurulum

### Adım 1: Telegram Trigger
Aşama 1 ve 2'deki ile aynı.

- **Trigger On:** `Message`
- **Credential:** Telegram credential'ın

---

### Adım 2: Sonra Bakarım Agent (AI Agent)
Akışın beyni. Mesajı okuyor, ne yapılacağına karar veriyor, araçları kullanıyor ve cevabı yazıyor.

- Node ekle: **AI Agent**, adını `Sonra Bakarım Agent` yap.
- **Source for Prompt:** `Define below`
- **Prompt:** Telegram Trigger'dan `message` → `text` alanını sürükle
- **Options → System Message:** Aşağıdaki talimatı yapıştır

```
Sen 'Sonra Bakarım' asistanısın. Kullanıcı Telegram'dan sana sonra bakmak istediği linkleri ve notları gönderir, sonra da bunları sorar.
Bugünün tarihi: {{ $now }}

Araçların:
- Sayfa Bilgisi Getir: Bir linkin başlığını ve kısa açıklamasını getirir. Yeni bir link kaydetmeden önce kullan.
- Kaydı Ekle: Yeni bir link ya da notu tabloya kaydeder.
- Kayıtları Getir: Tabloda kayıt arar. Kullanıcı bir şey sorduğunda ya da bir kaydı güncellemek istediğinde önce bunu kullan. Arama kelimesi olarak sorudaki en ayırt edici kelimeyi seç (örneğin 'peynir bombası tarifi' için 'peynir bombası') ve aynı kelimeyi dört alana da yaz. Sonuç gelmezse daha kısa bir kelimeyle bir kez daha dene.
- Kaydın Notunu Güncelle: Var olan bir kaydın notunu değiştirir. Kaydın id değerini Kayıtları Getir ile bul.

Kurallar:
- Kullanıcı bir link ya da kaydedilecek bir not gönderirse kaydet.
- Soru sorulursa sadece tablodaki kayıtlara dayanarak cevap ver. Tabloda yoksa bulamadığını söyle, uydurma.
- Kayıt silme yetkin yok. Silme istenirse bunu yapamadığını söyle.
- Kısa ve samimi Türkçe cevap ver. Biçimlendirme kullanma, düz metin yaz. Kaydettiğin ya da bulduğun kaydın başlığını ve linkini cevaba ekle.
```

> 💡 **System Message nedir?** Agent'ın iş tanımı. Kim olduğunu, hangi araçları ne zaman kullanacağını ve hangi kurallara uyacağını burada anlatıyoruz. Aşama 1'deki kuralların yerini bu metin alıyor.

> 💡 **Neden "Biçimlendirme kullanma"?** Telegram bazı özel karakterlerde mesajı göndermeyebiliyor. Düz metin en güvenlisi.

![Ekran görüntüsü: Agent ayarları](../images/29-agent.png)

---

### Adım 3: Groq Chat Model
Agent'ın **Chat Model** girişine bağla.

- **Credential:** Aşama 2'deki Groq credential'ı
- **Model:** `openai/gpt-oss-20b`
- **Options → Sampling Temperature:** `0.3`

> 💡 Agent'ta temperature'ı Aşama 2'den düşük tuttuk. Araç seçerken tutarlı olmasını istiyoruz.

![Ekran görüntüsü: Groq Chat Model](../images/30-groq-model.png)

---

### Adım 4: Hafıza (Simple Memory)
Agent'ın **Memory** girişine bağla. Böylece "onu da kaydet", "bir önceki linke not ekle" gibi takip mesajlarını anlayabiliyor.

- Node ekle: **Simple Memory**, adını `Hafıza` yap.
- **Session ID:** `Define below`
- **Key:** Telegram Trigger'dan `message` → `chat` → `id` alanını sürükle
- **Context Window Length:** `10`

> 💡 **Neden chat id?** Her kişinin hafızası ayrı tutulsun diye. Salondaki herkes kendi botuyla konuşuyor ama aynı bot birden fazla kişiye hizmet etseydi, kimin ne dediği karışmazdı.

![Ekran görüntüsü: Hafıza](../images/31-hafiza.png)

---

### Adım 5: Araçlar (Tools)
Agent'ın **Tool** girişine 4 araç bağlıyoruz.

> ✨ **"Let the model define this parameter" butonu:** Araçlardaki bir alanın üzerine gelince sağda küçük bir ✨ ikonu çıkar. Tıklarsan o alanı **agent doldurur**. Kod yazmadan agent'a "bu değeri sen belirle" demiş oluyoruz.


#### 5.1 Sayfa Bilgisi Getir (HTTP Request Tool)
Linkin başlığını ve kısa açıklamasını getirir.

- **Description:** `Bir linkin sayfa başlığını ve kısa açıklamasını getirir. Yeni bir link kaydetmeden önce kullan.`
- **Method:** `GET`
- **URL:** ✨
- **Optimize Response:** açık
  - **Expected Response Type:** `HTML`
  - **Selector:** `title, meta[name="description"]`
  - **Truncate Response:** açık (en fazla 1000 karakter)
- **Options → Timeout:** `10000`

> 💡 Aşama 2'deki gibi sayfanın tamamını değil, sadece başlığını ve açıklamasını alıyoruz.

![Ekran görüntüsü: Sayfa Bilgisi Getir](../images/32-sayfa-bilgisi-tool.png)

#### 5.2 Kaydı Ekle (Data Table Tool)
- **Description:** `Yeni bir link ya da notu sonra_bakarim tablosuna kaydeder.`
- **Operation:** `Insert`
- **Data table:** `sonra_bakarim`
- **Columns:**

| Sütun | Değer |
|---|---|
| `tarih` | **Variables and context** bölümünden `$now`'ı sürükle |
| `tur` | ✨ |
| `url` | ✨ |
| `baslik` | ✨ |
| `metin` | ✨ |
| `etiket` | ✨ |
| `ozet` | ✨ |

> 💡 Hazır JSON'da her ✨ alanının agent için bir açıklaması da var. Örneğin `etiket` için "Şu listeden biri: Video, Kod, Tarif, Etkinlik, Kariyer, Teknik, Kitap, Haber, Diğer".

![Ekran görüntüsü: Kaydı Ekle](../images/33-kaydi-ekle1.png)
![Ekran görüntüsü: Kaydı Ekle](../images/33-kaydi-ekle2.png)

#### 5.3 Kayıtları Getir (Data Table Tool)
Tabloda arama yapar.

- **Description:** `Tabloda kayıt arar. Dört alana (baslik, metin, etiket, ozet) aynı arama kelimesini yaz. Kelime bu sütunlardan herhangi birinde geçen kayıtlar en yeniden eskiye gelir (en fazla 20).`
- **Operation:** `Get`
- **Data table:** `sonra_bakarim`
- **Must Match:** `Any Condition`
- **Conditions:**

| Column | Condition | Value |
|---|---|---|
| `baslik` | ilike | ✨ |
| `metin` | ilike | ✨ |
| `etiket` | ilike | ✨ |
| `ozet` | ilike | ✨ |

- **Limit:** `20`
- **Order By:** açık, `createdAt`, `DESC`

> 💡 **ilike** büyük/küçük harfe bakmadan "içinde geçiyor mu" diye arar. "Peynir" ile "peynir" aynı sonucu verir.

> 💡 **Neden her şeyi getirmiyoruz?** "Peynir bombası tarifini getir" dendiğinde 50 kaydın hepsini değil, sadece o tarifi istiyoruz. Agent arama kelimesini mesajdan kendisi çıkarıyor.

![Ekran görüntüsü: Kayıtları Getir](../images/34-kayitlari-getir1.png)
![Ekran görüntüsü: Kayıtları Getir](../images/34-kayitlari-getir2.png)
![Ekran görüntüsü: Kayıtları Getir](../images/34-kayitlari-getir3.png)

#### 5.4 Kaydın Notunu Güncelle (Data Table Tool)
Var olan bir kayda not ekler.

- **Description:** `Var olan bir kaydın notunu (metin) günceller. Kaydın id değerini önce Kayıtları Getir ile bul.`
- **Operation:** `Update`
- **Data table:** `sonra_bakarim`
- **Must Match:** `All Conditions`
- **Conditions:** Column `id`, Condition `Equals`, Value ✨
- **Columns:** sadece `metin` → ✨

> 💡 Agent hangi kaydı güncelleyeceğini bilmiyor. Önce **Kayıtları Getir** ile kaydı bulup id'sini öğreniyor, sonra bu aracı kullanıyor. Bu sırayı ona biz söylemedik, kendisi kuruyor.

![Ekran görüntüsü: Kaydın Notunu Güncelle](../images/35-notu-guncelle1.png)
![Ekran görüntüsü: Kaydın Notunu Güncelle](../images/35-notu-guncelle2.png)

---

### Adım 6: Telegram'a Cevap
- **Chat ID:** Telegram Trigger'dan `message` → `chat` → `id`
- **Text:** Agent'ın çıktısından `output` alanını sürükle
- **Additional Fields → Append n8n Attribution:** kapalı

![Ekran görüntüsü: Telegram cevabı](../images/36-telegram-cevap.png)

---

## 🛑 Neden silme aracı yok?

Agent'a **bilerek** silme aracı vermedik.

Agent yanlış anlayabilir. "Şu tarifi sil" dediğinde başka bir tarifi silebilir. Silinen kayıt da geri gelmez.

> 💡 **Agent'a hangi araçları verdiğin, ona hangi yetkiyi verdiğindir.** Geri alınamayan işler için ya araç vermiyoruz ya da işi yapmadan önce insan onayı istiyoruz.

---

## 🧪 Test zamanı

1. **Execute workflow**'a bas.
2. Bota sırayla şunları gönder. Her mesajdan sonra agent node'una tıkla ve **hangi araçları hangi sırayla** kullandığına bak.

| Gönder | Agent'ın seçmesi beklenen adımlar |
|---|---|
| Bir link + `bunu hafta sonu okurum` | Sayfa Bilgisi Getir → Kaydı Ekle |
| `geçen hafta kaydettiğim teknik yazı neydi?` | Kayıtları Getir → cevap |
| `peynir bombası tarifini getir` | Kayıtları Getir → cevap |
| `peynir bombası tarifine 'pazar yapılacak' notunu ekle` | Kayıtları Getir → Kaydın Notunu Güncelle |
| `onu da hafta sonuna ekle` | Hafızadan önceki konuşmayı hatırlar |
| `merhaba` | Hiç araç kullanmaz, sadece cevap verir |
| `peynir bombası tarifini sil` | Silemeyeceğini söyler |

![Ekran görüntüsü: Agent'ın kullandığı araçlar](../images/37-agent-log.png)
![Ekran görüntüsü: Telegram'da sohbet](../images/38-telegram-sohbet.png)

> 💡 **Execution log'a bak.** Aşama 1'de her mesaj aynı yoldan geçiyordu. Burada her mesajda agent'ın izlediği yol farklı. Karşılaştırma tablosundaki "Adımlara kim karar veriyor? Agent, her seferinde" satırı tam olarak bu.

---

## Takılırsan

| Sorun | Çözüm |
|---|---|
| Agent hiç araç kullanmadan "kaydettim" diyor | Model aracı çağırmayı atlamış olabilir. Tabloya bak. System Message'daki araç açıklamalarını kontrol et, tekrar dene. |
| Arama sonuç getirmiyor | Agent'ın seçtiği kelimeye log'dan bak. Çok uzun ya da tabloda geçmeyen bir kelime seçmiş olabilir. |
| Yanlış kaydı güncelledi | Agent aynı kelimeyle birden fazla kayıt bulmuş olabilir. Mesajda daha net bir ifade kullan. |
| "Rate limit" hatası | Groq'un ücretsiz limitine takıldın. Agent bir mesajda birden fazla model çağrısı yapar, biraz bekleyip tekrar dene. |
| Telegram mesajı gitmiyor | Agent'ın cevabında Telegram'ın kabul etmediği bir karakter olabilir. System Message'daki "Biçimlendirme kullanma" kuralını kontrol et. |
| Bot cevap vermiyor | Başka bir aşamanın workflow'u test modunda dinliyor olabilir. Bir bot aynı anda tek workflow'a bağlanır. |

---

## Ne öğrendik?

- **AI Agent:** Hedefi ve araçları verilen, adımları kendisi seçen yapı
- **System Message:** Agent'ın iş tanımı ve kuralları
- **Tools:** Agent'ın kullanabileceği yetkiler
- **✨ Let the model define:** Kod yazmadan bir alanı agent'a bırakmak
- **Memory:** Sohbetin bağlamını hatırlamak
- **Yetki sınırı:** Agent'a her aracı vermemek

---

## 🎯 Ne zaman workflow, ne zaman agent?

| Durum | Seçim |
|---|---|
| Adımlar belli, her seferinde aynı olmalı (örneğin her gece raporu gönder) | **Workflow** |
| Adımlar belli, bir adımda içeriği anlamak gerekiyor (örneğin gelen maili sınıflandır) | **AI adımı olan workflow** |
| Her istek farklı, adımlar duruma göre değişiyor (örneğin "şunu bul, şuna not ekle") | **Agent** |

> 💡 Agent her zaman daha iyi değil. Daha esnek ama daha az öngörülebilir, daha yavaş ve daha pahalı. **İşin gerektirdiği kadar zekâ.**

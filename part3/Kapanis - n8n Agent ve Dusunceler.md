# Kapanış
## n8n Agent ve Biraz Düşünce

---

## 1. Bir de n8n Agent var

Bugün üç aşamada workflow kurduk. Son aşamada workflow'un içine bir AI Agent yerleştirdik. n8n'de bunun dışında yeni bir yapı daha var: **n8n Agent**.

Burada canvas yok. Modeli, talimatı, araçları ve kanalları tek bir sayfada tanımlıyorsun. İstersen bu sayfayı sohbet ederek de doldurabiliyorsun: "Bana şöyle bir agent kur" diyorsun, ayarları kendisi yapıyor. Onur'un 21 Kasım'daki workshop'unda gördüğünüz yapı buydu.

![Ekran görüntüsü: n8n Agent sayfası](../images/39-n8n-agent1.png)
![Ekran görüntüsü: n8n Agent sayfası](../images/39-n8n-agent2.png)

### Bugün kurduğumuzla aynı şey mi?

Aşama 3'teki agent'ı bir de burada kurdum. Aynı model, aynı talimat, aynı tablo araçları. Ona "Kubernetes ile ilgili ne kaydetmiştim?" diye sordum. Kayıtları getiren aracı çağırdı ve makaleyi linkiyle buldu.

![Ekran görüntüsü: Agent oturumu](../images/40-n8n-agent-session1.png)
![Ekran görüntüsü: Agent oturumu](../images/40-n8n-agent-session2.png)

### Ne zaman hangisi?

| | Workflow içindeki AI Agent | n8n Agent |
|---|---|---|
| Görünüm | Canvas, her adım görünür | Ayar sayfası, adımlar oturum kaydında |
| Ne zaman? | Agent bir akışın parçası; öncesinde ve sonrasında başka adımlar var | Agent'ın kendisi ürün; birden fazla kanaldan konuşulacak |
| Ek özellikler | Akışın içindeki her node ile birleşebilir | Zamanlanmış görevler, araç bazında insan onayı, bütçe sınırı |

### Hazırlarken yaşadıklarım

- Henüz önizleme (Preview) aşamasında.
- Sayfa bilgisini getiren aracı kuramadım: linki agent'ın kendisinin belirlemesine izin vermiyor.
- Ücretsiz Groq anahtarıyla sadece "selam" yazdım, dakikalık token limitine takıldım. Çünkü agent modele sadece mesajı değil; talimatları, araçların tanımlarını ve kanal bilgilerini de gönderiyor. Tek kelimelik bir mesaj 8000 tokeni aştı.

Yeni araçlar çok hızlı geliyor. Ama bir şey takıldığında nedenini anlayabilmek için temeli bilmek gerekiyor. Bugün temeli öğrendik.

---

## 2. Neyi, neden kullanıyoruz?

Bu workshop'u hazırlarken workflow'ların bir kısmını Claude'a MCP üzerinden kurdurdum. Evet, yapay zekâ ile neredeyse her şeyi yapabiliyoruz.

Ama şu soruyu sormak gerekiyor: **Aynı işi daha ucuza, daha az kaynakla yapabiliyorken, her seferinde yapay zekâya yaptırmaya gerek var mı?**

Bugünkü üç aşamaya bu gözle bakalım:

| Aşama | Bir mesaj için yapay zekâ çağrısı |
|---|---|
| Aşama 1: Workflow | Hiç yok |
| Aşama 2: AI adımı | Bir kez |
| Aşama 3: Agent | Duruma göre birkaç kez |

Bir workflow'u bir kez kurarsın, sonra binlerce kez çalışır ve her çalışmasında token harcamaz. Aynı işi her seferinde bir yapay zekâya yaptırırsan, her seferinde bedelini ödersin.

Doğru soru "Yapay zekâ bunu yapabilir mi?" değil. Doğru soru şu: **"Bu iş gerçekten yapay zekâ gerektiriyor mu?"**

> **İşin gerektirdiği kadar zekâ.**

---

## 3. Kaynaklar sonsuz değil

Kullandığımız her yapay zekâ aracının arkasında veri merkezleri var. Bu veri merkezlerinin çalışması için enerjiye, soğutulması için suya ihtiyaç var.

Yıl 2026 ve dünyada enerji kaynakları hâlâ kısıtlı. Bu kaynaklar uğruna hâlâ çatışmalar yaşandığını görüyoruz.

Çok basit işler için bile yapay zekâya koşuyoruz. Bir kuralla ya da basit bir workflow ile çözülecek bir işi, sırf yapabildiği için yapay zekâya vermek, evde musluğu açık bırakmaya benziyor.

Evimizde suyu boşa akıtmıyorsak, bunu da sırf yapabiliyoruz diye yapmamalıyız.

---

## 4. Maliyet bugün göründüğü gibi kalmayabilir

Bugün token maliyetleri, aynı işi bir insana yaptırmaktan daha ucuz görünebilir.

Ama:
- Bir agent tek bir mesaj için birden fazla model çağrısı yapabiliyor.
- İş büyüdükçe bu çağrılar binlerce, on binlerce kez tekrarlanıyor.
- Ücretsiz katmanlar ve fiyatlar değişebiliyor.

Bugün göze batmayan maliyet, ölçek büyüdüğünde ilk fark edilen kalem olabilir. Bunu baştan hesaba katmak, sonradan yeniden kurmaktan daha kolay.

---

## 5. Yapay zekâya ne kadarını bırakacağız?

Bu workshop'un hazırlık sürecinden küçük bir hikâye:

Workflow'ları yapay zekâ kurdu. Ama:
- Kurduğu bazı alanlarda kod vardı, katılımcının kod yazmadan kuramayacağı yapılar vardı. Bunu fark eden bendim.
- Seçtiği model bizim kullanabildiğimiz modeller arasında değildi. Bunu fark eden bendim.
- Her soruda 50 kaydı birden getiriyordu, bunun anlamsız olduğunu fark eden bendim.

**Yapay zekâ kurdu, ama neyin yanlış olduğunu bilen insandı.**

Şartlar değişebilir. Belki bir gün her şeyi yapay zekâ ele alabilir. Ama yine de işi anlayan, çıktıya bakıp "bu doğru mu?" diyebilen birilerinin olması isteniyor.

Bu konuda kimsenin kesin konuşabileceğini düşünmüyorum. Yapay zekâ şirketlerinin bile gelecek hakkındaki öngörüleri sürekli değişiyor. Ben de bilmiyorum.

Bildiğim tek şey şu: Neyi, neden kullandığını bilen biri her durumda daha güçlü.

---

## Son söz

Bugün kod yazmadan bir workflow kurdunuz, ona yapay zekâ eklediniz, sonra adımları kendisi seçen bir agent kurdunuz.

Ama en önemlisi, bu üçünün arasındaki farkı gördünüz.

Artık bir işe başlarken şunu sorabilirsiniz:

> **Bu iş için bir kural mı, bir yapay zekâ adımı mı, yoksa bir agent mı gerekiyor?**

Teşekkürler. 💜

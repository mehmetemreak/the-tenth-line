[English](README.md) | **Türkçe**

# The tenth line (Onuncu satır)

**Bugünkü yapay zekânın çok basit bir atası, hayali bir savaşta taraf tutmayı öğreniyor. Sonra sıra sana geliyor.**

### [▶ Tarayıcıda aç](https://mehmetemreak.github.io/the-tenth-line/)

![Ekran ikiye bölünmüş: solda Atlantis, sağda Lemuria. Makine bir cümleyi okurken çubuklar, her ipucunun hangi taraf için ne kadar ağır bastığını gösteriyor.](assets/training.png)

Bir makinenin dokuz cümleden bir şey öğrenmesini izliyorsun, bu bir dakika kadar sürüyor. Sonra ona kendi yazdığın üç cümleyi veriyorsun, o da hangi tarafa ait olduğuna karar veriyor. Yazdıkların sayfadan dışarı çıkmıyor.

> **Sayfanın kendisi İngilizce, cümlelerin de İngilizce olmalı.** Makinenin sorduğu sorular İngilizceye göre yazıldı. Türkçede "biz" çoğu zaman ayrı bir kelime değil, fiilin sonundaki bir ektir ve bu makine onu göremez.

Başlamak için bir şey bilmen gerekmiyor. Arka planı merak edersen aşağıda.

## Bunların hepsi sana yabancıysa

### Makine

**Perceptron (algılayıcı)**, psikolog Frank Rosenblatt'ın 1958'de tanıttığı bir öğrenme makinesi. Bugünkü yapay sinir ağlarının ilk atalarından biri ve gözle takip edilebilecek kadar küçük.

Bir cümle hakkında dokuz tane evet-hayır sorusu soruyor. "İçinde *we* (biz) geçiyor mu?" ya da "Zamandan söz ediyor mu?" gibi. Her sorunun bir **ağırlığı** var: evet cevabının ne kadar ve hangi taraf için sayılacağını gösteren bir sayı. Makine, evet çıkan soruların ağırlıklarını topluyor, üstüne bir de başlangıç sayısı ekliyor:

- sıfırdan büyükse Atlantis diyor
- sıfırdan küçükse Lemuria diyor
- tam sıfırsa karar veremiyor

Yanıldığında ağırlıkları biraz kaydırıyor. Burada "öğrenmek" bundan ibaret.

Ondan çok şey bekleniyordu. *New York Times*, Temmuz 1958'de, ABD Donanması'nın bu makinenin ileride yürümesini, konuşmasını ve kendi varlığının bilincinde olmasını beklediğini [yazdı](https://arxiv.org/abs/2212.08989). Haberin arkasındaki gösteride ise bir bilgisayar [sağı soldan ayırmayı öğreniyordu](https://nbb.cornell.edu/news/professors-perceptron-paved-way-ai-60-years-too-soon).

### İki taraf

**Atlantis**, Platon'un anlattığı batık ada.

**Lemuria**'nın hikâyesi daha tuhaf. Zoolog Philip Sclater, benzer fosillerin hem Madagaskar'da hem Hindistan'da çıkmasını açıklamak için 1864'te Hint Okyanusu'nda kayıp bir kıta olduğunu [öne sürdü](https://en.wikipedia.org/wiki/Lemuria). Sonradan okültistler bu kıtaya halk da yerleştirdi. İki yer de hiç var olmadı.

### Savaş

[CCRU](https://en.wikipedia.org/wiki/Cybernetic_Culture_Research_Unit) (Cybernetic Culture Research Unit, Sibernetik Kültür Araştırma Birimi) 1995'te Warwick Üniversitesi'nde kuruldu. Felsefeyi bilimkurguyla, okültizmle ve sayı sistemleriyle karıştırıyordu. En tanınmış üyeleri arasında Sadie Plant, Nick Land ve Mark Fisher var. Anlattıkları tuhaf hikâyelerden biri, zamanın kendisi için verilen gizli bir savaş, içinde Lemuryalılar da var.

Bu iş o fikri alıp sadeleştiriyor. **Atlantis** her şey bitsin ve dosyalansın istiyor. **Lemuria** açık bırakıyor. Dokuz cümle bu iş için yazıldı, CCRU metinlerinden alınmadı.

### Kış

Eğitim bitince ekran dokuz saniye kararıyor ve hiçbir şey olmuyor. İlk yapay zekâ çalışmaları verdikleri sözleri tutamayınca para da ilgi de yıllarca kesildi. Bu dönemlere **yapay zekâ kışı** deniyor. Buradaki de atlanamıyor.

## Sonucunu nasıl okuyacaksın

![Bölünmüş ekrana yerleştirilmiş üç cümle: biri Atlantis tarafında, biri Lemuria tarafında, biri tam sınırda.](assets/result.png)

- **Solda, Atlantis:** bitmiş ve düzenli konuşuyorsun.
- **Sağda, Lemuria:** tanıdık ve ucu açık konuşuyorsun.
- **Sınırda:** tam sıfır aldın, seni bir yere koyamıyor.

Her cümlenin altında, dokuz sorudan hangilerinin evet çıktığı yazıyor. Yani neden oraya düştüğünü kendin bulabilirsin.

Savaşın sıfır numaralı bir onuncu satırı var. Boş bırakıldığı için makine onunla hiç eğitilmedi. İşin adı da oradan geliyor.

## Üstüne alınma

Makinenin on tane sayısı var ve hayatında dokuz cümle gördü. Senin hakkında hiçbir şey bilmiyor. Dokuz soru elle, bir kerede, hiçbir şey puanlanmadan önce seçildi ve sonuçlar daha güzel çıksın diye değiştirilmedi.

Yine de bir hüküm gibi geliyorsa, bu iş zaten o hisle ilgili.

## Kendi bilgisayarında çalıştır

Tek bir HTML dosyası, kurulum gerektirmiyor. Depoyu indir ve `index.html` dosyasını aç. Dışarıdan yüklediği tek şey Rethink Sans yazı tipi.

Kodda dokuz eğitim cümlesi `war` listesinde, dokuz soru `F` listesinde duruyor. Birini değiştirirsen başka bir şey öğrenir.

## Künye

[mehmetemreak](https://github.com/mehmetemreak) tarafından, Claude ile birlikte yapıldı.

Kardeş işi [Unsigned](https://github.com/mehmetemreak/unsigned): o yargılamıyor, konuşuyor.

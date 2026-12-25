<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stepwave-dark.svg">
  <img src="stepwave.svg" alt="Stepwave" width="440">
</picture>

Stepwave, WiFi sinyalinizin ne kadar dalgalandığını izleyerek evde bir şeyin hareket edip etmediğini söyler. Kamera yok, ek donanım yok: WiFi’ye bağlı bir Mac yeter. Menü çubuğunda küçük bir ev olarak durur ve haberi iletebilir: bildirim olarak, telefonunuza ya da Home Assistant’a.

| | |
| --- | --- |
| **Fiyat** | Ücretsiz |
| **Gerekenler** | macOS 11 ya da sonrası ve [Node.js](https://nodejs.org/) 18.17 ya da sonrası. İndirilen dosya yaklaşık 1 MB’tır |
| **Apple denetimi** | Developer ID ile imzalı ve noter tasdikli |
| **Sizden istedikleri** | Hesap da parola da istemez. Mesajları açtığınızda bildirim gösterme izni ister |
| **Dışarı gönderdikleri** | Siz mesajlar için bir adres ya da bir MQTT aracı sunucusu (broker) verene kadar hiçbir şey. Bulut yok, telemetri yok |
| **Fark ettiği** | Hareket. Kıpırdamadan oturan bir insanı, kim olduğunu ya da kaç kişi olduklarını değil |
| **Ne değildir** | Bir alarm sistemi ya da birine göz kulak olmanın bir yolu değildir. Bkz. [Sınırlar](#sınırlar) |

**[Stepwave’i Mac için indirin](https://github.com/serefkaynak/stepwave-app/releases/latest)** · **[Web sitesi](https://serefkaynak.github.io/stepwave-app/tr/)**

Bu kılavuzun diğer dilleri: [English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [日本語](README.ja.md)

![Hareket sırasında sayfa: kırmızı bir başlık, son iki dakikanın sinyal gücü ve evin 3B modelinde bir figür](panel.png)

*Hareket sırasında sayfa, burada simülasyon verileriyle. Bu kılavuzdaki ekran görüntüleri İngilizce sürümdendir.*

## Kurulum

1. [Son sürümden](https://github.com/serefkaynak/stepwave-app/releases/latest) `Stepwave-<version>-mac.zip` dosyasını indirin.
2. ZIP dosyasını açın ve **Stepwave**’i Uygulamalar klasörünüze taşıyın.
3. Uygulamayı açın. macOS, internetten indirilmiş bir uygulamayı açmak isteyip istemediğinizi bir kez sorar.
4. Stepwave önce sizinle birlikte başka kimin yaşadığını sorar, bkz. [Birlikte yaşadığınız kişiler](#birlikte-yaşadığınız-kişiler). Ardından ölçmeye başlar.

Stepwave için macOS 11 ya da sonrası ve [Node.js](https://nodejs.org/) 18.17 ya da sonrası gerekir. Node.js’i bulamazsa bunu size söyler.

Uygulama imzalı ve noter tasdiklidir; yani Apple onu bilinen kötü amaçlı yazılımlara karşı denetlemiştir. Windows ya da Linux için indirilecek bir sürüm yoktur.

Uygulama şimdiye kadar Apple çipli, macOS 27 yüklü tek bir MacBook’ta denendi. Intel Mac’ler için olan bölüm de birlikte derleniyor, ama hiç çalıştırılmadı; testin sesli yönergelerini uygulamanın penceresinde henüz kimse dinlemedi. Mac’inizde bir şey çalışmazsa lütfen [bir sorun kaydı (issue) açın](https://github.com/serefkaynak/stepwave-app/issues) ve ne olduğunu yazın.

## Kullanım

1. **Mac’i sabit bir yere koyun;** kucağınıza değil, bir masaya. Yürüdüğünüz yol Mac ile yönlendirici (modem) arasından geçmelidir. İnternet için kablo kullansanız bile Mac’in WiFi’ye bağlı olması gerekir.
2. **10 saniye boyunca çevresinde dolaşın.** Sinyal sizi görüyorsa sayfada “Hareket var” yazar. Bu, başlangıçtan birkaç saniye sonra çalışır. Hiçbir şey olmazsa Mac’in yerini değiştirin ya da yönlendiricinin öteki bandına bağlanın.
3. **Testi yapın (3 dakika).** Böylece Stepwave’in ne sıklıkta doğru karar verdiğini öğrenirsiniz. Sesli yönergeler size ne zaman hareketsiz duracağınızı, ne zaman yürüyeceğinizi söyler. Yürüyüş yalnızca zayıf görünüyorsa test eşiği de düşürür. Çok fazla sinyal kaybedilen tur tekrarlanır.
4. **Evden çıkarken boş ev kaydını başlatın (30 dakika).** Boş ev yanlış alarmlara yol açıyorsa eşik yükselir.

## Uygulama

<img src="icon.svg" alt="Uygulama simgesi: içinde sinyal olan bir ev" width="96">

Onu başka herhangi bir program gibi açın. Stepwave Dock’ta görünür, sayfayı kendi penceresinde gösterir ve menü çubuğuna küçük bir ev koyar.

- **Bir şey hareket edince simge de hareket eder.** Hareket sırasında evin içindeki sinyal kırmızıya döner ve büyür; hem Dock’ta hem menü çubuğunda. Stepwave bir şey söyleyemediği sürece, örneğin bir test sırasında, ev soluk görünür.
- **Mavi bir nokta, ölçüm yapıldığını gösterir.** Ölçümler geldiği sürece menü çubuğundaki evin içindeki nokta mavidir ve nabız gibi atar. 3 saniye boyunca hiç ölçüm gelmezse, örneğin WiFi kapalı olduğu için, nokta sadedir ve kıpırdamadan durur.
- **Eve tıklayınca bir panel açılır.** Panelde şu anda ne olduğu ve en sık başvurduğunuz ayarlar bulunur; böylece pencere kapalı kalabilir.
- **Bir şey hareket ettiğinde mesaj gönderebilir,** bkz. [Mesajlar](#mesajlar). Siz bir zaman seçene kadar hiç mesaj göndermez.
- **Pencereyi kapatmak onu durdurmaz.** Stepwave ölçmeyi sürdürür. Dock simgesi kaybolur, menü çubuğundaki ev kalır. Pencereyi geri getirmek için uygulamayı yeniden açın ya da panelde **Stepwave’i aç** düğmesine tıklayın.
- **Durdurmak için** ⌘Q’ya basın ya da panelde **Çık** düğmesine tıklayın.

Mac hareketi azaltacak biçimde ayarlıysa (**Sistem Ayarları › Erişilebilirlik › Hareket**), simgeler hareket etmez; bunun yerine sinyalin tamamını ya da mavi noktanın tam halini gösterir.

### Panel

<img src="menu-panel.png" alt="Menü çubuğundaki evin altındaki panel: “Hareket yok”, son iki dakikanın sinyali, son hareketler ve ayarlar" width="300">

| Panelde | Ne yapar |
| --- | --- |
| Başlık ve iki iz | “Hareket var” ya da “Hareket yok” ve ne zamandan beri; son iki dakikanın sinyal gücü ve etkinliğiyle birlikte |
| **Son hareket** | Son üç hareket; odalar bilindiğinde odalarıyla birlikte |
| **Sinyal kaynağı** | Aşağıdaki kaynaklar arasında geçiş yapar |
| **Hassasiyet** | Sayfadakiyle aynı sürgü |
| **Hareketi bana bildir** | Hiçbir zaman, her zaman ya da pencerede ayarlanan iki saat arasında. Mesajların gidebileceği bir yer olduğunda görünür |
| **Boş evi kaydet (30 dakika)** | Evden çıkarken başlatın. Kayıt sürerken yerini **Kaydı durdur** alır |
| **Testi iptal et**, **Oda turunu iptal et** | Bunlardan biri sürerken onun yerine görünür. İkisi de pencerede başlatılır; çünkü pencerenin sesli yönergelerine gerek duyarlar |
| **Oturum açıldığında aç** | Mac’te her oturum açtığınızda Stepwave’i pencere olmadan başlatır |
| **Stepwave’i aç** | Sayfanın tamamını içeren pencereyi gösterir |
| **Çık** | Ölçmeyi durdurur ve evi kaldırır |

Panel, başka bir yere tıklayınca ya da eve bir kez daha tıklayınca kapanır. Eve sağ tıklayınca **Stepwave’i Aç** ve **Stepwave’den Çık** komutlarını içeren kısa bir menü açılır. Panel, Mac’in geri kalanı gibi açık ya da koyu renklidir.

Henüz denenmedi: paneli Esc ile kapatmak, ikinci bir ekranda panel ve **Oturum açıldığında aç** seçildikten sonra oturumu kapatıp yeniden açmak.

## Mesajlar

Pencerede **Ayarlar** altındaki **Mesajlar** bölümü, Stepwave’in ne zaman kendiliğinden haber vereceğini belirler. Siz bir zaman seçene kadar hiçbir şey söylemez.

| Ayar | Ne yapar |
| --- | --- |
| **Hareketi bana bildir** | **Hiçbir zaman**, **Her zaman** (evden çıkarken açın, döndüğünüzde kapatın) ya da iki saat arasında: **Her gün** 23:00 **ile** 07:00 **arasında**; iki saati de değiştirebilirsiniz. Panelde de aynı seçim vardır |
| **Yalnızca şu kadar süren hareket** | 5, 10 ya da 20 saniye içinde biten hareketi dışarıda bırakır. Oradan geçen bir evcil hayvan, çoğu zaman bir insandan daha çabuk uzaklaşır. Stepwave ikisini birbirinden ayıramaz; bu ayar yalnızca kısa süreni eler, kim olursa olsun. Mesaj da o kadar geç gelir |
| **En çok şu sıklıkta bir mesaj** | 1 ile 60 dakika arası; siz değiştirmedikçe 10 dakikada bir. Aradaki hareketler yine de geçmişte yer alır |
| **Şu süre boyunca hareket olmazsa bana bildir** | 4, 8, 12 ya da 18 saat boyunca hareket olmazsa, günün hangi saati olursa olsun bir mesaj. Yalnızca Stepwave’in ölçüm yaptığı süre sayılır: Mac’in uyuduğu ya da WiFi’nin kapalı olduğu süre sayılmaz |
| **Bu bilgisayarda bildirim** | Her mesaj için bir macOS bildirimi. macOS, Stepwave’in bildirim gösterip gösteremeyeceğini bir kez sorar. Hayır dediyseniz **Sistem Ayarları › Bildirimler › Stepwave** altından izin verin |
| **Ve şu adrese** | Her mesaj POST ile bu web adresine de gider, aşağıya bakın. Boşken kapalıdır |
| **Deneme mesajı gönder** | Ulaşıp ulaşmadığını görmeniz için hemen bir mesaj gönderir. Altındaki satır nasıl gittiğini söyler |

Bir mesajda “Evde hareket var” ve hareketin ne zaman başladığı yazar; ya da “8 saattir hareket yok” ve son hareketin ne zaman olduğu. Simüle edilmiş bir sinyalle mesaj “Simülasyon” sözcüğüyle başlar.

Hareket olmadığını bildiren mesaj, bir insana göz kulak olmanın yerini tutamaz. Stepwave kıpırdamadan oturan ya da yatan birini fark etmez; bu yüzden “hareket yok” hiçbir zaman “kimse yok” ya da “bir sorun var” anlamına gelmez, gelmeyen bir mesaj da hiçbir zaman her şeyin yolunda olduğu anlamına gelmez.

### Telefonunuza, bir web adresi üzerinden

Stepwave’in ne bir sunucusu ne de telefon için bir uygulaması vardır. Telefonunuza ulaşmak için her mesajı sizin seçtiğiniz bir adrese teslim eder; oradan sonrasını sizin seçtiğiniz bir hizmet üstlenir. Mesaj Mac’inizden o anda çıkar ve yalnızca o adrese gider.

| Hizmet | Adres | Gönderim biçimi |
| --- | --- | --- |
| [ntfy](https://ntfy.sh/) | `https://ntfy.sh/<a topic name that is hard to guess>` | düz metin |
| Bir Telegram botu | `https://api.telegram.org/bot<token>/sendMessage?chat_id=<chat>&text={text}` | ikisi de olur |
| Home Assistant, webhook tetikleyicisi | `http://<home assistant>:8123/api/webhook/<webhook id>` | JSON |

Stepwave mesajı, adreste `{text}` yazan yere koyar. Düz metin olarak gönderildiğinde isteğin gövdesi de aynı cümledir. JSON olarak şöyle görünür:

```json
{
  "app": "Stepwave",
  "event": "motion",
  "title": "Motion at home",
  "text": "Motion at home. Since 23:41.",
  "detail": "Since 23:41.",
  "at": "2026-12-25T20:41:07.000Z"
}
```

`event` alanı `motion`, `quiet` ya da `test` olur. Odalar ayarlanmışsa ve oda turu işe yaradıysa `room` alanı en olası odanın adını verir. Örnekteki `title`, `text` ve `detail` İngilizce sürümdendir; Stepwave bu metinleri kullandığınız dilde gönderir.

Adresi bilen herkes mesajları okuyabilir ya da kendi mesajlarını gönderebilir; bu yüzden ona bir parola gibi davranın. Adres `preferences.json` dosyasında tutulur, bkz. [Verileriniz](#verileriniz).

Şimdiye kadar denenenler: aynı Mac’teki bir alıcıya JSON olarak, düz metin olarak ve `{text}` ile gönderim. Henüz denenmeyenler: ntfy, Telegram ve Home Assistant’ın kendileri ve macOS bildiriminin gerçekten görünüp görünmediği.

### Home Assistant’a, MQTT üzerinden

**Ayarlar › Home Assistant** altında, Home Assistant’ın kullandığı MQTT aracı sunucusunun (broker) adresini girin; örneğin `mqtt://192.168.1.10` ya da TLS kullanan bir aracı sunucu için `mqtts://`. İstiyorsa kullanıcı adını ve parolayı da girin. Stepwave bundan sonra Home Assistant’ta kendiliğinden, tek bir hareket sensörü olan **Stepwave** adlı bir cihaz olarak görünür.

| Konu (topic) | Ne söyler |
| --- | --- |
| `stepwave/<id>/motion` | Hareket sırasında `ON`, diğer zamanlarda `OFF` |
| `stepwave/<id>/available` | Stepwave ölçüm yaparken `online`. Bir şey söyleyemediğinde (ölçüm gelmiyor, bir test sürüyor) ya da çalışmadığında `offline`; böylece bir otomasyon sessizliği sakinlik sanmaz |
| `homeassistant/binary_sensor/stepwave_<id>/motion/config` | Home Assistant’ın sensörü kendiliğinden kurması için gerekenler |

`<id>`, sizdeki Stepwave kopyası için bir kez üretilir. **Ayarlar** iki konuyu da gösterir; böylece MQTT kullanan başka herhangi bir program da onları kullanabilir. Üçü de aracı sunucuda saklanır; böylece sonradan bağlanan da güncel durumu öğrenir.

Formun altındaki satır, aracı sunucunun bağlantıyı kabul edip etmediğini, etmediyse nedenini söyler. Bağlantı koparsa Stepwave kendiliğinden yeniden dener. Parola `preferences.json` dosyasında tutulur, yalnızca sizin kullanıcınız okuyabilir ve bir daha gösterilmez.

Şimdiye kadar denenenler: aynı Mac’teki bir Mosquitto aracı sunucusuyla, parolalı ve parolasız. Denenmeyenler: Home Assistant’ın kendisi ve TLS kullanan bir aracı sunucu.

## Dil

Stepwave İngilizce, Türkçe, Almanca, Fransızca ve Japonca konuşur. Mac’inizin dilini kullanır. Başka bir dil seçmek için:

- Pencerede **Ayarlar › Dil**; sayfayı, paneli, mesajları ve testin sesini değiştirir.
- Uygulamanın kendi menüleri macOS’i izler: **Sistem Ayarları › Genel › Dil ve Bölge › Uygulamalar** altında yalnızca Stepwave için bir dil ayarlayabilirsiniz.

Çeviriler makineyle yapıldı; ana dili bu diller olan kişilerce henüz denetlenmedi. Bir yer size yanlış geliyorsa lütfen [bir sorun kaydı (issue) açın](https://github.com/serefkaynak/stepwave-app/issues). Sesli yönergeler, macOS’in o dil için sunduğu sesi kullanır. Henüz denenmedi: İngilizce dışındaki herhangi bir dilde sesli yönergeler.

## Sinyal kaynakları

Kaynağı pencerede **Ayarlar** altından ya da panelden seçersiniz. Her kaynağın kendi testi, ayarları ve geçmişi vardır.

| Kaynak | Neyle ölçer | Şimdiye kadar nerede denendi |
| --- | --- | --- |
| **Mac, WiFi’ye bağlı kalarak** | Mac’in WiFi bağlantısıyla. WiFi çalışmaya devam eder | Evde, bir MacBook’ta |
| **Cisco AP**, deneysel | Sniffer modundaki bir Cisco erişim noktasıyla, aşağıya bakın | Yalnızca erişim noktasının yerini tutan bir taklitle |
| **Mac, dinleme modu**, deneysel | Uygulamadan henüz çalışmıyor: macOS bir parola sorar, uygulamada ise bu parolayı girecek bir yer yoktur | |

Deneysel kaynaklar, siz **Ayarlar** altında **Deneysel kaynakları göster** kutusunu işaretleyene kadar gizlidir. Bu kaynaklar WiFi kanalındaki her cihazı, başkalarının cihazlarını da dinler ve çok daha az denenmiştir. Bunları yalnızca kendi ağınızda kullanın ve cihazları o ağda olan kişilere haber verin. Size ait olmayan bir ağı dinlemek birçok ülkede yasaya aykırıdır.

## 3B odalar, bir Cisco erişim noktasıyla

**Deneysel.** Hareketin hangi odada olduğu şimdiye kadar yalnızca bir simülasyonda sınandı. Bir tahmin olarak görün.

Mac’in kendi bağlantısı tek bir sinyaldir: Mac ile yönlendirici arasındaki sinyal. Sniffer modundaki bir erişim noktası ise kanalda duyulan her paketi ölçer. Yerinde duran her cihaz (yönlendirici, TV, kamera, yazıcı), kendisiyle erişim noktası arasındaki yolu izleyen ayrı bir bağlantı olur. Telefonlar, saatler ve dizüstü bilgisayarlar rastgele adresler kullanır ve atlanır. Bu bağlantılar birlikte, hareketin hangi odada olduğunu gösterir.

Bir dinleyici, o kanaldaki herkesin paketlerini duyar; komşuların ve konukların paketlerini de. Stepwave yalnızca her paketin ne kadar güçlü olduğunu okur ve içine asla bakmaz; ama bu bir izin değildir: yalnızca kendi ağınızda kullanın.

Bu, bir Catalyst 9800 ya da AireOS WLC’ye bağlı C9130AX gibi erişim noktalarıyla çalışır. **Gömülü WLC (EWC) çalışmaz.** WLC bir erişim noktasının içinde çalışıyorsa (sayfasında “Embedded Wireless Controller” yazar), Cisco sniffer modunu desteklemez. **Yedek bir erişim noktası kullanın;** çünkü sniffer modundaki bir erişim noktasına kimse bağlanamaz.

1. **Erişim noktasını yerleştirin:** yönlendiriciden uzağa, yürüdüğünüz yollar ikisinin arasından geçecek biçimde.
2. **WLC’de sniffer modunu açın.** Yönlendiricinizin kanalını ve Stepwave’in çalıştığı Mac’in IP adresini kullanın. Sayfa bu adresi gösterir. WLC’nin bu adrese ulaşabilmesi gerekir.

   Catalyst 9800 (mod değiştikten birkaç dakika sonra erişim noktası yeniden bağlanır):

   ```
   ap name <AP> mode sniffer
   ap name <AP> dot11 5ghz slot 1 sniff <channel> <IP address of the Mac>
   ```

   AireOS (2,4 GHz için `802.11a` yerine `802.11b` yazın):

   ```
   config ap mode sniffer <AP>
   config ap sniff 802.11a enable <channel> <IP address of the Mac> <AP>
   ```

3. **Sinyal kaynağı olarak Cisco AP’yi seçin.** Paketler gelmeye başlayınca “Duyulan cihazlar” listesi dolar.
4. **Odaları yerleştirin.** **Odaları yerleştir** düğmesiyle en çok 6 odaya ad verin ve onları yerlerine sürükleyin. Plan yalnızca görüntü içindir.
5. **Oda turu yapın (yaklaşık 5 dakika).** **Oda turu yap** düğmesiyle başlatın. Sesli yönergeler sizi birkaç kez odadan odaya gönderir. Sonra her ziyareti, o ziyareti görmemiş bir model değerlendirir. Yalnızca doğru odayı rastgele tahminden çok daha sık seçerse bir figür görünür.

Bundan sonra figür en olası odada durur, zeminler her odanın ne kadar olası olduğunu gösterir ve hareketler listesi odanın adını verir. Bilmekte yarar var:

- **Figür sizin görüntünüz değildir.** Adımları süstür. Sinyal gücü tam yeri de duruşu da göstermez.
- Birkaç kişi hareket ediyorsa en hareketli yeri gösterir. Oda değişikliği yaklaşık 5 saniye sonra görünür.
- Farklı odalarda yerinde duran cihazlara gerek duyar: TV’ler, hoparlörler, akıllı prizler, kameralar. Dört ya da daha fazlası iyi bir başlangıçtır.
- Erişim noktasının, büyük bir mobilyanın ya da bu cihazlardan birinin yerini değiştirdikten sonra oda turunu yeniden yapın.
- Bu şimdiye kadar yalnızca duvarları ve yansımaları olan simüle edilmiş evlerde sınandı, gerçek bir evde sınanmadı. Asıl önemli olan sayı, kendi oda turunuzun sonucudur.

İşiniz bitince erişim noktasını yeniden `local` moduna alın (`ap name <AP> mode local` ya da `config ap mode local <AP>`).

Paket gelmiyorsa: WLC’den Mac’e UDP 5000 açık mı, güvenlik duvarı node’u engelliyor mu, o portu başka bir program kullanıyor mu?

## Nasıl karar verir

Sinyal saniyede 10 kez okunur. Stepwave her yarım saniyede, sinyalin son 8 saniyede ne kadar dalgalandığını dB cinsinden ölçer. Ölçümlerin önce yarım saniyelik ortalaması alınır; çünkü kartlar, hiçbir şey hareket etmezken bile komşu iki değer arasında gidip gelir.

Bu dalgalanma sakin düzeyle karşılaştırılır: son 30 dakikanın en sakin onda biriyle. 1× sakin düzeydir. 3× olduğunda sayfa hareket bildirir (erişim noktasıyla 2×); 10 sakin saniyenin ardından hareket biter. Sakin düzey, Stepwave çalışırken öğrenilir. Bu yüzden teste gerek duymaz, daha en baştan biri hareket ediyor olsa da işini yapar ve Mac’in ya da bir cihazın yeri değiştiğinde yeni duruma uyum sağlar.

Erişim noktasıyla bu, her cihaz için ayrı ayrı yapılır. Bir insan aynı anda tek bir yerde bulunur; bu yüzden puan, en hareketli 3 bağlantıyı birleştirir.

Test hiçbir şeyi kapatmaz. 4 hareketsiz turu 4 yürüyüş turuyla karşılaştırır ve her tur çiftini, o çift olmadan seçilmiş bir eşikle değerlendirir. Bozulan tek bir tur testi boşa çıkarmaz.

## Sınırlar

- Hareketi algılar, varlığı değil. Kıpırdamadan oturan ya da uyuyan biri görünmez.
- Kaç kişi olduğunu ya da kim olduklarını bilemez; bir insanı bir evcil hayvandan da ayıramaz.
- Kaçırdığı hareketler olur. Mac ile yönlendirici arasındaki hattan uzakta olup bitenler sinyali en az değiştirir ve ilk gözden kaçan da onlardır.
- Evcil hayvanlar, vantilatörler ve perdeler yanlış alarmlara yol açabilir. Mac’in başında oturan kişi de yol açabilir: en ağır basan, hemen yanındaki harekettir. En iyi, hep aynı yerde duran ve kimsenin kullanmadığı bir Mac’te çalışır.
- Duvarlar onu durdurmaz. Yan odadaki ya da komşudaki hareket de görünebilir. Öyle olursa hassasiyeti düşürün.
- Olağan eşikler şimdilik az kanıta dayanıyor: 3×, bir ev ile bir ofisten alınan kayıtlara; 2×, simüle edilmiş evlere.
- macOS, bağlı olunan ağın sinyalini kabaca, 1 dB’lik adımlarla bildirir ve bazı kartlar bu değeri seyrek yeniler. Bazı Mac’lerde bu hiç çalışmaz. Test bunu anlamanız içindir.
- Bir alarm sistemi değildir ve kimseye göz kulak olmaz. Bir hırsızı yakalaması ya da bakıma ihtiyacı olan birini gözetmesi için ona güvenmeyin.
- Yalnızca Mac uyanıkken ve WiFi’ye bağlıyken ölçer.

## Birlikte yaşadığınız kişiler

Stepwave evdeki herkes hakkında bir şeyler söyler: ne zaman kalktıklarını, ne zaman dışarıda olduklarını, ne zaman döndüklerini. Bu yüzden ilk kez çalışmaya başlamadan önce sizinle birlikte başka kimin yaşadığını sorar.

- **Açmadan önce onlara söyleyin;** uzun süre kalacak olanlara da. Stepwave’in ne yaptığını ve neleri yapamadığını anlatan, [onlar için bir not](https://serefkaynak.github.io/stepwave-app/tr/note.html) vardır. Aynı not, kopyalamanız için **Ayarlar** bölümünde de durur.
- **Bilgisi olmayan birini izlemek için kullanmayın.** Bu, birçok ülkede yasaya aykırıdır ve Stepwave bunun için yapılmamıştır.
- Menü çubuğundaki ev onlar için de oradadır. Stepwave’de onu gizleyen bir ayar yoktur.
- Hareketler listesi temizlenebilir, ama iz bırakmadan değil: sayfa o zaman bunun ne zaman yapıldığını söyler.

## Verileriniz

Her şey Mac’inizde, `~/Library/Application Support/Stepwave` klasöründe kalır ve sayfa yalnızca bu Mac’te açılır. Hesap yok, bulut yok, telemetri yok: Stepwave’in bir şey gönderebileceği bir sunucusu yoktur.

Mac’ten bir şey ancak siz kendiniz bağladığınızda çıkar, bkz. [Mesajlar](#mesajlar): her mesaj sizin verdiğiniz web adresine, hareket sensörünün durumu da MQTT aracı sunucunuza gider. Siz doldurana kadar ikisi de boştur.

O klasördeki `preferences.json`, uygulamanın tamamı için seçtiklerinizi tutar: birlikte yaşadığınız kişilerle ilgili yanıtınızı, mesajların ne zaman gönderileceğini, web adresini ve aracı sunucunun adresini, kullanıcı adını ve parolasını. Onu yalnızca sizin kullanıcınız okuyabilir.

Her kaynağın orada kendi klasörü vardır:

| Dosya | İçerik |
| --- | --- |
| `settings.json` | Test sonucu, sakin düzey, hassasiyet, odalarınız ve örüntüleri |
| `events.jsonl` | Her hareketin başlangıcı, bitişi, en yüksek düzeyi ve en olası odası |
| `trace/` | 24 saatlik iz için 10 saniyelik özetler |
| `tests/` | Testlerin ve oda turlarının ham ölçümleri. Adı `failed` ile başlayan dosyalar, birinin neden tamamlanamadığını gösterir |
| `key.txt` | Cihaz adreslerini gizleyen rastgele anahtar |

Erişim noktasıyla çalışırken Stepwave paketlerin içine asla bakmaz. Cihaz adresleri ve ağ adları yalnızca sayfada görünür. Dosyalarda, anahtarla karıştırılmış tanımlayıcılar bulunur.

Uygulamanın çalışırken bildirdikleri `~/Library/Logs/Stepwave.log` dosyasına yazılır.

## Kaldırma

1. Açtıysanız panelde **Oturum açıldığında aç** seçeneğini kapatın. Bu, `~/Library/LaunchAgents/io.github.serefkaynak.stepwave.plist` dosyasını siler.
2. Stepwave’den çıkın ve uygulamayı Uygulamalar klasöründen Çöp Sepeti’ne taşıyın.
3. `~/Library/Application Support/Stepwave` klasörünü ve `~/Library/Logs/Stepwave.log` dosyasını silin.

## Hakkında

Stepwave’i kullanmak ücretsizdir. Uygulama kendi lisansını ve içindeki yazılımların lisanslarını yanında taşır: Uygulamalar klasöründe Stepwave’e sağ tıklayın, **Paket İçeriğini Göster** komutunu seçin ve `Contents/Resources` klasörüne bakın.

Logo, dar ve kalından geniş ve inceye uzanan bir yazı tipi olan [Anybody](https://github.com/Etcetera-Type-Co/Anybody) ile çizilmiştir. Bir adım (step) böylece bir dalgaya (wave) dönüşür. Sayfa ve web sitesi Atkinson Hyperlegible Next ile dizilmiştir.

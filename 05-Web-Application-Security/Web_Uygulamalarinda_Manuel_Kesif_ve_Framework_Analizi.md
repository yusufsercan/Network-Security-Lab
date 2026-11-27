# Web Uygulamalarında Manuel Keşif ve Framework Analizi

> [!info] CyberSec-Vault — Knowledge Base
> **Alan:** Web uygulaması güvenliği / Information Gathering
>
> **Konular:** Manual Reconnaissance, kaynak kodu inceleme, gizli URL keşfi, HTML yorumları, dosya yolları, Directory Listing, Technology Fingerprinting, framework sürümleri, Change Log, varsayılan yapılandırmalar ve yedek dosya sızıntıları.
>
> **Amaç:** Bir web uygulamasını incelerken yalnızca otomatik tarama araçlarına bağlı kalmadan, uygulamanın sunduğu ipuçlarından hareketle sistematik keşif yapabilmek.
>
> **İlgili çalışmalar:** THM-009 — Walking An Application

---

# 1. Manuel Web Keşfi Nedir?

Manuel web keşfi, bir uygulamanın sayfalarını, bağlantılarını, kaynaklarını ve davranışlarını doğrudan inceleyerek bilgi toplama sürecidir.

Örneğin bir siteye girdiğimde yalnızca ana sayfaya bakmam.

Şunları anlamaya çalışırım:

- Site hangi bölümlerden oluşuyor?
- Giriş veya kayıt ekranı var mı?
- Hangi bağlantılar nereye gidiyor?
- Hangi HTML, JavaScript ve CSS kaynakları kullanılıyor?
- Uygulama hangi framework veya teknolojiyle oluşturulmuş?
- Kaynak kodunda geliştirici yorumları bulunuyor mu?
- Dosyalar veya yedekler yanlışlıkla herkese açık mı?
- Görsel olarak gizlenen içerikler tarayıcıya gönderiliyor mu?

## 1.1. Manuel keşif ile otomatik tarama farkı

**Nmap:** Açık port ve servisleri araştırır.

**Gobuster:** Olası web yollarını kelime listesiyle dener.

**Manuel keşif:** Sayfaları gezerek uygulamanın yapısını, kaynak kodunu ve davranışını anlamaya odaklanır.

Bu yöntemler birbirinin yerine geçmez.

Örneğin Gobuster `/admin` yolunu bulabilir. Ancak o sayfanın ne işe yaradığını anlamak için uygulamayı incelemem gerekir.

---

# 2. Bir Web Sitesinde İlk Bakacağım Yerler

İlk keşifte rastgele URL denemek yerine siteyi sistematik olarak incelerim.

Örnek:

```text
/
├── /news
├── /contact
└── /customers
    ├── /login
    └── /signup
```

Böyle bir yapı gördüğümde şu soruları sorarım:

**Ana sayfa:** Hangi bölümlere bağlantı var?

**Haberler:** Makale yolları veya ID parametreleri bulunuyor mu?

**İletişim:** Form hangi HTTP isteğini gönderiyor?

**Müşteri bölümü:** Kayıt, giriş, oturum ve yetkilendirme nasıl çalışıyor?

**Dosya kaynakları:** JavaScript ve CSS hangi dizinlerden yükleniyor?

Bu inceleme sonucunda uygulamanın temel yol haritasını çıkarabilirim.

---

# 3. Kaynak Kodunu İncelemek

Firefox'ta:

```text
Ctrl + U
```

ile sayfanın kaynak HTML'sini açabilirim.

Bu görünümde özellikle şu yapıları araştırırım:

```text
href=
src=
action=
method=
name=
<!-- ... -->
<script
<link
```

Bunların ayrıntılı HTML açıklamaları:

`HTML CSS JavaScript ve DOM`

Bu notta ise bu özellikleri keşifte nasıl değerlendireceğime odaklanıyorum.

---

# 4. href Üzerinden Bağlantı Keşfi

Örnek:

```html
<a href="/secret-page">Buraya tıkla</a>
```

Burada:

- `a` bağlantı elementidir.
- `href` hedefi belirtir.
- `/secret-page` hedef yoldur.

## 4.1. Göreli URL nasıl yorumlanır?

Web uygulamasının adresi:

```text
http://192.0.2.10/
```

olsun.

Kaynak HTML'de:

```html
<a href="/secret-page">Link</a>
```

bulunuyorsa hedef URL:

```text
http://192.0.2.10/secret-page
```

olur.

Başındaki `/`, yolun sitenin kökünden başladığını ifade eder.

## 4.2. Farklı bir göreli yol

Örneğin:

```html
<a href="details">Detay</a>
```

yazıyorsa çözümleme, mevcut belgenin temel URL'sine göre yapılır.

Bu nedenle bütün göreli bağlantıların doğrudan alan adının köküne eklendiğini varsaymamalıyım.

## 4.3. Güvenlik açısından

Bir bağlantının normal sayfada fark edilmemesi, hedef kaynağın erişim kontrolüyle korunduğu anlamına gelmez.

Gerçek yetkilendirme sunucu tarafında uygulanmalıdır.

---

# 5. HTML Yorumlarından Bilgi Toplamak

HTML yorumları:

```html
<!-- Bu bir yorumdur -->
```

şeklindedir.

Normal sayfada gösterilmeyebilir ancak kaynak kodunda bulunabilir.

Örnek:

```html
<!-- New website under development at /beta -->
```

Bu yorumdan:

```text
/beta
```

yolunun araştırılmaya değer olduğunu öğrenebilirim.

## 5.1. Yorumlarda neler bulunabilir?

- Test sayfaları
- Geliştirme yolları
- Eski bağlantılar
- TODO notları
- Kullanılan teknoloji hakkında bilgiler
- Yanlışlıkla bırakılmış hassas bilgiler

## 5.2. TODO ne anlama gelir?

TODO, geliştiricilerin tamamlanması gereken bir işi belirtmek için kullanabildiği ifadedir.

Örneğin:

```html
<!-- TODO: remove test account -->
```

Bu yorum, tek başına test hesabının hâlâ aktif olduğunu kanıtlamaz.

Ancak araştırmaya değer bir ipucu olabilir.

### Önemli

**Yorum satırında yazan her bilgi doğru, güncel veya güvenlik açığı değildir.**

Bulduğum ipucunu ayrıca doğrulamalıyım.

---

# 6. src ve href ile Dosya Yollarını Keşfetmek

Bir HTML belgesinde:

```html
<script src="/assets/site.js"></script>
```

görürsem JavaScript dosyasının konumunu öğrenebilirim.

Benzer şekilde:

```html
<link rel="stylesheet" href="/assets/style.css">
```

CSS dosyasının yerini gösterir.

## 6.1. Üst dizini incelemek

Bu örneklerden:

```text
/assets/
```

dizininin kullanıldığını anlarım.

Yetkili laboratuvarda dizinin kendisini açıp nasıl yanıt verdiğini inceleyebilirim.

Örneğin sunucu:

```text
Index of /assets/
```

başlıklı bir listeleme gösterebilir.

Bu, Directory Listing davranışıdır.

## 6.2. Directory Listing hakkında önemli ayrım

Bir dizin listelemesi görebilmem için sunucunun buna izin vermesi gerekir.

Dizin listeleme kapalı olsa bile ilgili dosyalar doğrudan URL ile erişilebilir olabilir.

Ayrıca dizin listelemenin açık olması, listedeki her dosyanın hassas olduğu anlamına gelmez.

Bu konunun ayrıntılı anlatımı kasamda zaten mevcut:

`Gobuster-ve-DIRB-Web-Dizin-Tarama`

**Bölüm 34 — Directory Listing Nedir?**

Buradaki bilgiyi ikinci kez ezberlemek yerine ilgili nottan tekrar etmeliyim.

---

# 7. Technology Fingerprinting Nedir?

Technology Fingerprinting, bir web uygulamasının kullandığı teknolojileri ve mümkünse sürümlerini belirleme işlemidir.

Araştırılabilecek bileşenler:

- Web sunucusu
- Backend dili veya çalışma ortamı
- Web framework'ü
- JavaScript kütüphaneleri
- CSS framework'leri
- İçerik yönetim sistemi
- Uygulamanın bazı sürüm bilgileri

## 7.1. Neden önemli?

Bir uygulamanın kullandığı teknoloji ve sürüm, bilinen sorunların araştırılması için başlangıç noktası olabilir.

Örneğin bir framework'ün eski sürümünde güvenlik düzeltmesi yapılmış olabilir.

Ancak sürüm bilgisinin bulunması, tek başına hedefin savunmasız olduğunu kanıtlamaz.

---

# 8. Framework Nedir?

Framework, geliştiricilerin uygulama geliştirmesini kolaylaştıran hazır yapılar, bileşenler ve kurallar sunar.

Bir web framework'ü şu tür özellikleri sağlayabilir:

- URL yönlendirme
- Form işleme
- Oturum yönetimi
- Kullanıcı doğrulama
- Şablon oluşturma
- Veritabanı işlemleri
- Ortak uygulama yapılandırmaları

Framework kullanmak genel olarak bir güvenlik açığı değildir.

Güvenlik sorunu; güncellenmemiş sürüm, yanlış yapılandırma veya uygulamanın hatalı kullanımı gibi nedenlerle ortaya çıkabilir.

---

# 9. Framework Nasıl Tespit Edilir?

## 9.1. HTML yorumları

Örnek:

```html
<!-- Generated using Example Framework v2.1 -->
```

Bu yorum bir teknoloji ve sürüm ipucu sağlar.

## 9.2. JavaScript dosyaları

Örnek:

```html
<script src="/assets/framework.min.js"></script>
```

Dosyanın adı, içeriği veya başlangıç yorumları kullanılan teknoloji hakkında bilgi verebilir.

## 9.3. CSS dosyaları

Örnek:

```html
<link rel="stylesheet" href="/assets/bootstrap.min.css">
```

Bu, Bootstrap kullanıldığına dair ipucu sağlayabilir.

Ancak dosya adı tek başına sürümü veya kullanılan bütün bileşenleri doğrulamaz.

## 9.4. HTTP başlıkları

Örnek:

```http
Server: nginx
```

veya uygulamanın gönderdiği özel başlıklar teknoloji hakkında bilgi sağlayabilir.

### Önemli

Başlıklar ve HTML yorumları değiştirilebilir, kaldırılabilir veya gerçeği yansıtmayabilir.

Bu yüzden teknoloji tespitinde mümkün olduğunda birden fazla kanıt aramalıyım.

---

# 10. Subresource Integrity (SRI) Nedir?

Kaynak kodu incelerken karşılaşabileceğim bir özellik:

```html
<link
    rel="stylesheet"
    href="https://example.com/style.css"
    integrity="sha384-..."
    crossorigin="anonymous">
```

Buradaki `integrity`, Subresource Integrity mekanizmasıyla ilgilidir.

Tarayıcı, indirilen dosyanın hash'ini belirtilen beklenen değerle karşılaştırabilir.

## 10.1. SRI ne işe yarar?

Harici kaynağın içeriğinin beklenen içerikle aynı olup olmadığını kontrol etmeye yardımcı olur.

## 10.2. sha384 ifadesi ne demek?

SHA-384, bir kriptografik hash algoritmasıdır.

SRI'de kullanılan hash, beklenen dosya içeriğinin özetidir.

`sha384-` sonrasındaki değer genellikle Base64 gösterimindedir.

## 10.3. CTF'de dikkat

Uzun karakter dizisi gördüğümde hemen:

```text
Bu bir flag veya kırılması gereken parola hash'i.
```

sonucuna varmamalıyım.

Önce şu sorulara bakarım:

- Hangi HTML özelliğinde?
- Ne için kullanılıyor?
- Bir dosyanın bütünlüğünü mü doğruluyor?
- Gerçekten parola doğrulamayla mı ilgili?

Bu yaklaşım gereksiz hash kırma denemelerini önler.

---

# 11. Framework Sürümü Nasıl Araştırılır?

Bir framework ve sürüm belirlediğimde şu sırayı izleyebilirim.

## Adım 1 — Hedefte kullanılan sürümü belirle

Örnek:

```text
Example Framework v1.2
```

## Adım 2 — Dokümantasyonu bul

Ürünün resmî dokümantasyonunu incele.

Özellikle:

- Kurulum
- Varsayılan yapılandırma
- Yönetim paneli
- Güvenlik ayarları
- Sürüm uyumluluğu

gibi bölümler yararlı olabilir.

## Adım 3 — Change Log veya Release Notes oku

Change Log, sürümler arasında yapılan değişiklikleri açıklayan kayıttır.

## Adım 4 — Güvenlik düzeltmelerini belirle

Örneğin:

```text
Version 1.3
Fixed publicly accessible backup files.
```

ifadesi eski sürümlerde bu sorunun bulunmuş olabileceğini gösterir.

## Adım 5 — Hedefle ilişkilendir

Hedef gerçekten bu eski sürümü kullanıyor mu?

Düzeltme hedefe uygulanmış olabilir mi?

Yapılandırma sorunu mevcut mu?

Bu sorulara kanıt ararım.

## Adım 6 — Yetkili ortamda doğrula

Bir güvenlik sorununun gerçekten mevcut olduğunu kanıtlamadan kesin sonuç çıkarmam.

---

# 12. Change Log Neden Önemlidir?

Bir uygulamanın yeni sürümünde yapılan düzeltmeler, eski sürümleri araştırmak için yol gösterebilir.

Örnek:

```text
Version 1.2
Added a backup feature.

Version 1.3
Fixed an issue where a backup file
was publicly accessible.
```

Bu kayıttan:

1. Sürüm 1.2'de yedekleme özelliği bulunduğunu,
2. Sürüm 1.3'te herkese açık yedek dosyası sorununun düzeltildiğini,
3. Eski sürüm kullanan sistemlerin ayrıca incelenebileceğini

öğrenirim.

### Ancak

Güvenlik düzeltmesinin varlığı, aynı açığın bütün eski kurulumlarda kesinlikle sömürülebileceği anlamına gelmez.

Gerçek etki, sürümün yanı sıra yapılandırmaya ve uygulamanın durumuna da bağlıdır.

---

# 13. Herkese Açık Yedek Dosyaları

Bazı uygulamalar veri veya dosyaların yedeğini oluşturur.

Örnek dosya isimleri:

```text
backup.zip
site-backup.zip
tmp.zip
archive.tar.gz
```

Bu isimler yalnızca örnektir.

Yedek dosyalarının web üzerinden herkese açık olması, içeriklerine bağlı olarak ciddi bilgi ifşasına yol açabilir.

## 13.1. Yedek dosyasında ne bulunabilir?

- Kaynak kodu
- Veritabanı dışa aktarımları
- Yapılandırma dosyaları
- Test verileri
- Gizli anahtarlar
- Kullanıcıya ait hassas bilgiler

Her yedek dosyası hassas içerik taşımak zorunda değildir.

Önemli olan erişimin ve içeriğin değerlendirilmesidir.

## 13.2. `/tmp.zip` ile `/tmp/` farkı

Şu URL:

```text
http://example.test/tmp.zip
```

web sitesinin kökünde `tmp.zip` adlı bir kaynağı ifade eder.

Bu yolu otomatik olarak Linux'un:

```text
/tmp/
```

diziniyle aynı şey sanmamalıyım.

URL yolu ile işletim sistemi dosya sistemi yolu farklı kavramlardır.

---

# 14. ZIP Arşivini Güvenli Biçimde İncelemek

Yetkili laboratuvarda indirilen bir ZIP arşivini incelemek için terminal kullanabilirim.

Örneğin:

```bash
file tmp.zip
```

Dosya türü hakkında bilgi verir.

```bash
unzip -l tmp.zip
```

Arşiv içindeki dosyaları çıkarmadan listeler.

Belirli bir metin dosyasının içeriğini görüntülemek için:

```bash
unzip -p tmp.zip flag.txt
```

kullanabilirim.

## 14.1. Bu komutların farkı

`file` → Dosya türünü araştırır.

`unzip -l` → Arşivin içeriğini listeler.

`unzip -p` → Seçilen dosyanın içeriğini standart çıktıya yazar.

## 14.2. Güvenlik uyarısı

Kaynağı belirsiz arşivlerden çıkan çalıştırılabilir dosyaları doğrudan çalıştırmamalıyım.

Arşivleri açarken dosya yolları, arşiv içeriği ve ortam güvenliği değerlendirilmelidir.

Eğitim laboratuvarlarında bile dosyayı önce incelemek iyi bir alışkanlıktır.

---

# 15. Default Credentials Nedir?

Default Credentials, bir ürün veya uygulamanın ilk kurulumunda kullanılan varsayılan kimlik bilgilerini ifade eder.

Örneğin dokümantasyonda:

```text
Username: admin
Password: admin
```

gibi bilgiler bulunabilir.

Üretim ortamında varsayılan kimlik bilgilerinin değiştirilmemesi ciddi güvenlik sorunlarına yol açabilir.

## 15.1. Neden tehlikelidir?

Varsayılan bilgiler çoğu zaman kamuya açık dokümantasyonda bulunur.

Bunlar değiştirilmezse yetkisiz giriş riski oluşabilir.

## 15.2. Önemli ayrım

Dokümantasyonda varsayılan bilgileri bulmak:

**Bu bilgilerin hedefte hâlâ geçerli olduğunu kanıtlamaz.**

Bunu doğrulamak ayrı bir işlemdir ve yalnızca yetkili sistemlerde gerçekleştirilmelidir.

## 15.3. Yönetim yolu

Dokümantasyon:

```text
/admin/login
```

gibi bir yol belirtebilir.

Bu yolun varlığı da tek başına güvenlik açığı değildir.

Güvenlik değerlendirmesinde:

- Yolun erişilebilirliği
- Kimlik doğrulama
- Yetkilendirme
- Varsayılan yapılandırma

birlikte ele alınmalıdır.

---

# 16. CTF'de Birden Fazla Flag Bulmak

Bir CTF'de uygulama içinde birden fazla flag bulunabilir.

Ancak görev yalnızca belirli bir bulguyla ilişkili flag'i kabul edebilir.

Örneğin:

```text
Framework Documentation
    |
    └── Default Credentials hakkında bilgi
```

ile:

```text
Framework Change Log
    |
    └── Güvenlik düzeltmesi
            |
            └── Eski sürümdeki dosya
```

farklı araştırma yollarıdır.

## 16.1. Flag bulduğumda ne yapmalıyım?

Şu soruları sormalıyım:

- Soru tam olarak ne istiyor?
- Bu flag hangi sayfada bulundu?
- Flag, sorunun istediği keşif yolu üzerinden mi elde edildi?
- Başka bir güvenlik konusuna mı işaret ediyor?

Bir flag'in geçerli biçimde olması, o soruya ait olduğu anlamına gelmez.

### Önemli

Görevde kabul edilmeyen bir değerin bilerek dikkat dağıtmak için eklendiğini kesin olarak söyleyemem.

Yalnızca farklı bir bulguya ait olduğunu gözlemleyebilirim.

---

# 17. Manuel Keşif Karar Ağacı

```text
Web uygulamasına eriştim
           |
           v
Sayfaları manuel olarak gez
           |
           v
URL ve form yapılarını belirle
           |
           v
HTML kaynak kodunu incele
           |
           +--------------------------+
           |                          |
           v                          v
   href/src bağlantıları       HTML yorumları
           |                          |
           v                          v
   Kaynakları ve yolları       İpuçlarını araştır
           |                          |
           +-------------+------------+
                         |
                         v
                Teknoloji bilgisi var mı?
                         |
                   +-----+-----+
                   |           |
                  Evet        Hayır
                   |           |
                   v           v
            Sürümü belirle  Diğer kaynakları incele
                   |
                   v
          Documentation ve Change Log
                   |
                   v
             Olası sorunu belirle
                   |
                   v
          Yetkili laboratuvarda doğrula
                   |
                   v
             Bulguyu belgele
```

---

# 18. Karşılaşabileceğim Hatalar

| Durum | Yanlış yorum | Doğru yaklaşım |
|---|---|---|
| Uzun hash gördüm | Flag olabilir | Kullanıldığı bağlamı araştır |
| HTML yorumu buldum | Kesin gizli sayfa var | Yolun gerçekten mevcut olup olmadığını kontrol et |
| Framework sürümü eski | Kesin sömürülebilir | Güvenlik düzeltmelerini ve hedef davranışını incele |
| Dokümantasyonda parola var | Hedefte çalışıyor | Kanıt olmadan geçerli kabul etme |
| Bir dizin açılmıyor | Hiç dosya yok | Dizin listeleme ile doğrudan dosya erişimini ayır |
| ZIP indirildi | Güvenle çalıştırabilirim | Önce dosya türünü ve içeriğini incele |
| Bir flag bulundu | Görev kesin tamamlandı | Sorunun istediği bulguyla karşılaştır |
| CSS ile içerik gizli | İçerik güvende | Sunucu tarafı yetkilendirmeyi değerlendir |

---

# 19. Bir Sonraki CTF'de Uygulayacağım Kontrol Listesi

- Güncel hedef URL/IP adresini doğrula.
- Ana sayfa ve menüleri incele.
- Giriş, kayıt ve iletişim gibi formları belirle.
- `Ctrl + U` ile kaynak kodunu kontrol et.
- `href` ve `src` özelliklerinden yolları çıkar.
- HTML yorumlarını araştır.
- Framework ve kütüphane ipuçlarını belirle.
- Sürüm bilgisi varsa kaynakla karşılaştır.
- Documentation ve Change Log incele.
- Dizin listelemesi veya beklenmeyen dosya erişimi var mı değerlendir.
- Bulguları doğrulanmış ve varsayımsal olarak ayır.
- İlgili davranışlar için Inspector, Debugger, Network veya Storage kullan.
- Elde edilen bilgilerin güvenlik etkisini açıkla.
- Oda bittikten sonra gerçek uygulama adımlarını günlüğe kaydet.

---

# 20. Kendimi Sınama

### Soru 1

Kaynak kodunda:

```html
<a href="/beta">Test</a>
```

görürsem ne öğrenirim?

**Cevap:** Sayfanın `/beta` yoluna bir bağlantı içerdiğini öğrenirim. Bu yolun erişilebilirliğini ayrıca kontrol etmeliyim.

### Soru 2

Kaynak kodunda:

```html
<script src="/assets/app.js"></script>
```

görürsem ilk hangi dizini araştırabilirim?

**Cevap:** `/assets/`

### Soru 3

Bir framework'ün hedefteki sürümü 1.2, güncel sürümü 1.3 ise hedef kesin savunmasız mıdır?

**Cevap:** Hayır. Sürüm farkı araştırmaya değer bir ipucudur; gerçek zafiyetin varlığı ayrıca doğrulanmalıdır.

### Soru 4

`integrity="sha384-..."` ifadesi ne amaçla bulunabilir?

**Cevap:** Harici bir kaynağın içeriğinin beklenen hash ile eşleşmesini kontrol etmek için.

### Soru 5

Bir ZIP dosyasının içeriğini çıkarmadan listelemek için hangi komutu kullanabilirim?

**Cevap:**

```bash
unzip -l dosya.zip
```

### Soru 6

Dokümantasyonda `admin/admin` bulunması, hedefte giriş yapılabildiğini kanıtlar mı?

**Cevap:** Hayır.

### Soru 7

CTF'de bir flag buldum ancak soru kabul etmiyor. İlk olarak neyi incelemeliyim?

**Cevap:** Görevin ne istediğini ve flag'in hangi keşif yoluyla elde edildiğini karşılaştırmalıyım.

---

# 21. Gelecekteki Kendime Hatırlatma

> [!important] Manuel keşifte
> Bir web sitesini incelerken yalnızca görünür sayfaya bakma.
>
> Kaynak kodundan bağlantı ve dosya yollarını öğren.
>
> HTML yorumlarını değerlendir.
>
> Kullanılan framework ve sürüm bilgisini araştır.
>
> Change Log'daki düzeltmeleri anlamaya çalış.
>
> Varsayılan kimlik bilgilerini ve yedek dosyalarını önemli yapılandırma riskleri olarak tanı.
>
> Her ipucunu güvenlik açığı olarak ilan etme.
>
> Bulguları kanıtla ve etkileriyle birlikte değerlendir.
>
> Otomatik tarama araçlarını manuel incelemeyi tamamlayan araçlar olarak kullan.

---

# 22. İlgili CyberSec-Vault Notları

- `HTML CSS JavaScript ve DOM`
- `HTTP Protokolu ve Web Temelleri`
- `Firefox Developer Tools - Inspector Debugger Network Storage`
- `Gobuster-ve-DIRB-Web-Dizin-Tarama`
- `Web Encoding ve CyberChef Cozumleme Rehberi`
- `Hydra ve John - Online Offline Parola Denetimi`
- `THM-009 - Walking An Application`

---

# 23. Başvuru Kaynakları

- MDN — HTML: https://developer.mozilla.org/en-US/docs/Web/HTML
- MDN — SRI: https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Information Gathering: https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/
- TryHackMe — Walking An Application: https://tryhackme.com/room/walkinganapp

---

**Son çalışma:** 24 Kasım 2026

**Temel hedef:** Bir web uygulamasında kaynak kodu, teknoloji bilgisi, framework sürümü ve dosya yollarından hareketle manuel keşif yapabilmek; bulguları doğrulamadan kesin sonuç çıkarmamak.

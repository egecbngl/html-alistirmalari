# HTML Alıştırmaları

Bu depo, Bilgisayar Mühendisliği 1. sınıf dersleri kapsamında temel **HTML5**, semantik sayfa yapısı ve giriş seviyesi **JavaScript** konularını pekiştirmek amacıyla oluşturduğum uygulama çalışmalarını içermektedir.

## İçerik

### 1. CV Sayfası Alıştırması

Harici veya satır içi herhangi bir CSS ya da JavaScript kullanılmadan, yalnızca saf HTML5 etiketleri ile hazırlanmış örnek özgeçmiş sayfası çalışmasıdır.

- **Kullanılan Yapılar:**
  - **Sayfa İskeleti:** `<header>`, `<main>`, `<section>`, `<footer>`
  - **Metin ve Listeleme:** `<h1>`–`<h3>`, `<p>`, `<ul>`, `<li>`, `<em>`, `<strong>`
  - **Tablo Yapısı:** `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`
  - **Görsel ve Medya:** `<img>`, `<figure>`, `<figcaption>`
  - **İletişim ve Bağlantılar:** `<address>`, `<a>`

### 2. Telefon Ayırma Uygulaması

Kullanıcıdan alınan isim ve telefon numarası verilerini, telefon numarasının **son iki hanesine göre** iki farklı gruba ayırıp ekrana listeleyen basit bir HTML ve JavaScript uygulamasıdır.

- **Özellikler:**
  - Belirlenen adet kadar isim ve telefon numarası girişi alır.
  - Her girişten sonra kullanıcıya devam etmek isteyip istemediğini sorar (`evet` / `hayır`).
  - Girilen tüm verileri ekranda listeler.
  - Telefon numaralarının son iki hanesini kontrol ederek:
    - **50 ve üzeri** olanları ayrı bir listede,
    - **49 ve altı** olanları ayrı bir listede gösterir.
- **Kullanılan Teknolojiler:** HTML5, JavaScript (ES5)

### 3. Mükemmel Sayı Bulma Uygulaması

Kullanıcıdan alınan sayıların **mükemmel sayı** olup olmadığını kontrol edip, mükemmel olanları ekrana yazdıran basit bir HTML ve JavaScript uygulamasıdır.

- **Özellikler:**
  - Kullanıcıdan kaç adet sayı girileceğini (`elemanSayisi`) alır ve sayıları bir dizide (`Array`) saklar.
  - Her sayının kendisi hariç pozitif tam bölenlerini bulup toplar.
  - Bölenlerin toplamı sayının kendisine eşitse, ekrana mükemmel sayı olduğunu yazdırır *(ör. 6, 28, 496)*.
- **Kullanılan Teknolojiler:** HTML5, JavaScript (ES5)

### 4. Dizi Sıralama ve Toplam Hesaplama Uygulaması

Kullanıcıdan alınan sayıları bir dizide saklayarak **elemanların toplamını hesaplayan** ve diziyi **büyükten küçüğe** sıralayıp ekrana yazdıran basit bir HTML ve JavaScript uygulamasıdır.

- **Özellikler:**
  - Kullanıcıdan kaç adet sayı girileceğini (`elemanSayisi`) alır ve değerleri bir dizide (`Array`) toplar.
  - Girilen tüm sayıların toplamını hesaplar ve dizinin sıralanmamış ilk halini ekrana yazdırır.
  - İç içe `for` döngüsü ve geçici değişken (`temp`) kullanarak diziyi büyükten küçüğe doğru sıralayıp güncel halini listeler.
- **Kullanılan Teknolojiler:** HTML5, JavaScript (ES5)

### 5. T.C. Kimlik Numarası Doğrulama

JavaScript kullanılarak girilen bir **T.C. Kimlik Numarası**'nın resmi algoritma kurallarına uygun olup olmadığını kontrol eden basit bir web uygulamasıdır.

- **Özellikler ve Doğrulama Kuralları:**
  - Girdi (`prompt()`) boş olamaz.
  - Toplam **11 haneden** oluşmalıdır.
  - İlk hane **0** olamaz.
  - Tüm karakterler rakamlardan (`0`–`9`) oluşmalıdır.
  - **10. Hane Kuralı:** 1, 3, 5, 7 ve 9. hanelerin toplamının 7 katından; 2, 4, 6 ve 8. hanelerin toplamı çıkarıldığında elde edilen sonucun 10'a bölümünden kalan 10. haneyi vermelidir. *(Negatif mod olasılığına karşı `((... % 10) + 10) % 10` formülü kullanılmıştır.)*
  - **11. Hane Kuralı:** İlk 10 hanenin toplamının 10'a bölümünden kalan 11. haneyi vermelidir.
  - Sonuç kullanıcıya `alert()` penceresi ile bildirilir.
  - **Kullanılan Teknolojiler:** HTML5, JavaScript (`function`, `for`, `if/else`, `parseInt`, `prompt`, `alert`)
  
### 6. Not Hesaplayıcı Uygulaması

JavaScript kullanılarak girilen **vize** ve **final** notlarına göre dönem ortalamasını ve geçme/kalma durumunu hesaplayan basit bir web uygulamasıdır.

- **Özellikler ve Hesaplama Kuralları:**
  - `notGecerliMi()` fonksiyonu ile alanların boş bırakılmaması ve girilen notların **0 ile 100 arasında** olması kontrol edilir. Geçersiz girişlerde `alert()` ile kullanıcı uyarılır.
  - `ortalamaHesapla()` fonksiyonu üzerinden **vizenin %40'ı** ve **finalin %60'ı** alınarak dönem ortalaması hesaplanır.
  - Final notu **50'nin altındaysa** ortalamaya bakılmaksızın durum **Kaldı** olarak belirlenir.
  - Final notu 50 ve üzerindeyse, ortalamanın **50 ve üzeri** olması durumunda **Geçti**, altında kalması durumunda **Kaldı** yazdırılır.
  - Sonuç, sayfadaki `<p id="sonuc">` alanına `Ortalama-Durum` formatında yazdırılır.
  - **Kullanılan Teknolojiler:** HTML5, JavaScript (DOM manipülasyonu, `getElementById`, `textContent`, `function`, `if/else`, `Number`)
  
## Amaç

Derslerde öğrendiğim web standartlarını, HTML etiketlerinin hiyerarşisini ve temel programlama mantığını denemek için yaptığım çalışmalar burada.

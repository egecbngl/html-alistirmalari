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
  
## Amaç

Derslerde öğrendiğim web standartlarını, HTML etiketlerinin hiyerarşisini ve temel programlama mantığını denemek için yaptığım çalışmalar burada.

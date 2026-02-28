# 🐟 Hamsi Haber - Trabzonspor Taraftar Portalı

Bu proje, Trabzonspor taraftarlarına özel olarak tasarlanmış, modern, responsive (mobil uyumlu) ve çok sayfalı bir statik spor haberleri web sitesidir. 

Proje, başlangıçta karmaşık ve satır içi (inline) CSS kodlarıyla örülmüş bir yapıdan, tamamen merkezi ve temiz bir CSS mimarisine (Grid & Flexbox) geçiş sürecinin bir ürünüdür.

## 🚀 Proje Özellikleri

- **Çok Sayfalı Yapı:** Sitede Ana Sayfa, Kadro, Branşlar, Tarihçe ve Form gibi birbirinden bağımsız 6 farklı HTML sayfası bulunmaktadır.
- **Merkezi CSS Mimarisi:** Tüm sayfalar, `style.css` adındaki tek bir stil dosyasından beslenmektedir. Sınıf (class) tabanlı yapı sayesinde kod tekrarının önüne geçilmiştir.
- **Modern Layout:** Sayfa iskeleti (Layout) **CSS Grid** kullanılarak kurgulanmış, içerik hizalamaları ve galeriler için **CSS Flexbox** tercih edilmiştir.
- **CSS Değişkenleri (Custom Properties):** Sitenin renk paleti (Bordo, Mavi, arka plan renkleri) kök (root) dizininde değişkenlere bağlanmış, tema yönetimi kolaylaştırılmıştır.
- **Mikro Etkileşimler (Hover Effects):** Haber kartları, galeri resimleri ve butonlarda kullanıcı deneyimini (UX) artıran yumuşak CSS `transition` ve `transform` animasyonları kullanılmıştır.

## 📂 Sayfalar ve İçerik

1. **`index.html` (Ana Sayfa):** Haber kartları, Süper Lig puan durumu, fikstür ve gol krallığı widget'ları.
2. **`kadro.html` (Kadro & İstatistik):** Tablo hiyerarşisi kullanılarak renklendirilmiş (Kaleci, Defans, Orta Saha, Forvet) güncel takım kadrosu ve sakatlık raporları.
3. **`branslar.html` (Diğer Branşlar):** Basketbol ve Kadın Futbolu haberleri, özel resim galerisi yapıları ve branşlara özel puan durumları.
4. **`tarihce.html` (Tarihçe):** Trabzonspor'un kuruluş hikayesi, kurucu kulüpler listesi, efsane gol kralları ve şampiyonluk yılları arşivi.
5. **`abone.html` (Abone Ol):** Temiz ve modern bir UI ile tasarlanmış, bülten aboneliği formu.
6. **`tesekkur.html` (Teşekkürler):** Form gönderimi sonrası kullanıcıyı karşılayan onay sayfası.

## 🛠️ Kullanılan Teknolojiler

- HTML5 (Semantik etiketler: `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`)
- CSS3 (Flexbox, CSS Grid, Transitions, Custom Properties)

## 💻 Kurulum ve Kullanım

Bu proje tamamen statik dosyalardan oluştuğu için herhangi bir paket yöneticisine (npm, yarn) veya sunucuya ihtiyaç duymaz.


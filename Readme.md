# Patika JS Dev 1 Ödevi – Karşılama Ekranı

Bu proje, **Kodluyoruz Frontend Web Development Patikası** kapsamında hazırlanan **JavaScript 1. Ödev** çalışmasıdır.  

Projenin temel amacı, kullanıcı etkileşimi sağlayan basit bir web uygulaması geliştirmektir. Kullanıcıdan alınan bilgiler ile ekrana karşılama mesajı, güncel tarih, gün adı ve saat bilgisi gösterilir. Bu ödev, **JavaScript temel kavramları**, **DOM manipülasyonu**, **tarih ve saat işlemleri** gibi konuların uygulamalı bir şekilde pekiştirilmesini sağlar.  

---

## 🚀 Proje Hedefleri

Bu proje ile:  

1. **Kullanıcı Girdisi:** `prompt()` kullanılarak kullanıcıdan isim alınır ve bu isim karşılama mesajına eklenir.  
2. **Karşılama Mesajı:** Kullanıcıya özel bir mesaj gösterilir:  
Merhaba [İSİM]! Hoş geldin!
3. **Tarih ve Gün:** Ekranda günün adı ve tarih görünür:  
Pazartesi, 01/09/2025
4. **Canlı Saat:** Saat, dakika ve saniye bilgisi her saniye güncellenerek gösterilir:  
14:35:08
5. **Ödev Bilgisi:** Kullanıcıya projenin hangi patika ve bölüm kapsamında yapıldığı gösterilir:  
Kodluyoruz Frontend Web Development Patikası'nın
Javascript bölümü 1. Ödevindesiniz.

## 📂 Proje Dosya Yapısı
Bu proje **tek dosya** halinde tasarlanmıştır, yani tüm HTML, CSS ve JavaScript kodları tek bir dosya içinde yer almaktadır:

project-folder/
│
└── index.html # HTML, CSS ve JS kodları tek dosyada


Avantajı: **Herhangi ek bir dosya olmadan direkt tarayıcıda çalıştırılabilir.**

---

## 🖥️ Kullanım

1. Projeyi bilgisayarınıza indirin veya GitHub üzerinden klonlayın:  
git clone <repo-link>
index.html dosyasını tarayıcıda açın.
Sayfa açıldığında bir prompt penceresi görünecek ve sizden isminizi girmenizi isteyecek.
İsim girildikten sonra ekran şunları gösterecek:
Karşılama mesajı
Güncel tarih ve gün adı
Saniye saniye güncellenen saat

Ödev bilgisi
💡 Özellikler
Dinamik Karşılama Mesajı: Kullanıcının girdiği isimle kişisel karşılama.
Tarih ve Gün: Tarih ve gün adı otomatik olarak hesaplanır.
Canlı Saat: Saat, dakika ve saniye otomatik olarak her saniye güncellenir.
Tek Dosya Yapısı: HTML, CSS ve JS aynı dosya içinde, ek dosya gerektirmez.
Responsive Tasarım: Farklı ekran boyutlarında düzgün görüntü sağlar.

🛠️ Kullanılan Teknolojiler
HTML5
CSS3
JavaScript (ES6)

.
🔧 Nasıl Çalışır?
Sayfa açıldığında prompt() ile kullanıcı ismini alır.
document.getElementById() ile HTML elementleri seçilir.
Kullanıcının girdiği isim, karşılama mesajına eklenir.
Date() nesnesi kullanılarak gün, ay, yıl, saat, dakika ve saniye bilgisi alınır.
Saat ve tarih her saniye setTimeout() ile güncellenir.
Tüm bilgiler ekrana yazdırılır.

📚 Öğrenilen Konular
JavaScript ile kullanıcıdan veri alma (prompt)
DOM manipülasyonu (getElementById, innerText)
Tarih ve saat işlemleri (Date)
Dinamik güncelleme (setTimeout)
CSS ile stil verme
Tek dosya uygulaması

🎉 Son Söz
Bu projeyi yaparken temel JavaScript kavramlarını pekiştirecek ve web sayfası ile kullanıcı etkileşimi oluşturmayı öğrenmiş oldunuz.
Kolay gelsin! 😊



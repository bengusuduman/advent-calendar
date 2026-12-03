# 🎄 Birisi Sana Bir Hediye Bıraktı — Dijital Advent Calendar

Yılbaşı yaklaşırken küçük notlarla yüzlerde ufak bir tebessüm bırakmak için tasarlanmış, **tek HTML dosyasından oluşan** interaktif dijital hediye takvimi.

🔗 **Canlı Demo:** [advent-calendar-roan-seven.vercel.app](https://advent-calendar-roan-seven.vercel.app)

---

## ✨ Özellikler

- **Kişiselleştirilmiş Deneyim:** Ziyaretçi adını veya takma adını girerek kendine özel hediye zarfını açar.
- **26 Sürpriz Kutu:** Karışık düzende sıralanmış 26 kutunun her birinde özel SVG illüstrasyonlar ve yeni yıl dilek notları yer alır.
- **İnteraktif Noel Ağacı:** Açılan her hediye süs olarak ağaca eklenebilir; düzenleme modunda süsler sürükle-bırak ile istenilen yere taşınabilir veya çıkarılabilir.
- **Hatıra Olarak İndirme (PNG):** Süslenen ağaç, kişiye özel isim ve yeni yıl kartpostalı tasarımıyla yüksek çözünürlüklü PNG görseli olarak indirilebilir.
- **Backend Gerektirmez:** Tüm kullanıcı ilerlemesi tarayıcı üzerinde (`localStorage`) saklanır; ek bir sunucu veya veritabanına ihtiyaç duymaz.

---

## 🛠️ Kullanılan Teknolojiler

- **HTML5 & CSS3** (Responsive grid düzeni, özel animasyonlar, `prefers-reduced-motion` erişilebilirlik desteği)
- **Vanilla JavaScript (ES6+)** (Hash tabanlı yönlendirme, Canvas API ile PNG dışa aktarma, `localStorage` durum yönetimi)
- **Inline SVG** (Harici görsel dosyası kullanmadan sıfırdan çizilmiş 26 özel ikon ve ağaç sahnesi)
- **Vercel & Google Analytics (GA4)** (Statik barındırma ve anonim etkileşim takibi)

---

## 🚀 Yerelde Çalıştırma

Herhangi bir kurulum veya paket yüklemesi gerektirmez:

1. Repoyu klonlayın veya `index.html` dosyasını indirin:
   ```bash
   git clone [https://github.com/bengusuduman/advent-calendar.git](https://github.com/bengusuduman/advent-calendar.git)

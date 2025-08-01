# Döviz Çevirici

Modern ve kullanıcı dostu bir döviz çevirici uygulaması. Bu uygulama ile farklı para birimleri arasında hızlı ve kolay dönüşüm yapabilirsiniz.

## 🌟 Özellikler

- **Gerçek Zamanlı Döviz Çevirimi**: Anlık kur bilgileri ile doğru çevrim
- **Çoklu Para Birimi Desteği**: USD, EUR, GBP, JPY, TRY, AUD, CAD, CHF
- **Responsive Tasarım**: Mobil ve masaüstü uyumlu
- **Modern UI**: Bootstrap ile geliştirilmiş şık arayüz
- **Kolay Kullanım**: Basit ve anlaşılır kullanıcı arayüzü

## 📸 Ekran Görüntüsü

![Döviz Çevirici](assets/img/screenshot.png)

## 🚀 Teknolojiler

- **HTML5**: Yapısal tasarım
- **CSS3/LESS**: Stil ve responsive tasarım
- **JavaScript**: İnteraktif özellikler
- **Bootstrap**: UI framework
- **JSON**: Veri yönetimi

## 📁 Proje Yapısı

```
├── index.html              # Ana HTML dosyası
├── package.json            # Node.js bağımlılıkları
├── assets/
│   ├── css/
│   │   ├── style.css       # Ana CSS dosyası
│   │   ├── style.less      # LESS kaynak dosyası
│   │   └── config/         # CSS konfigürasyonları
│   ├── js/
│   │   ├── main.js         # Ana JavaScript dosyası
│   │   ├── change.js       # Döviz çevirme fonksiyonları
│   │   └── bootstrap.min.js
│   ├── img/
│   │   ├── usd.png         # Para birimi simgeleri
│   │   ├── eur.png
│   │   ├── gbp.png
│   │   ├── jpy.png
│   │   ├── try.png
│   │   ├── xau.png
│   │   └── xag.png
│   └── json/
│       └── veri.json       # Kur bilgileri
```

## 🛠️ Kurulum

1. Projeyi klonlayın:
```bash
git clone <repository-url>
cd Js_deneme
```

2. Bağımlılıkları yükleyin:
```bash
npm install
```

3. LESS dosyalarını derleyin:
```bash
npm run build-css
```

4. Projeyi tarayıcıda açın:
```bash
# index.html dosyasını doğrudan tarayıcıda açabilirsiniz
```

## 💻 Kullanım

1. **Tutar Girin**: İlk alana çevirmek istediğiniz tutarı girin
2. **Kaynak Para Birimini Seçin**: Dropdown menüden kaynak para birimini seçin
3. **Hedef Para Birimini Seçin**: Alt dropdown menüden hedef para birimini seçin
4. **Çevir**: "Çevir" butonuna tıklayarak dönüşümü gerçekleştirin
5. **Sonuç**: Çevrilmiş tutar otomatik olarak görüntülenir

## 🔧 Geliştirme

### LESS Derleme
```bash
lessc assets/css/style.less assets/css/style.css
```

### Desteklenen Para Birimleri
- 🇹🇷 TRY (Türk Lirası)
- 🇺🇸 USD (Amerikan Doları)
- 🇪🇺 EUR (Euro)
- 🇬🇧 GBP (İngiliz Sterlini)
- 🇯🇵 JPY (Japon Yeni)
- 🇦🇺 AUD (Avustralya Doları)
- 🇨🇦 CAD (Kanada Doları)
- 🇨🇭 CHF (İsviçre Frangı)

## 📊 Özellikler

- ✅ Responsive tasarım
- ✅ Gerçek zamanlı kur hesaplama
- ✅ Modern ve temiz arayüz
- ✅ Çoklu para birimi desteği
- ✅ Kolay kullanım
- ✅ Mobil uyumlu

## 📞 İletişim

Proje hakkında sorularınız için iletişime geçebilirsiniz.

---

⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!

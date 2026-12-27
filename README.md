# YDS Passaparola

Excel destekli, çoklu setli ve YDS cümle tamamlama modlu tek dosyalı Passaparola uygulaması.

## Topics

passaparola, yökdil, yds, excel, xlsx, html5, github-pages

## Özellikler
- Çember ortasında geri sayım ve süre bitince kalan harften devam etme (`+240s`)
- `Tanım + YDS Sorusu`, `Sadece YDS Sorusu` ve `Sadece Tanım` modları
- `.xlsx`, `.xls` ve `.csv` dosyalarından çok sayfalı soru aktarımı (`Harf | Soru | Cevap | YDS Sorusu`)
- `localStorage` ile tarayıcıda kalıcı kayıt ve Excel dışa aktarma

## Kullanım
1. Canlı sürümü açın veya `index.html` dosyasını tarayıcıda çalıştırın.
2. **Excel / Soru Yönetimi** butonundan `data/` klasöründeki Excel dosyalarından birini seçin.
3. Üst menüden set (`Set_1`–`Set_64`) ve soru modunu seçip **Oyunu Başlat** butonuna basın.
```[cite: 3]

### Dikkat Edilecek Küçük Noktalar
* Uygulama `xlsx.full.min.js` için CDN kullandığından[cite: 3], GitHub Pages üzerinde sorunsuz çalışır; tamamen çevrimdışı veya kurumsal ağ arkasında açılacaksa kütüphaneyi repo içine alıp `<script src="xlsx.full.min.js"></script>` olarak bağlayabilirsiniz.
* İsterseniz `data/` altındaki Excel dosyalarına doğrudan sayfa içinden tek tıkla yüklenebilen kısayol butonları da ekleyebiliriz.

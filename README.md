# Staj ve İş İlanı Panosu

**Ad Soyad:** Arian Nabil

**Site:** https://herrpo.github.io/webtek-ilan-panosu

ISE-201 Web Teknolojileri dönem ödevi. Staj ve iş ilanlarını tek sayfada toplayan, yalnızca HTML, CSS ve JavaScript ile yazılmış bir ilan panosu.

## Adımlar

**Adım 0 - Depo ve yayın:** GitHub'da herkese açık `webtek-ilan-panosu` deposunu açtım, bilgisayarıma indirdim ve GitHub Pages'i `main` dalı üzerinden açtım. Site yayına girdi.

**Adım 1 - Anlamsal iskelet:** `header`, `nav`, `main`, iki `section` ve `footer` ile sayfanın iskeletini kurdum. İlanlar bölümüne `#durum` ve `#ilanlar` öğelerini koydum.

**Adım 2 - Başvuru formu:** Ad soyad, e-posta, telefon, bağlantı, ilgi alanı ve onay kutusundan oluşan bir form yaptım. Doğrulamayı `required`, `type="email"`, `type="url"` ve telefon için `pattern` ile sağladım. `form.js` sayfa yenilenmesini engelliyor, "Başvurunuz alındı." yazıyor ve formu temizliyor.

**Adım 3 - Tema:** `stil.css` içinde `--ton` değişkenini tanımladım (ton: [KENDİ TONUN]). Ana renk, diğer renkler ve düğmeler bu tondan üretiliyor.

**Adım 4 - Duyarlı ızgara:** İlan kartlarını `grid` ve `repeat(auto-fit, minmax(280px, 1fr))` ile dizdim. Telefonda tek sütun, geniş ekranda birden fazla sütun oluyor.

**Adım 5 - Veriden ilan üretmek:** `app.js` ilanları `fetch` ile `ilanlar.json` dosyasından alıyor. Yanıt başarısızsa durum koduyla hata fırlatıyor, başarılıysa JSON'u okuyor. `ilanlar.json` dosyasına kendi uydurduğum 9 ve 10 numaralı ilanları ekledim.

**Adım 6 - Süzgeç ve arama:** Alan seçim kutusu ve arama kutusu birlikte çalışıyor. Arama pozisyon ve firma adında, büyük/küçük harf fark etmeden arıyor. Sonuç yoksa durum "bos" oluyor.

**Adım 7 - Başvuracaklarım:** Her kartta "Listeme ekle" / "Listemden çıkar" düğmesi var. Liste `localStorage`'da `basvuracaklarim` anahtarıyla ilan id'leri dizisi olarak saklanıyor, sayfa yenilenince korunuyor. Başlığın yanındaki sayaç liste boyutunu gösteriyor. Düğmeler için `#ilanlar` üzerinde tek bir dinleyici kullandım.

**Adım 8 - Modüller:** Veri getiren kodu `veri.js` dosyasına taşıdım, `app.js` onu `import` ediyor. `index.html`'de betiği `type="module"` ile bağladım.

## Yapay zekâ kullanımı
Claude ve Gemini adlı yapay zekâ asistanını kullandım.
- **Kontrol:** Yazdığım HTML'i ödevin adımlarına uyup uymadığı açısından kontrol ettirdim, hataları (yinelenen bölüm, çift betik satırı gibi) onunla buldum.
- **Arayüz ve düzen:** Görünüm ve yerleşim alternatifleri üzerinde fikir aldım, seçtiğim düzeni projeme uyarladım.


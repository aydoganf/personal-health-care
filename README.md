# Sağlık takibi

Şeker, kilo ve tahlil sonuçlarını kaydedip çizgi grafikle izlemek için tek sayfalık bir web uygulaması. Tek bir HTML dosyasından oluşur; kurulum, derleme ya da sunucu gerektirmez.

## Kullanım

Depoyu indir ve `index.html` dosyasını tarayıcıda aç:

```bash
git clone https://github.com/aydoganf/personal-health-care.git
cd personal-health-care
open index.html   # macOS; diğer sistemlerde dosyaya çift tıkla
```

## Özellikler

- **Ölçümlerim:** Şeker (mg/dL) ve kilo (kg) için ayrı giriş formu, çizgi grafik ve kayıt listesi.
- **Tahlillerim:** Tüm tahliller son değer, tarih ve değişimle listelenir; yeni tahlil ad ve isteğe bağlı birimle eklenir. Tahlile tıklanınca grafik, değer ekleme formu ve kayıtların olduğu detay sayfası açılır.
- **Referans aralığı:** Tahlile isteğe bağlı min ve maks girilebilir, sonradan değiştirilebilir ya da kaldırılabilir. Sonuçlar listede, kayıtlarda ve grafikte Düşük, Aralıkta ya da Yüksek olarak işaretlenir. Aralık tahlile aittir; değişince eski kayıtlar da yeni aralığa göre işaretlenir.
- **Ondalık değerler:** `98.5` ve `98,5` kabul edilir. Nokta her zaman ondalık ayracıdır; `1.250` değeri `1.25` olarak kaydedilir.
- **Silme ve geri alma:** Silinen kayıt 8 saniye içinde geri alınabilir. Son kaydı silinen tahlil listeden kalkar.
- **Mobil uyum:** Telefon ekranında menü üste taşınır, kartlar alt alta dizilir.

## Veriler

Kayıtlar yalnızca kullandığın tarayıcının local storage alanında, `saglik-takibi:v1` anahtarıyla saklanır; hiçbir sunucuya gönderilmez.

- Tarayıcı verilerini temizlersen kayıtlar silinir.
- Kayıtlar tarayıcılar ve cihazlar arasında eşitlenmez.
- Dosyayı başka bir klasöre ya da adrese taşırsan önceki kayıtlar görünmeyebilir.

Veri yapısı:

```json
{
  "seker": [{ "id": "...", "tarih": "2026-12-21", "deger": 95.6 }],
  "kilo": [{ "id": "...", "tarih": "2026-12-21", "deger": 80.5 }],
  "tahliller": [
    {
      "ad": "HbA1c",
      "birim": "%",
      "min": 4,
      "maks": 6,
      "kayitlar": [{ "id": "...", "tarih": "2026-12-10", "deger": 5.5 }]
    }
  ]
}
```

`min` ve `maks` isteğe bağlıdır; bu alanları olmayan eski kayıtlar değişiklik gerektirmeden çalışır. Eski kayıtlardaki saat bilgisi (`2026-12-21T08:10`) silinmez ama gösterilmez.

## Teknik

Saf HTML, CSS ve JavaScript; kütüphane kullanılmaz, grafikler SVG ile çizilir. Tek dış istek, Google Fonts'tan yüklenen Manrope yazı tipidir. İnternet yoksa sistem yazı tipi kullanılır.

## Not

Bu uygulama yalnızca kişisel kayıt tutmak içindir. Yalnızca değerin senin girdiğin aralıkta olup olmadığını gösterir; sonuçları yorumlamaz, tıbbi tavsiye vermez.

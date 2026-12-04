# Yol Takip

Birkaç ortağın her gün ortak para koyup bir "yol" açtığı, yolların sonucunu ve bakiyesini takip eden mobil web uygulaması (PWA). Arayüz Türkçedir. Tek dosyadır (`index.html`, vanilla JS + CSS), framework ve build adımı yoktur.

## Ne yapar

- Her gün bir yol açılır. Varsayılan: 3 ortak x 25 TL = 75 TL. Ortaklar ve paylar **Ayarlar**'dan değişir.
- Yolun sonucu girilir:
  - **Kazandı**: oran ya da yeni bakiye girilir.
  - **Kaybetti**: yol kapanır, bakiye 0 olur.
  - **Çek**: istenen tutar çekilir.
- **Oran gir**: Maç oynanınca yolun oranı girilir (1'in altı da girilebilir), yol **Beklemede** olur ve kartta "Kazanırsa" tutarı görünür. Sonuç belli olunca **Kazandı** (oran hazır gelir, çekim girilebilir) ya da **Kaybetti** denir. Bekleme ayrıca kaldırılabilir.
- **Sistem**: Sistem kuponu oynanınca yolun kartındaki **Sistem** düğmesi yolu "Sistem oynandı" durumuna alır. Sonuç belli olunca **Tutar gir** ile yeni bakiye (ve istenirse çekim) elle girilir; hiçbir maç tutmadıysa **Hepsi yattı** denir. Yeni bakiye eskisinden düşük de olabilir (kısmi iade). Durum **Sistemi kaldır** ile geri alınır.
- Bir dönem 30 gündür (31 yapılabilir). Bakiye 500 TL'ye ulaşınca 50 TL oyunda bırakılıp kalanı çekmek önerilir. Tutar değiştirilebilir.
- **Kasayı böl**: Bölmeye katılacak aktif yollar işaretlenir (varsayılan: 13. yol hariç hepsi; 13. yol da istenirse seçilebilir) ve seçilenlerin toplam bakiyesi eşit paylara bölünür. Kuruş farkı ilk yollara gider. Önizleme çıkar, elle tetiklenir ve geri alınabilir.
- **İkiye böl**: Aktif bir yolun kartındaki düğmeyle yol iki ayrı tutara ayrılır. 2. parçanın tutarı elle girilir, kalanı yolda kalır. 2. parça aynı günün yeni yolu olur ("Yol 5 · 2. parça"), ayrı gün sayılmaz. Yatırılan ve çekilen tutarlar oranla paylaşılır, toplamlar değişmez. **Son işlemi sil** ile geri alınır.
- Yanlış girişler **Son işlemi sil**, **Yolu sil** ve **Geri al** ile düzeltilir.
- **WhatsApp özeti**: `4.Gün 877 - 127` biçiminde satırlar, kapanan yollar üstü çizili, altında yatırılan / çekilen / oyunda / net toplamları.
- Kış süsü: ekranda hafif kar yağar, üstte yanıp sönen renkli noel ışıkları asılıdır, başlıkta ve kasada küçük bir geyik, boş ekranlarda ağaç ve hediye durur (tıklamayı engellemezler; hareketi azalt ayarı açıksa kar gizlenir, ışıklar sabit kalır).
- Açık ve koyu tema, çevrimdışı çalışma, telefona eklenebilir (ana ekran).

## Kullanım

1. Sitenin adresini telefonda açıp "Ana ekrana ekle" ile kurun.
2. **Ayarlar**'dan ortakları, payları ve dönem kurallarını girin.
3. Alttaki **Yol aç** ile günün yolunu başlatın, sonucu kart üzerindeki düğmelerle girin.
4. **Özet** sekmesinde kişi bazında yatırılan, çekilen, oyundaki ve net tutarlar görünür.

Yerel olarak denemek için `index.html` dosyasını tarayıcıda açmak yeterlidir. Service worker için bir yerel sunucu gerekir, örneğin `python3 -m http.server`.

## Düzenleme şifresi

**Ayarlar > Düzenleme şifresi**'nden şifre belirlenirse uygulama yalnızca sonuçları gösterir (net kart, yollar, bakiyeler, özet, WhatsApp özeti). **Düzenle** düğmesi şifre ister. 5 dakika işlem yapılmazsa ya da sayfa yenilenirse tekrar kilitlenir. Şifre belirlenmezse düzenleme eskisi gibi herkese açıktır.

Şifrenin yalnızca tuzlu özeti (PBKDF2-SHA256) `S.lock` içinde veriyle birlikte eşitlenir, böylece bütün ortaklarda aynı şifre geçerli olur. Şifre repoda tutulmaz.

Bu kilit yanlışlıkla değişikliği ve sonuçlara bakanların düzenlemesini engeller. Güvenlik sınırı değildir: kontrol tarayıcıda yapılır ve Firebase kuralı grup kodunu bilen herkese yazma izni verir. Grup kodunu paylaşmayın.

## Bulut eşitleme (Firebase)

Eşitleme Firebase Realtime Database üzerinden REST + SSE ile yapılır, SDK yoktur.

1. [Firebase konsolunda](https://console.firebase.google.com) bir proje ve **Realtime Database** oluşturun.
2. `index.html` içindeki `DB` sabitine veritabanı adresini yazın.
3. Kurallar sekmesine şunu yazın:

   ```json
   {
     "rules": {
       "gruplar": {
         "$kod": { ".read": true, ".write": true }
       }
     }
   }
   ```

   Erişim, uzun ve rastgele grup koduyla korunur. Kodu bilmeyen kimse veriye ulaşamaz. Kodu herkese açık yerlerde paylaşmayın.
4. Uygulamada **Ayarlar > Yeni grup başlat** ile grup kodu oluşturun. Diğer ortak kodu girerek ya da davet linkiyle (`#k=kod`) bağlanır.

Veri `/gruplar/<grupKodu>.json` altında `{u: güncellemeZamanı, by: cihazId, d: JSON.stringify(S)}` olarak durur. Çevrimdışıyken girilen işlemler bağlantı gelince gönderilir.

Repoda API anahtarı, token ya da şifre yoktur ve olmamalıdır.

## Yayınlama (Netlify)

1. Netlify'da **Add new site > Import an existing project** ile bu GitHub reposunu seçin.
2. **Build command**: boş bırakın. **Publish directory**: `.` (kök).
3. Deploy edin. `main` dalına yapılan her push otomatik yayınlanır.
4. Yayına çıkan değişikliğin telefonlarda görünmesi için `sw.js` içindeki `CACHE` adını artırın (örn. `yol-takip-v4`).

## Veri modeli

Veri tarayıcıda `localStorage` içinde `yol-takip-v1` anahtarında tutulur.

```
S = {
  rules:    { target, keep, length },
  partners: [ { id, name, amt, on } ],
  cycles:   [ {
    id, start, length, rules,
    splits: {},
    paths: [ {
      id, n, date, stake,
      contrib, own, wdBy,
      balance, status,   // "active" | "lost" | "cashed"
      withdrawn,
      log: []            // win | loss | cek | split kayıtları
    } ]
  } ],
  lock,      // { salt, hash } düzenleme şifresi özeti, isteğe bağlı
  updated
}
```

Veri modeli değişirse `migrate()` eski veriyi yeni alanlara taşımalıdır. Geriye dönük uyumluluk bozulmamalıdır.

## Dosyalar

- `index.html`: uygulamanın tamamı
- `manifest.webmanifest`: PWA tanımı
- `sw.js`: ağ öncelikli önbellek (service worker)
- `icons/`: uygulama simgeleri

## Günlük kâr/zarar

Her gün için kâr/zarar yol geçmişinden hesaplanır: kazanç = yeni bakiye - önceki bakiye, kayıp = kaybedilen bakiye. Çekim ve kasa bölme net'i değiştirmez, sayılmaz. Bugünün tutarı ana ekrandaki net kartında ve WhatsApp özetinde, 30 Kasım 2026 ve sonrasındaki günlerin kaydı **Özet > Günlük kâr/zarar** altında görünür. Ayrı veri tutulmaz, bu yüzden geçmiş günler de görünür, bulutla eşitlenir ve "Son işlemi sil" / "Geri al" ile tutarlı kalır.

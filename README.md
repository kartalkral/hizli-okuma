# Hızlı Okuma — hız + anlama antrenmanı (Türkçe)

Bağımlılıksız, tek dosyaya derlenen bir web uygulaması. Amaç hız rekoru kırmak değil:
**okuma hızını ve anlama oranını birlikte** ölçmek, ikisini ayrı ayrı göstermek ve
abartılı vaatlerde bulunmamak.

- Ana sayfa, çalışma seçimi, başlangıç değerlendirmesi, RSVP, öbek okuma, anlama testi,
  sonuç, ilerleme paneli, ayarlar ve bilim notları ekranları hazırdır.
- Hesap yok, sunucu yok, ağ isteği yok. Ayarlar ve oturum geçmişi yalnızca tarayıcıda
  (`localStorage`) tutulur; depolama kapalıysa uygulama bellek moduna düşer ve bunu
  arayüzde açıkça yazar.

## Çalıştırma

```bash
npm run build     # src/ -> tek dosya index.html
npm start         # derle + http://localhost:3000 üzerinde sun
# veya yalnızca:
npm run serve     # derlemeden sun (önce build gerekir)
```

`index.html` tek başına da açılabilir (çift tıklama / `file://`); harici dosya ya da CDN
çağrısı yoktur, internet olmadan çalışır.

## Proje yapısı

```
src/
  index.template.html   kabuk (başlık, #app, #live-region, noscript)
  styles.css            tasarım sistemi: temalar, okuma tipografisi, bileşenler
  core/measurement.js   saf ölçüm fonksiyonları + geçerlilik kuralları
  core/text-utils.js    öbekleme (chunking), RSVP odak noktası, süre hesabı
  content/texts.js      özgün Türkçe metinler + sorular (kolayca genişletilebilir)
  storage.js            localStorage katmanı, ayar doğrulama, geçmiş
  ui.js                 ortak iskelet, gezinme, tema/ayar uygulama, duyurular
  views/home.js         ana sayfa
  views/session.js      seçim, yönerge, okuma (kendi hızı / öbek / RSVP), sorular,
                        inceleme, sonuç
  views/progress.js     ilerleme paneli (özet, grafik + tablo, veri silme)
  core/analysis.js      yerel analiz çekirdeği (normalizasyon, dönem, eğilim, notlar)
  views/analysis.js     analiz sayfası (genel görünüm, iki grafik, notlar, gizlilik)
  views/settings.js     ayarlar ve erişilebilirlik
  views/science.js      bilim notları ve kaynaklar
  app.js                hash yönlendirici + görünüm yaşam döngüsü
build.mjs               dosyaları sırayla birleştirip index.html üretir
server.mjs              bağımlılıksız statik sunucu (0.0.0.0:PORT)
tests/                  birim testleri (node --test) + tarayıcı duman testleri
```

`src/` içindeki dosyalar bilinçli olarak `import/export` kullanmaz; `build.mjs` bunları
`JS_ORDER` sırasıyla tek kapsamda birleştirir ve her modül kendini `App.*` altına yazar.
Aynı dosyalar Node testlerinde `require()` ile de yüklenebilir.

## Testler

```bash
npm run check      # derleme + birim testleri (63 test)
npm test           # yalnızca birim testleri
```

Tarayıcı duman testleri (Playwright, Python) ayrı çalışır; sunucu açık olmalıdır:

```bash
npm run serve &
python3 -m playwright install chromium   # ilk kez
python3 tests/smoke.py    # rotalar, taşma, ölçüm akışı, RSVP, ayarlar
python3 tests/smoke2.py   # karşılaştırma, düşük anlama, iptal, öbek modu, kontrast
python3 tests/smoke3.py   # ekran okuyucu metinleri, klavye, satır uzunluğu
python3 tests/smoke4.py   # boş durumlar, klavye ile uçtan uca akış, mobil oturum
python3 tests/smoke5.py   # analiz sayfası: kayıt->analiz->silme, ağ isteği yok,
                          # filtreler, nokta ayrıntısı, bozuk depolama, mobil
```

Birim testleri neleri kilitler: metinlerin ≥180 kelime olması, soruların tek doğru
cevaplı olması, yasaklı iddiaların içerikte bulunmaması, öbeklemenin kelime kaybetmemesi,
RSVP süre hesabı, `evaluateAttempt` eşikleri, `analyzeHistory` davranışı (n < 3 → eğilim
yok, tempolu ve düşük anlamalı oturumlar hız eğilimine girmez), ayar doğrulama.

## Analiz sayfası (`#/analiz`)

**Tamamen yerel.** Sayfa açılırken yalnızca bu tarayıcıdaki kayıtlar okunur ve istatistikler
istemci tarafında hesaplanır. Sunucuya, dış API'ye veya bulut modeline istek gitmez; ağ
isteği yapmadığı tarayıcı testiyle doğrulanır. Cihazda çalışan bir **yapay zekâ modeli
yoktur** ve arayüzde böyle tanıtılmaz: sayfada "Yerel analiz — cihazınızda, açık kurallarla"
başlığıyla, denetlenebilir istatistik kuralları olduğu açıkça yazar.

İçerik:

1. **Genel görünüm** — tamamlanan oturum sayısı, son çalışma tarihi, ortalama hız, ortalama
   anlama, son dönemdeki değişim ve değerlerin ait olduğu tarih aralığı.
2. **Okuma hızı grafiği** — oturum sırasına göre kelime/dk; her nokta için tıklama/dokunma ve
   klavye odağı ile ayrıntı; metinsel özet + ham veri tablosu.
3. **Anlama grafiği** — ayrı grafik, 0–100% ekseni; hız ile aynı eksende birleştirilmez.
   Soru sayısı ve test biçiminin puanı etkilediği yazılıdır.
4. **Hız ve anlama birlikte** — ödünleşme/koruma/durgunluk durumlarına göre dengeli geri
   bildirim; dayanak (dönem + kaç oturum) her mesajda gösterilir; yeterli veri yoksa
   "Henüz eğilim belirlemek için yeterli oturum yok" denir.
5. **Dönem özeti** — son 7 gün / son 30 gün / tüm kayıtlar; oturum sayısı, ortalama hız,
   ortalama anlama; karşılaştırma **her zaman eşit uzunluktaki** önceki dönemle yapılır.
6. **Kısa analiz notları** — her not gerçek veriden türetilir ve "hangi dönem, kaç oturum"
   dayanağını taşır. Kişilik/zekâ/öğrenme güçlüğü/sağlık çıkarımı yapılmaz.

Veri kaynağı ve kurallar:

- Kaynak: `hizli-okuma:v1:history` (tarayıcı `localStorage`). Kayıt şeması değiştirilmedi;
  analiz yalnızca okur. Depolama kapalıysa bellek modundaki kayıtlar kullanılır ve bu durum
  sayfada yazılır.
- Eski/eksik kayıtlarda anlama puanı `doğru ÷ soru` üzerinden türetilir, ölçüm durumu
  `status` alanından çıkarılır; kimliği veya tarihi okunamayan kayıtlar analize katılmaz ve
  sayısı "Kapsam ve veri kalitesi" kartında raporlanır. Bozuk JSON'da hiçbir sayı gösterilmez.
- Ortalama hız: yalnızca kendi hızında okunan (RSVP hariç) ve anlaması ≥%70 oturumlar.
  Ortalama anlama: anlaması ölçülmüş tüm tamamlanmış oturumlar. İki fark sayfada açıklanır.
- Eğilim: son *k* oturum ile önceki *k* oturum (en az 4 eşleştirilebilir oturum). %10 altı hız
  farkı ve 5 puan altı anlama farkı "belirgin değişim yok".
- Analiz için ayrı bir dosya/anahtar yok: sayfa her açılışta yeniden hesaplar. Kayıtları
  silme (onaylı) analizi de boşaltır.

Erişilebilirlik: grafik SVG'leri `aria-hidden`; aynı veriler nokta düğmeleri (44 px hedef,
`aria-label` ile tarih/mod/değer), metinsel özet ve tablo olarak sunulur. Grafik çizilemezse
veriler listede ve tabloda kalır. Filtre çipleri gerçek radyo düğmeleridir (ok tuşlarıyla
seçilir) ve odak halkası görünürdür.

## Ölçüm mantığı (kısa)

- **Hız** = kelime ÷ gerçek okuma süresi (`performance.now()`, duraklamalar hariç).
  Gösterilen değer 5'in katına yuvarlanır; ham değer "Nasıl hesaplandı?" bölümünde.
- **Geçerlilik:** ≥180 kelime, ≥20 s okuma, tüm sorular yanıtlanmış. Sekme arka planda
  kalma süresi okuma süresinin %20'sini geçerse oturum "düşük güvenilirlik" olur.
- **Anlama** = doğru ÷ soru sayısı. Hıza karıştırılmaz, ayrı gösterilir.
- **RSVP bir ölçüm değildir:** tempoyu kullanıcı seçtiği için yalnızca tempo çalışması
  sayılır ve hız eğilimine dâhil edilmez.
- **Eğilim:** en az 3 geçerli ölçüm gerekir. Anlama %70'in altındaysa o oturum hız
  eğilimine katılmaz; %10'dan küçük farklar "belirgin değişim yok" sayılır.
- Tek oturumdan gelişim sonucu çıkarılmaz; sonuç ekranı bunu her zaman yazar.

## Erişilebilirlik

- Klavye ile tam akış (seçim → okuma → sorular → sonuç) test edilir; odak her zaman görünür.
- RSVP kısayolları: `Boşluk`, `↑`/`↓`, `←`/`→` (duraklatılmışken), `R`, `Esc`.
- Tüm temalar ≥4,5:1 metin kontrastı sağlar (ölçüldü: açık 7,5 · koyu 9,96 · krem 6,94).
- Durumlar yalnızca renkle anlatılmaz; her rozet metin içerir.
- Dokunma hedefleri ≥24×24 CSS px (birincil düğmeler 44 px).
- Hareket azaltma: sistem tercihi ya da Ayarlar'dan zorunlu; RSVP akışı bozulmaz.
- Süs SVG'ler `aria-hidden`, grafiklerde `role="img"` + metin özeti; aynı veriler tabloda.
- Ekran okuyucu için kelimeler tek tek sesli duyurulmaz; metnin tamamı RSVP ekranından
  açılabilir.

## İçerik ekleme

`src/content/texts.js` içine aynı şemada bir nesne ekleyin (`id`, `title`, `level`,
`paragraphs`, `note`, `questions[{id, type, stem, options[4], correct, explanation}]`).
Sonra `npm run check` çalıştırın; kelime sayısı, soru sayısı ve doğru cevap tutarlılığı
otomatik denetlenir.

## Varsayımlar ve bilinçli sınırlar

1. **Türkçe için yetişkin okuma normu yok.** Ekranda hiçbir "normal aralık" iddiası
   kullanılmadı; "başlangıç / orta / ileri" etiketleri uygulama içi bir kolaylıktır.
2. **Ölçüm eşikleri ürün kararıdır** (180 kelime, 20 s, %20 arka plan süresi). Amaç
   gürültülü tahminleri elemek; bilimsel bir standart olduğu iddia edilmez.
3. **Metinler özgündür ve bilgi kaynağı değildir.** İçerikte kesin istatistik, sağlık
   iddiası veya tartışmalı sav kullanılmadı; bilim notları sayfasında kanıt düzeyleri
   ve kaynaklar ayrıca listelenir.
4. **Anlama testi dört seçenekli sorularla ölçülür.** Tahminle ~%25 alınabileceği sonuç
   ekranında yazılıdır; puan tek başına "anladı" kanıtı sayılmaz.
5. **Gelişim iddiası yok.** "8 haftada %15–25" gibi bir sayı ürün içinde kullanılmadı;
   böyle bir iddia ancak kendi pilot verisiyle (n ≥ 60) söylenebilir.
6. **Depolama sınırı:** tarayıcı verisi temizlenirse kayıtlar silinir; gizli sekme veya
   sandbox'lı önizlemede `localStorage` kapalıysa uygulama bellek modunda çalışır.
7. **Sunucu yok:** cihazlar arası eşitleme, hesap, çok kullanıcılı veri bilinçli olarak
   kapsam dışıdır.
8. **Playwright testleri depoya bağımlılık eklemez**; `npm test` yalnızca Node'un kendi
   test çalıştırıcısını kullanır (`node --test`).

## Bilinen sınırlar

- Ölçümler kısa metinlerle yapıldığı için oturumlar arası küçük farklar metin
  zorluğundan kaynaklanabilir; bu yüzden eğilim için 3+ ölçüm ve %10 eşiği kullanılır.
- Kelime/dk, Türkçe gibi eklemeli dillerde tek başına ideal karşılaştırma ölçüsü değildir.
- Uygulama tanı aracı değildir; okuma güçlüğü yaşayan kullanıcılar için uzman yönlendirmesi
  önerilir (arayüzde de yazılıdır).

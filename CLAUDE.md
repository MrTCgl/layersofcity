# CLAUDE.md — Proje Anayasası

Bu proje "layersofcity" (çalışma adı): yeni bir metropole giden kişinin şehri
sade bir harita üzerinde katmanlarla "okumasını" sağlayan statik web uygulaması.
Navigasyon değil, **oryantasyon** aracıdır.

## Okuma sırası (her oturumun başında)

1. `PROJE_PLANI.md` — konsept, katman yapısı, yol haritası
2. `docs/TASARIM.md` — renkler, tipografi, ikon ve harita stili kuralları
3. `docs/VERI.md` — klasör yapısı, GeoJSON şeması, i18n formatı
4. `docs/ETAPLAR.md` — kodlama etapları ve **güncel durum**

## Değişmez kararlar

Bu kararlar kullanıcı ile tartışılarak alındı. Bir oturumda değiştirme; gerekçen
varsa kullanıcıya sor:

- **Saf statik site.** Sunucu, veritabanı, API anahtarı, build zorunluluğu yok.
  Vanilla HTML/CSS/JS. Framework (React/Vue/vb.) ekleme.
- **İzinli harici bağımlılıklar (kapalı liste):** MapLibre GL JS (harita,
  yerel kopya) + yalnızca **anahtarsız/ücretsiz** servisler: OpenFreeMap
  (harita karoları), Open-Meteo (hava), Frankfurter (döviz). API anahtarı isteyen hiçbir servis eklenmez. Canlı veri
  gelmezse uygulama bozulmaz; ilgili bölüm sessizce gizlenir veya son bilinen
  değer gösterilir.
- **Çok şehirli mimari.** Şehir = `data/<sehir>/` klasörü. Yeni şehir eklemek
  kod değişikliği gerektirmemeli.
- **Kullanıcıya soru sorulmaz.** Persona/anket/sihirbaz ekranı yok. Ziyaret
  amaçları katman grupları olarak var olur: **Varış, Omurga, Keşfet, Bölgeler,
  İhtiyaçlar**. Bölgeler yalnızca alan gösterir (Turistik, Ticari, Eğitim,
  Doğal); nokta bazlı pratik ihtiyaçlar (kiralık araç, market, eczane,
  hastane, yakıt, müze, kütüphane) İhtiyaçlar grubundadır; Keşfet noktaları
  (tarihi, modern, doğa, gastronomi, alışveriş, oteller, yurtlar, kamu)
  şehir geneline yayılıdır. (Bütçe seçici 2026-07-10'da kullanıcı kararıyla
  kaldırıldı.)
- **Harita tam ekrandır; panel yoktur.** Tüm kontroller haritanın üzerinde
  yüzer: sol üstte şehir çubuğu (künye + canlı hava); üst ortada Girişler/Hatlar
  ikon çipleri (Hatlar altından metro/tramvay/otobüs/tren); SOL kenardan kayan
  **Bölgeler** çekmecesi; altta `Keşfet · İhtiyaç` barı (yukarı açılan ikon
  menüleri; açık katman varken etiket grup rengini alır); sağ altta dikey
  kontrol sütunu: koordinat kutusu, **altlık değiştirici** (Sade / OSM Detaylı
  [= resmi OSM **Shortbread** vektör karoları, yerel stil kopyası] / Uydu /
  Uydu HD [= Esri Clarity, aynı yerin daha net çekimi] / Karma +
  OSM notları / GPS izleri [şeffaflık kaydırıcılı]), Home (altında saklı
  +/−/pan yığını), Konumum. Maksimum zoom 19 (bina düzeyi); Sade altlıkta yazı
  detayı zoom'la kademeli artar (ilçe→mahalle→sokak→bina adları).
  Haritada uzun basma → yer kartı. Ayrıntı: `docs/TASARIM.md`.
- **Otobüs hattı okuma (2026-09-20, önce İzmir).** `city.json`'da
  `"buslines": true` olan şehirde Hatlar menüsündeki **otobüs ikonuna
  dokununca** altında bir **hat no kutusu** açılır (ikona dokunulmadan
  görünmez; menü kapanınca gizlenir — ama çizili hat varsa geri gelir, çünkü
  hattı kaldıran "×" orada): numara/ad yazılır, o hat gidiş-dönüş güzergâhıyla çizilir;
  birkaç hat aynı anda ayrı renklerde durabilir. Çizili hattın durağına
  dokununca kart o durakta duran bütün hatları listeler ve çizdirir —
  **aktarmayı kullanıcı gözüyle kurar, uygulama önermez.** Aynı kutuda
  **tüm hatlar** anahtarı var: bütün ağ birden, geldiği **bölgeye göre renkli**
  (kuzey/doğu/güneydoğu/güney/güneybatı/batı/merkez). Bölge çipine dokununca
  gerisi soluyor ve o bölgenin her hattının numarası haritada çıkar; arama
  kutusuna yazılan hat ağın içinde kalın ve tema kontrastıyla öne çıkar.
  Veri operatörün açık verisinden gelir (İzmir'de ESHOT); ayrıntı
  `docs/VERI.md`.
- **Yol tarifi uygulama içinde çözülmez.** (2026-09-20'de yeniden onaylandı:
  kullanıcı iki nokta arası otobüs/aktarma arayan bir araç istedi, sonra
  istemediğine karar verdi. Uygulama **rota aramaz, aktarma önermez**; hatları
  görünür kılar, kararı kullanıcı verir. Çalışan bir prototip ölçüldü ve
  yazılmadı — yeniden önerme.) Haritada seçilen yer için küçük yer
  kartı açılır; "Yol tarifi" düğmesi Google Maps'i **anahtarsız URL şemasıyla**
  dış bağlantı olarak açar. Uygulama oryantasyon aracıdır; navigasyon Google'a
  devredilir.
- **Şehir çubuğu + künye:** haritada şehir adı · tarih · yerel saat · hava
  simgesi görünür; tıklayınca künye kartı açılır (dil, para birimi + USD
  karşılığı, temel fiyat tablosu, 5 günlük hava tahmini). Fiyat tablosu
  editoryaldir ve güncelleme tarihi olmadan yayınlanmaz.
- **Açılış ekranı = sade dünya haritası.** Üzerinde yalnızca hazır şehirlerin
  nokta+isimleri. Şehre tıklamak giriştir. Sol üst logo her yerden bu ekrana döndürür.
  En altta ortada ince/harf aralıklı iletişim adresi: **layersofcity@gmail.com**.
  Sağ üstte dil düğmesinin solunda **ⓘ** butonu → ortada şeffaf popup, uygulama
  özellikleri tek cümlelik satırlarla (`appinfo.*` i18n anahtarları).
- **Az yazı, sade görünüm.** Uzun paragraf yok; kısa etiket ve tek cümlelik ipuçları.
  Katman adları olabildiğince tek kelime: "Girişler" (giriş kapıları değil),
  "Oteller" (otel bölgeleri değil), "Konutlar", "Öğrenciler".
  Çizgisel (stroke) ikonlar; canlı/cırtlak renk yok. Ayrıntı: `docs/TASARIM.md`.
- **Logotip:** "layers of city" açılış ekranında **Ballet** fontuyla
  (Omnibus-Type, OFL; yerel barındırılır), hafif eğik, turistik his;
  üst bardaki logo sade kalır.
- **Tema:** açık (soluk pastel) + koyu. Harita altlığı temayla birlikte değişir.
- **6 dil mimarisi** (en, de, fr, it, es, tr); içerik önce en+tr.
  Arayüzde sabit yazı (hardcoded string) bırakma; her metin i18n dosyasından gelir.
- **Üyelik yok.** Tercihler `localStorage`'da. Analitik yalnızca çerezsiz araçla:
  **Cloudflare Web Analytics** (2026-10-01, kullanıcı kararı; `index.html`'de elle
  eklenen beacon — site Worker üzerinden sunulduğu için otomatik ekleme çalışmıyor).
- **Rehberli mod** isteğe bağlıdır; varsayılan kapalı, kimseye dayatılmaz.

## Çalışma disiplini (limitli oturumlar için)

- Kodlama `docs/ETAPLAR.md`'deki sırayla, **oturum başına bir etap** hedefiyle yapılır.
- Etaba başlarken durumunu `🔵 devam ediyor` yap; bitince `✅ tamam` yap,
  tarih düş, commit'le ve push'la.
- Oturum yarıda kalırsa: yapılanları commit'le, etabın "Durum notu" satırına
  kalınan yeri tek cümleyle yaz. Push etmeden oturumu bitirme.
- Bir etabın "Bitti sayılır" listesi tamamlanmadan sonraki etaba geçme.
- Her etap sonunda tarayıcıda elle doğrula (mobil genişlik dahil, iki temada).

## Üslup kuralları

- Kod: değişken/fonksiyon adları ve kod içi yorumlar **İngilizce**.
- Commit mesajları ve dokümanlar **Türkçe** (kullanıcı Türkçe okuyor).
- Kullanıcıya görünen her metin i18n anahtarıdır; Türkçesi `sen` diliyle, kısa ve samimi.

## Test ve kapsam
- Değiştirdiğin kısmın testlerini bir kez çalıştır. Tüm testleri en sonda bir kez çalıştır.
- Murat istemedikçe hız ölçümü yapma, eski ve yeni sürümü karşılaştırma, geçen testleri tekrarlama.
- İstenen işin içindeki küçük ve geri alınabilir kararları kendin ver, ne seçtiğini tek satırla yaz. İşin dışında kalan önerileri yapma, sonunda listele. Yayınlama, silme, ödeme ve görünümü değiştirme öncesinde Murat'a sor.
- Varsayılan çaba düşüktür (low). İnatçı hata, ödeme, güvenlik ve veri taşıma işlerinde orta çaba (medium) kullanılabilir; nedenini tek satırla yaz.
- Tekrarlaması zor hatalarda ve veri taşıma gibi riskli değişikliklerde gerektiği kadar kontrol et.
- Derleme, test ve emülatör gibi bilgisayarda yapılabilen işler Murat'ın bilgisayarında yapılır, GitHub Actions'ta değil. Site yayınları ve zamanlı güncellemeler bu kuralın dışındadır.

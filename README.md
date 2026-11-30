# Sahâbe Coğrafyası – Dijital Atlas

Sahâbîlerin hangi şehir ve bölgelerle ilişkilendirildiğini kaynaklarıyla birlikte gösteren, tek dosyalık ve çevrimdışı çalışabilen bir atlas.

Atlas, Hüseyin Akgün'ün *Sahâbe Coğrafyası* adlı yüksek lisans tezinin (1999; Gece Kitaplığı, 1. bs., Ocak 2015) veri tabanına dayanır. 1999'da FileMaker Pro ile hazırlanan bu veri tabanı, Şâmile ve yapay zekâ desteğiyle bulunan yeni kayıtlarla (istidrâk) birleştirilmiştir.

## İçindekiler

- [Neler var?](#neler-var)
- [Nasıl kullanılır?](#nasıl-kullanılır)
- [Veri yapısı](#veri-yapısı)
- [Kaynaklar ve yöntem](#kaynaklar-ve-yöntem)
- [Yapay zekâ kullanımı](#yapay-zekâ-kullanımı)
- [Atıf](#atıf)

## Neler var?

- **Akgün kayıtları:** Tezdeki 1.768 sahâbî–yer kaydı.
- **İstidrâk kayıtları:** Tezde bulunmayıp klasik kaynaklarda tespit edilen 1.417 ek kayıt. Her biri, ilgili kaynaktan alınan Arapça ibare ve sayfa göstergesiyle birlikte verilir.
- Toplam 218 merkez/şehir, 3.185 kayıt.
- Coğrafi atlas (harita), Sahâbe dizini, istatistikler ve metodoloji sayfaları.
- Şehir arama, harf ve yazar (Akgün / istidrâk) süzgeçleri, kayıtları CSV olarak dışa aktarma.

Mekke ve Medine, kayıt sayısının çokluğu nedeniyle istidrâk kapsamının dışında tutulmuştur.

## Nasıl kullanılır?

Kurulum gerekmez. `sahabe_cografyasi_dijital_atlas.html` dosyasını bir tarayıcıda açmak yeterlidir. Dosya tek parçadır; veriler, harita zemini ve kod içine gömülüdür, internet bağlantısı gerekmez.

`istidrak_eklenen_kayitlar.md` dosyası, istidrâk kayıtlarının nasıl eklendiğini, hangi düzeltmelerin yapıldığını ve her aşamadaki kontrolleri adım adım gösteren çalışma günlüğüdür.

## Veri yapısı

Dosyada üç veri bloğu bulunur:

| Blok | İçerik |
|---|---|
| `RAW_DATA` | Akgün kayıtları: `[ad, yer, not, kaynak, bölge, ilişki türü]` |
| `istidrak-data` | İstidrâk kayıtları: ad, Arapça ad, yer, bölge, ilişki türü, kaynaklar, Arapça ibare ve atıf |
| `arabic-data` | Sahâbî adlarının Arapça yazılışı |

İlişki türleri: Fetih / Gaza, Yerleşim / İkamet, Vefat / Şehadet, Hicret, Nisbe / Sayılma, Ziyaret / Sefer, Valilik / Görev ve İstidrâk.

## Kaynaklar ve yöntem

İstidrâk kayıtları yalnızca şu eserlerin yüklenen metinlerinden çıkarılmıştır:

- İbn Hacer el-Askalânî, *el-İsâbe fî temyîzi’s-sahâbe*
- İbn Abdülber, *el-İstî‘âb fî ma‘rifeti’l-ashâb*
- İbnü’l-Esîr, *Üsdü’l-gâbe fî ma‘rifeti’s-sahâbe*
- İbn Sa‘d, *et-Tabakâtü’l-kübrâ* (thk. Ali Muhammed Ömer, Mektebetü’l-Hancî, 1421/2001)

Bir kaydın eklenebilmesi için kaynaktaki ibarenin, sahâbînin o yere gittiğini veya orada bulunduğunu göstermesi gerekir. el-İsâbe'de sahâbîlik bakımından 3. ve 4. kısımda anılan kişiler kapsama alınmamıştır. Akgün kayıtlarıyla çakışan istidrâk kayıtları, aynı kişi ve aynı yer için tekrar edilmemiş; yazım farkı olanlar Akgün'deki ad yazımıyla eşitlenmiştir. Tezdeki kayıtlara dokunulmamıştır.

Adlar TDV İslâm Ansiklopedisi imlâsına, kaynak gösterimleri İSNAD Atıf Sistemi'nin 2. edisyonuna göre düzenlenmiştir.

## Yapay zekâ kullanımı

Bu çalışma yapay zekâ (Claude) ve Şâmile (el-Mektebetü’ş-Şâmile) destekli olarak hazırlanmıştır. Kayıtlar, yüklenen kaynak metinlerle karşılaştırılmıştır. Yine de her kaydın sayfa ve ibare bakımından, atıf yapmadan önce asıl kaynaktan kontrol edilmesi tavsiye edilir.

## Atıf

Akgün kayıtları için:

> Hüseyin Akgün, *Sahâbe Coğrafyası* (Yüksek Lisans Tezi, 1999; İstanbul: Gece Kitaplığı, 1. bs., 2015).

İstidrâk kayıtlarında ise doğrudan kaydın gösterdiği klasik kaynağa atıf yapılması önerilir.

## Lisans

Lisans belirtilmemiştir. Kullanım ve paylaşım koşullarını belirlemek eser sahibine aittir.

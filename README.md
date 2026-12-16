# Sahâbe Coğrafyası – Dijital Atlas

Sahâbîlerin hangi şehir ve bölgelerle ilişkilendirildiğini kaynaklarıyla birlikte gösteren, tek dosyalık ve çevrimdışı çalışabilen bir atlas.

Atlas, Hüseyin Akgün'ün *Sahâbe Coğrafyası* adlı yüksek lisans tezinin (1999; Gece Kitaplığı, 1. bs., Ocak 2015) veri tabanına dayanır. 1999'da FileMaker Pro ile hazırlanan bu veri tabanı, Şâmile ve yapay zekâ desteğiyle bulunan yeni kayıtlarla (istidrâk) birleştirilmiştir. Dr. Abdülcelil Alpkıray’ın çalışmalarından da kontrollü bir şekilde istifade edilmiştir.

## İçindekiler

- [Neler var?](#neler-var)
- [Nasıl kullanılır?](#nasıl-kullanılır)
- [Veri yapısı](#veri-yapısı)
- [Kaynaklar ve yöntem](#kaynaklar-ve-yöntem)
- [Ek tespitler ve teşekkür](#ek-tespitler-ve-teşekkür)
- [Yapay zekâ kullanımı](#yapay-zekâ-kullanımı)
- [Atıf](#atıf)

## Neler var?

- **Akgün kayıtları:** Tezdeki 1.774 sahâbî–yer kaydı (1.147 tekil sahâbî).
- **İstidrâk kayıtları:** Tezde bulunmayıp klasik kaynaklarda tespit edilen 1.591 ek kayıt. Üçü dışında her biri, ilgili kaynaktan alınan Arapça ibare ve sayfa göstergesiyle birlikte verilir. Bu kayıtlar 1.176 sahâbîye aittir; bunların 844'ü Akgün'ün veri tabanında hiç bulunmaz, 332'si ise Akgün'de bulunup yeni yer bilgisi eklenen kişilerdir.
- Toplam 247 merkez/şehir, 3.365 kayıt, 1.991 tekil sahâbî.
- Coğrafi atlas (harita), Sahâbe dizini, istatistikler ve metodoloji sayfaları. Haritada genel görünüm, Anadolu odağı ve yakınlaştırma/uzaklaştırma vardır; bazı merkezler için kısa açıklama notları gösterilir.
- Şehir arama (Arapça merkez adlarıyla da), bölge, merkez, ilişki türü ve kaynak (Tümü / Yalnızca Akgün / Yalnızca istidrâk) süzgeçleri, sahâbî adı, tarihî ibare veya kaynak üzerinden dizinde arama, kayıtları CSV olarak dışa aktarma (tüm veri veya o anki süzgece uyan kayıtlar).
- Bir sahâbînin gittiği yerleri haritada gösterme.

Mekke ve Medine, kayıt sayısının çokluğu nedeniyle istidrâk kapsamının dışında tutulmuştur; bu iki yer veri kümesinde merkez olarak da yer almaz.

## Nasıl kullanılır?

Kurulum gerekmez. `index.html` dosyasını bir tarayıcıda açmak yeterlidir. Dosya tek parçadır; veriler, harita zemini ve kod içine gömülüdür, internet bağlantısı gerekmez; yalnızca "Google Harita'da Aç" bağlantısı çevrimiçi bir harita açar.

`sahabe_cografyasi.kml` dosyası, 247 merkezi Google Earth veya Google My Maps'te açmak için hazırlanmış KML dışa aktarımıdır. Merkez koordinatları ve sayılar `index.html` ile aynıdır; birini güncellerken ötekini de güncelleyin.

`istidrak_eklenen_kayitlar.md` dosyası, istidrâk kayıtlarının nasıl eklendiğini, hangi düzeltmelerin yapıldığını ve her aşamadaki kontrolleri adım adım gösteren çalışma günlüğüdür.

## Veri yapısı

Dosyada dört veri bloğu ve kod içinde iki yardımcı tablo bulunur:

| Blok | İçerik |
|---|---|
| `RAW_DATA` | Akgün kayıtları: `[ad, yer, not, kaynak, bölge, ilişki türü]` |
| `istidrak-data` | İstidrâk kayıtları: `id`, `name`, `ar`, `place`, `region`, `category`, `note`, `sources`, `evidence` (Arapça ibare ve atıf), `shamela`, `verificationNote`, `existingInAkgun` |
| `arabic-data` | Sahâbî adlarının Arapça yazılışı (2.251 ad) |
| `land-data` | Haritanın kara zemini (TopoJSON); merkez koordinatları `CITY_COORDS` (247 merkez) içindedir |

Merkezlerin Arapça adları `CITY_AR`, merkez açıklama notları `CITY_NOTES` tablosunda tutulur.

İlişki türleri:

- **Akgün kayıtlarında:** Yerleşim / İkamet, Fetih / Gaza, Vefat / Şehadet, Ziyaret / Sefer, Nisbe / Sayılma, İdare / Görev, Türbe / Rivayet, Defin, Diğer ve Belirtilmemiş.
- **İstidrâk kayıtlarında:** Fetih / Gaza, Vefat / Şehadet, Yerleşim / İkamet, Nisbe / Sayılma, Hicret, Ziyaret / Sefer, İdare / Görev, Defin, Türbe / Rivayet, Diğer ve İstidrâk (yerin hangi ilişkiyle anıldığı kaynaktan belirlenemeyen kayıtlar).

Bölgeler on bir başlık altında toplanır: Arap Yarımadası, Kuzey Afrika, Şam, Irak, Anadolu, Akdeniz Adaları, Azerbaycan–Ermenistan, İran, Horasân ve Mâverâünnehr, Hindistan ve Sind, Çin.

## Kaynaklar ve yöntem

İstidrâk kayıtlarının büyük bölümü şu dört eserin yüklenen neşirlerinden çıkarılmıştır:

- İbn Hacer el-Askalânî, *el-İsâbe fî temyîzi’s-sahâbe*
- İbn Abdülber, *el-İstî‘âb fî ma‘rifeti’l-ashâb* (Türkî neşri)
- İbnü’l-Esîr, *Üsdü’l-gâbe fî ma‘rifeti’s-sahâbe* (Rifâî neşri)
- İbn Sa‘d, *et-Tabakâtü’l-kübrâ* (thk. Ali Muhammed Ömer, Mektebetü’l-Hancî, 1421/2001)

Akgün kayıtlarındaki *el-İstî‘âb* ve *et-Tabakâtü’l-kübrâ* atıfları da aynı neşirlere göredir.

Akgün'ün tezinde bu dört eserin dışında da kaynaklar kullanıldığı için, bu boşluğu kapatmak üzere Şâmile'den ayrıca başka eserler taranmıştır. Bunlardan kayıt alınan başlıca eserler şunlardır: Halîfe b. Hayyât (*et-Tabakât*, *et-Târîh*), el-Hatîb el-Bağdâdî (*Târîhu Bağdâd*), İbn Asâkir (*Târîhu Dımaşk*), İbn Hibbân (*Meşâhîru ulemâi’l-emsâr*), İbn Abdülhakem (*Fütûhu Mısr ve’l-Mağrib*), Belâzürî (*Fütûhu’l-büldân*, *Ensâbü’l-eşrâf*) ve Taberî (*Târîhu’r-rusül ve’l-mülûk*). Bunların yanında az sayıda kayıt; Ebû Nuaym, Yâkūt el-Hamevî, İbn Kesîr, ez-Zehebî, es-Süyûtî ve diğer bazı eserlerden alınmıştır. Bu eserlerden alınan kayıtların sayfa göstergesi Şâmile'deki neşre göredir.

Bir kaydın eklenebilmesi için kaynaktaki ibarenin, sahâbînin o yere gittiğini veya orada bulunduğunu göstermesi gerekir. Bunun istisnası, [aşağıda](#ek-tespitler-ve-teşekkür) açıklanan Anadolu kayıtlarıdır. el-İsâbe'de sahâbîlik bakımından 3. ve 4. kısımda anılan kişiler kapsama alınmamıştır. Akgün kayıtlarıyla çakışan istidrâk kayıtları, aynı kişi ve aynı yer için tekrar edilmemiş; yazım farkı olanlar Akgün'deki ad yazımıyla eşitlenmiştir. Tezdeki kayıtlara, *Fütûhu’l-büldân*’ın Şâmile’deki neşriyle (Dâr ve Mektebetü’l-Hilâl, 1988) karşılaştırılıp kitapta bulunmadığı görülen atıflar dışında dokunulmamıştır; sayfası farklı olanlar düzeltilmiştir. Bu atıflara dayanan kayıtlardan başka kaynaklarda doğrulananlar (ör. Taberî, İbnü’l-Esîr, Beğavî, Ebü’l-Arab) o kaynaklara atfedilerek ve gerektiğinde yer bilgisi düzeltilerek korunmuş, doğrulanamayanlar çıkarılmıştır. Ayrıca veri tabanındaki sahâbîlerin adları *Fütûhu’l-büldân* ve İbn Abdülhakem’in *Fütûhu Mısr ve’l-Mağrib*’inde (Mektebetü’s-Sekâfe, 1415) yer adlarıyla birlikte taranmış; kişinin o yere gittiği, orada savaştığı, görev yaptığı, yerleştiği veya öldüğü açıkça anlaşılan kayıtlar istidrâk katmanına eklenmiştir (`IST-FTH-` kodlu kayıtlar). “Denildi” (ويقال) kaydıyla gelen rivayetler, kişisi belirsiz eşleşmeler ve yalnızca mektup gönderme veya tayin etme bildiren ibareler alınmamıştır. Bu taramayla Aynu Şems, Cebele, Cerme, Nesâ, Şehrizor, Veddân (Fizan), Zâtü’s-Savârî ve Zevîle merkezleri eklenmiştir. Eski kayıtların bir kısmında "not" ve "kaynak kontrolü" alanları, kaydın kendi kategori, yer ve atfından türetilen kısa ifadelerle doldurulmuştur; bu ifadeler ek bir bilgi içermez.

Adlar TDV İslâm Ansiklopedisi imlâsına, kaynak gösterimleri İSNAD Atıf Sistemi'nin 2. edisyonuna göre düzenlenmiştir.

## Ek tespitler ve teşekkür

Dr. Abdülcelil Alpkıray’ın çalışmalarından kontrollü bir şekilde istifade edilmiştir; kendisine teşekkür ederiz. Bu yolla eklenen 84 kayıt `IST-AKP-` kodunu taşır.

- **Anadolu:** Tespitler imkân ölçüsünde kaynaklarla karşılaştırılmıştır. Tâbiîn neslinden olduğu sabit olan şahıslara dair olanlar ile isim, tarih veya yer bakımından hatalı olduğu anlaşılanlar alınmamıştır. Anadolu için daha geniş bir ölçü benimsenmiş, yalnız fetih anlatılarına veya yerel rivayete dayanan bilgiler de dayanağı belirtilerek kaydedilmiştir. Başka bir yerde vefat ettiği bilinen kimselerin Anadolu’da medfun olduğu kabul edilmemiştir. Arapça ibaresi bulunmayan üç kayıt bu gruptadır. Sahâbîliği tanınmayan iki şahsa ait “Türbe / Rivayet” kayıtları tekil sahâbî toplamına dâhil edilmez.
- **İran ve çevresi:** Her kayıt için kaynak ibaresi aranmıştır. İbaresi tespit edilemeyenler ile sahâbîliği sabit olmayan şahıslara dair olanlar alınmamıştır.

**Kaynakça**

- Alpkıray, Abdulcelil. “İran Coğrafyasındaki Sahâbe Hareketliliğinin Dijital Konumlandırması”. *Akademik Siyer Dergisi* 14 (Aralık 2026), 230-271.
- Alpkıray, Abdulcelil. “Türkiye Coğrafyasında Bulunan Sahâbîler”. *Harran İlahiyat Dergisi* 55 (Haziran 2026), 184-214. https://doi.org/10.30623/hij.1853514

## Yapay zekâ kullanımı

Bu çalışma yapay zekâ (Claude) ve Şâmile (el-Mektebetü’ş-Şâmile) destekli olarak hazırlanmıştır. Kayıtlar, yüklenen kaynak metinlerle karşılaştırılmıştır. Yine de her kaydın sayfa ve ibare bakımından, atıf yapmadan önce asıl kaynaktan kontrol edilmesi tavsiye edilir.

## Atıf

Akgün kayıtları için:

> Hüseyin Akgün, *Sahâbe Coğrafyası* (Yüksek Lisans Tezi, 1999; İstanbul: Gece Kitaplığı, 1. bs., 2015).

İstidrâk kayıtlarında ise doğrudan kaydın gösterdiği klasik kaynağa atıf yapılması önerilir.

## Lisans

Lisans belirtilmemiştir. Kullanım ve paylaşım koşullarını belirlemek eser sahibine aittir.

# Sahâbe Coğrafyası – Dijital Atlas / Geography of the Sahāba – Digital Atlas

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

Sahâbîlerin hangi şehir ve bölgelerle ilişkilendirildiğini kaynaklarıyla birlikte gösteren, tek dosyalık, çevrimdışı çalışabilen ve **Türkçe / İngilizce (TR / EN)** arayüz destekli bir dijital atlas.

Atlas, Hüseyin Akgün'ün *Sahâbe Coğrafyası* adlı yüksek lisans tezinin (1999; Gece Kitaplığı, 1. bs., Ocak 2015) veri tabanına dayanır. 1999'da FileMaker Pro ile hazırlanan bu veri tabanı, Şâmile ve yapay zekâ desteğiyle bulunan yeni kayıtlarla (istidrâk) birleştirilmiştir. Dr. Abdülcelil Alpkıray’ın çalışmalarından da kontrollü bir şekilde istifade edilmiştir.

### İçindekiler

- [Neler var?](#neler-var)
- [Nasıl kullanılır?](#nasıl-kullanılır)
- [Veri yapısı](#veri-yapısı)
- [Kaynaklar ve yöntem](#kaynaklar-ve-yöntem)
- [Ek tespitler ve teşekkür](#ek-tespitler-ve-teşekkür)
- [Yapay zekâ kullanımı](#yapay-zekâ-kullanımı)
- [Atıf](#atıf)
- [Lisans](#lisans)

### Neler var?

- **Akgün kayıtları:** Tezdeki 1.774 sahâbî–yer kaydı (1.147 tekil sahâbî).
- **İstidrâk kayıtları:** Tezde bulunmayıp klasik kaynaklarda tespit edilen 1.591 ek kayıt. Üçü dışında her biri, ilgili kaynaktan alınan Arapça ibare ve sayfa göstergesiyle birlikte verilir. Bu kayıtlar 1.176 sahâbîye aittir; bunların 844'ü Akgün'ün veri tabanında hiç bulunmaz, 332'si ise Akgün'de bulunup yeni yer bilgisi eklenen kişilerdir.
- Toplam 247 merkez/şehir, 3.365 kayıt, 1.991 tekil sahâbî.
- **Türkçe / İngilizce (TR / EN) dil desteği:** Üst çubuktaki dil seçici ile tüm arayüz, bölgeler, ilişki türleri, merkez notları, istatistik grafikleri, metodoloji bölümü, profil penceresi ve CSV başlıkları anlık olarak Türkçe ve İngilizce arasında değiştirilebilir. Dil tercihi tarayıcıda (`localStorage`) saklanır; `?lang=en` veya `?lang=tr` adres parametresiyle doğrudan istenen dilde açılabilir.
- Coğrafi atlas (harita), Sahâbe dizini, istatistikler ve metodoloji sayfaları. Haritada genel görünüm, Anadolu odağı ve yakınlaştırma/uzaklaştırma vardır; bazı merkezler için kısa açıklama notları gösterilir.
- Şehir arama (Türkçe, İngilizce ve Arapça merkez adlarıyla), bölge, merkez, ilişki türü ve kaynak (Tümü / Yalnızca Akgün / Yalnızca istidrâk) süzgeçleri; sahâbî adı, tarihî ibare veya kaynak üzerinden dizinde arama; kayıtları seçili dilde başlıklarla CSV olarak dışa aktarma (tüm veri veya o anki süzgece uyan kayıtlar).
- Bir sahâbînin gittiği yerleri haritada gösterme.

Mekke ve Medine, kayıt sayısının çokluğu nedeniyle istidrâk kapsamının dışında tutulmuştur; bu iki yer veri kümesinde merkez olarak da yer almaz.

### Nasıl kullanılır?

Kurulum gerekmez. `index.html` dosyasını bir tarayıcıda açmak yeterlidir. Dosya tek parçadır; veriler, harita zemini, çeviriler ve kod içine gömülüdür, internet bağlantısı gerekmez; yalnızca "Google Harita'da Aç" (*Open in Google Maps*) bağlantısı çevrimiçi bir harita açar ve seçili dile göre (`hl=tr` / `hl=en`) güncellenir.

Üst sağdaki **TR / EN** düğmesiyle arayüz dili değiştirilebilir. Doğrudan İngilizce açmak için adres sonuna `?lang=en` eklenebilir.

`sahabe_cografyasi.kml` dosyası, 247 merkezi Google Earth veya Google My Maps'te açmak için hazırlanmış KML dışa aktarımıdır. Merkez koordinatları ve sayılar `index.html` ile aynıdır; birini güncellerken ötekini de güncelleyin.

`istidrak_eklenen_kayitlar.md` dosyası, istidrâk kayıtlarının nasıl eklendiğini, hangi düzeltmelerin yapıldığını ve her aşamadaki kontrolleri adım adım gösteren çalışma günlüğüdür.

### Veri yapısı

Dosyada dört veri bloğu ve kod içinde yardımcı tablolar bulunur:

| Blok | İçerik |
|---|---|
| `RAW_DATA` | Akgün kayıtları: `[ad, yer, not, kaynak, bölge, ilişki türü]` |
| `istidrak-data` | İstidrâk kayıtları: `id`, `name`, `ar`, `place`, `region`, `category`, `note`, `sources`, `evidence` (Arapça ibare ve atıf), `shamela`, `verificationNote`, `existingInAkgun` |
| `arabic-data` | Sahâbî adlarının Arapça yazılışı (2.251 ad) |
| `land-data` | Haritanın kara zemini (TopoJSON); merkez koordinatları `CITY_COORDS` (247 merkez) içindedir |

Merkezlerin Arapça adları `CITY_AR`, Türkçe/İngilizce arama eşanlamlıları `CITY_ALIASES`, Türkçe ve İngilizce merkez açıklama notları `CITY_NOTES` ile `CITY_NOTES_EN`, arayüz ve taksonomi çevirileri ise `I18N`, `REGION_EN` ve `CATEGORY_EN` tablolarında tutulur.

İlişki türleri:

- **Akgün kayıtlarında:** Yerleşim / İkamet, Fetih / Gaza, Vefat / Şehadet, Ziyaret / Sefer, Nisbe / Sayılma, İdare / Görev, Türbe / Rivayet, Defin, Diğer ve Belirtilmemiş.
- **İstidrâk kayıtlarında:** Fetih / Gaza, Vefat / Şehadet, Yerleşim / İkamet, Nisbe / Sayılma, Hicret, Ziyaret / Sefer, İdare / Görev, Defin, Türbe / Rivayet, Diğer ve İstidrâk (yerin hangi ilişkiyle anıldığı kaynaktan belirlenemeyen kayıtlar).

Bölgeler on bir başlık altında toplanır: Arap Yarımadası, Kuzey Afrika, Şam, Irak, Anadolu, Akdeniz Adaları, Azerbaycan–Ermenistan, İran, Horasân ve Mâverâünnehr, Hindistan ve Sind, Çin.

### Kaynaklar ve yöntem

İstidrâk kayıtlarının büyük bölümü şu dört eserin yüklenen neşirlerinden çıkarılmıştır:

- İbn Hacer el-Askalânî, *el-İsâbe fî temyîzi’s-sahâbe*
- İbn Abdülber, *el-İstî‘âb fî ma‘rifeti’l-ashâb* (Türkî neşri)
- İbnü’l-Esîr, *Üsdü’l-gâbe fî ma‘rifeti’s-sahâbe* (Rifâî neşri)
- İbn Sa‘d, *et-Tabakâtü’l-kübrâ* (thk. Ali Muhammed Ömer, Mektebetü’l-Hancî, 1421/2001)

Akgün kayıtlarındaki *el-İstî‘âb* ve *et-Tabakâtü’l-kübrâ* atıfları da aynı neşirlere göredir.

Akgün'ün tezinde bu dört eserin dışında da kaynaklar kullanıldığı için, bu boşluğu kapatmak üzere Şâmile'den ayrıca başka eserler taranmıştır. Bunlardan kayıt alınan başlıca eserler şunlardır: Halîfe b. Hayyât (*et-Tabakât*, *et-Târîh*), el-Hatîb el-Bağdâdî (*Târîhu Bağdâd*), İbn Asâkir (*Târîhu Dımaşk*), İbn Hibbân (*Meşâhîru ulemâi’l-emsâr*), İbn Abdülhakem (*Fütûhu Mısr ve’l-Mağrib*), Belâzürî (*Fütûhu’l-büldân*, *Ensâbü’l-eşrâf*) ve Taberî (*Târîhu’r-rusül ve’l-mülûk*). Bunların yanında az sayıda kayıt; Ebû Nuaym, Yâkūt el-Hamevî, İbn Kesîr, ez-Zehebî, es-Süyûtî ve diğer bazı eserlerden alınmıştır. Bu eserlerden alınan kayıtların sayfa göstergesi Şâmile'deki neşre göredir.

Bir kaydın eklenebilmesi için kaynaktaki ibarenin, sahâbînin o yere gittiğini veya orada bulunduğunu göstermesi gerekir. Bunun istisnası, [aşağıda](#ek-tespitler-ve-teşekkür) açıklanan Anadolu kayıtlarıdır. *el-İsâbe*'de sahâbîlik bakımından 3. ve 4. kısımda anılan kişiler kapsama alınmamıştır. Akgün kayıtlarıyla çakışan istidrâk kayıtları, aynı kişi ve aynı yer için tekrar edilmemiş; yazım farkı olanlar Akgün'deki ad yazımıyla eşitlenmiştir. Tezdeki kayıtlara, *Fütûhu’l-büldân*’ın Şâmile’deki neşriyle (Dâr ve Mektebetü’l-Hilâl, 1988) karşılaştırılıp kitapta bulunmadığı görülen atıflar dışında dokunulmamıştır; sayfası farklı olanlar düzeltilmiştir. Bu atıflara dayanan kayıtlardan başka kaynaklarda doğrulananlar (ör. Taberî, İbnü’l-Esîr, Beğavî, Ebü’l-Arab) o kaynaklara atfedilerek ve gerektiğinde yer bilgisi düzeltilerek korunmuş, doğrulanamayanlar çıkarılmıştır. Ayrıca veri tabanındaki sahâbîlerin adları *Fütûhu’l-büldân* ve İbn Abdülhakem’in *Fütûhu Mısr ve’l-Mağrib*’inde (Mektebetü’s-Sekâfe, 1415) yer adlarıyla birlikte taranmış; kişinin o yere gittiği, orada savaştığı, görev yaptığı, yerleştiği veya öldüğü açıkça anlaşılan kayıtlar istidrâk katmanına eklenmiştir (`IST-FTH-` kodlu kayıtlar). “Denildi” (ويقال) kaydıyla gelen rivayetler, kişisi belirsiz eşleşmeler ve yalnızca mektup gönderme veya tayin etme bildiren ibareler alınmamıştır. Bu taramayla Aynu Şems, Cebele, Cerme, Nesâ, Şehrizor, Veddân (Fizan), Zâtü’s-Savârî ve Zevîle merkezleri eklenmiştir. Eski kayıtların bir kısmında "not" ve "kaynak kontrolü" alanları, kaydın kendi kategori, yer ve atfından türetilen kısa ifadelerle doldurulmuştur; bu ifadeler ek bir bilgi içermez.

Adlar TDV İslâm Ansiklopedisi imlâsına, kaynak gösterimleri İSNAD Atıf Sistemi'nin 2. edisyonuna göre düzenlenmiştir.

### Ek tespitler ve teşekkür

Dr. Abdülcelil Alpkıray’ın çalışmalarından kontrollü bir şekilde istifade edilmiştir; kendisine teşekkür ederiz. Bu yolla eklenen 84 kayıt `IST-AKP-` kodunu taşır.

- **Anadolu:** Tespitler imkân ölçüsünde kaynaklarla karşılaştırılmıştır. Tâbiîn neslinden olduğu sabit olan şahıslara dair olanlar ile isim, tarih veya yer bakımından hatalı olduğu anlaşılanlar alınmamıştır. Anadolu için daha geniş bir ölçü benimsenmiş, yalnız fetih anlatılarına veya yerel rivayete dayanan bilgiler de dayanağı belirtilerek kaydedilmiştir. Başka bir yerde vefat ettiği bilinen kimselerin Anadolu’da medfun olduğu kabul edilmemiştir. Arapça ibaresi bulunmayan üç kayıt bu gruptadır. Sahâbîliği tanınmayan iki şahsa ait “Türbe / Rivayet” kayıtları tekil sahâbî toplamına dâhil edilmez.
- **İran ve çevresi:** Her kayıt için kaynak ibaresi aranmıştır. İbaresi tespit edilemeyenler ile sahâbîliği sabit olmayan şahıslara dair olanlar alınmamıştır.

**Kaynakça**

- Alpkıray, Abdulcelil. “İran Coğrafyasındaki Sahâbe Hareketliliğinin Dijital Konumlandırması”. *Akademik Siyer Dergisi* 14 (Aralık 2026), 230-271.
- Alpkıray, Abdulcelil. “Türkiye Coğrafyasında Bulunan Sahâbîler”. *Harran İlahiyat Dergisi* 55 (Haziran 2026), 184-214. https://doi.org/10.30623/hij.1853514

### Yapay zekâ kullanımı

Bu çalışma yapay zekâ (Claude) ve Şâmile (el-Mektebetü’ş-Şâmile) destekli olarak hazırlanmıştır. Kayıtlar, yüklenen kaynak metinlerle karşılaştırılmıştır. Yine de her kaydın sayfa ve ibare bakımından, atıf yapmadan önce asıl kaynaktan kontrol edilmesi tavsiye edilir.

### Atıf

Akgün kayıtları için:

> Hüseyin Akgün, *Sahâbe Coğrafyası* (Yüksek Lisans Tezi, 1999; İstanbul: Gece Kitaplığı, 1. bs., 2015).

İstidrâk kayıtlarında ise doğrudan kaydın gösterdiği klasik kaynağa atıf yapılması önerilir.

### Lisans

Lisans belirtilmemiştir. Kullanım ve paylaşım koşullarını belirlemek eser sahibine aittir.

---

## English

A single-file, offline-capable digital historical atlas with a **Turkish / English (TR / EN)** interface showing the cities and regions associated with the Companions of the Prophet (Sahāba) alongside their classical citations.

The atlas is built upon the database of Prof. Dr. Hüseyin Akgün’s MA thesis *Sahâbe Coğrafyası* (1999; Gece Kitaplığı, 1st ed., January 2015). Originally prepared in FileMaker Pro in 1999, this dataset has been combined with supplemental records (*istidrāk*) compiled with the aid of al-Maktaba al-Shāmila and AI tools. Dr. Abdülcelil Alpkıray’s studies have also been consulted with verification.

### Contents

- [Features & Coverage](#features--coverage)
- [How to Use](#how-to-use)
- [Data Structure](#data-structure)
- [Sources & Methodology](#sources--methodology)
- [Additional Findings & Acknowledgments](#additional-findings--acknowledgments)
- [Use of AI](#use-of-ai)
- [Citation](#citation)
- [License](#license)

### Features & Coverage

- **Akgün records:** 1,774 Companion–place records from the thesis (1,147 unique Companions).
- **Istidrāk records:** 1,591 supplemental records absent from the thesis and identified in classical sources. All but three include the Arabic textual excerpt and page reference from the cited source. These records cover 1,176 Companions: 844 do not appear in Akgün’s database at all, and 332 are existing Companions to whom new locations have been added.
- **Combined totals:** 247 centers/cities, 3,365 records, and 1,991 unique Companions.
- **Turkish / English (TR / EN) language support:** Switch instantaneously between Turkish and English via the header toggle—translating the interface, regions, relationship types, center notes, statistical charts, methodology cards, profile dialog, and CSV export headers. Preferences persist in `localStorage` and can also be set via `?lang=en` or `?lang=tr`.
- Four interactive views: Geographical Atlas (map), Companions Directory, Statistics, and Methodology & Analysis. The map includes an overview, an Anatolia focus button, zoom/pan controls, and brief historical notes for key centers.
- Search centers in Turkish, English, or Arabic; filter the directory by region, center, relationship type, and source (All / Akgün only / Istidrāk only); search by Companion name, excerpt, or citation; and export either the full dataset or filtered results as CSV.
- Highlight all recorded destinations of a selected Companion directly on the map.

Mecca and Medina are excluded from the *istidrāk* scope due to the sheer volume of records and do not appear as centers in the dataset.

### How to Use

No installation is required—simply open `index.html` in any modern web browser. Everything (data, map basemap, translations, and code) is embedded in a single file and works offline; only the "Open in Google Maps" link opens an online map (automatically adapting `hl=en` / `hl=tr` to the active language).

Use the **TR / EN** toggle in the top-right header to switch languages, or append `?lang=en` to the URL to open directly in English.

`sahabe_cografyasi.kml` is a KML export of all 247 centers for Google Earth or Google My Maps. Its coordinates and counts match `index.html`; keep both files synchronized when updating either.

`istidrak_eklenen_kayitlar.md` documents step-by-step how the *istidrāk* records were added, what corrections were made, and how each stage was verified.

### Data Structure

The file contains four embedded data blocks and supporting lookup tables in JavaScript:

| Block | Contents |
|---|---|
| `RAW_DATA` | Akgün records: `[name, place, note, source, region, relationship type]` |
| `istidrak-data` | *Istidrāk* records: `id`, `name`, `ar`, `place`, `region`, `category`, `note`, `sources`, `evidence` (Arabic excerpt & citation), `shamela`, `verificationNote`, `existingInAkgun` |
| `arabic-data` | Arabic spellings of Companion names (2,251 entries) |
| `land-data` | Map land basemap (TopoJSON); center coordinates are stored in `CITY_COORDS` (247 centers) |

Arabic place names are stored in `CITY_AR`, Turkish/English search aliases in `CITY_ALIASES`, center notes in `CITY_NOTES` and `CITY_NOTES_EN`, and UI/taxonomy translations in `I18N`, `REGION_EN`, and `CATEGORY_EN`.

Relationship types:

- **Akgün records:** Settlement / Residence, Conquest / Campaign, Death / Martyrdom, Visit / Journey, Nisba / Attribution, Governance / Office, Shrine / Local Tradition, Burial, Other, and Unspecified.
- **Istidrāk records:** Conquest / Campaign, Death / Martyrdom, Settlement / Residence, Nisba / Attribution, Migration (Hijra), Visit / Journey, Governance / Office, Burial, Shrine / Local Tradition, Other, and Istidrāk (where the exact nature of the relation cannot be determined from the source).

Regions are grouped under eleven headings: Arabian Peninsula, North Africa, Greater Syria (al-Shām), Iraq, Anatolia, Mediterranean Islands, Azerbaijan–Armenia, Iran, Khorasan & Transoxiana, India & Sind, and China.

### Sources & Methodology

Most *istidrāk* records were extracted from loaded editions of four core biographical dictionaries:

- Ibn Ḥajar al-ʿAsqalānī, *al-Iṣāba fī tamyīz al-ṣaḥāba*
- Ibn ʿAbd al-Barr, *al-Istīʿāb fī maʿrifat al-aṣḥāb* (al-Turkī edition)
- Ibn al-Athīr, *Usd al-ghāba fī maʿrifat al-ṣaḥāba* (al-Rifāʿī edition)
- Ibn Saʿd, *al-Ṭabaqāt al-kubrā* (ed. ʿAlī Muḥammad ʿUmar, Maktabat al-Khānjī, 1421/2001)

Citations to *al-Istīʿāb* and *al-Ṭabaqāt al-kubrā* in Akgün’s records follow the same editions.

Because Akgün’s thesis also drew on additional works, supplementary searches were conducted in al-Maktaba al-Shāmila, primarily across Khalīfa b. Khayyāṭ (*al-Ṭabaqāt*, *al-Tārīkh*), al-Khaṭīb al-Baghdādī (*Tārīkh Baghdād*), Ibn ʿAsākir (*Tārīkh Dimashq*), Ibn Ḥibbān (*Mashāhīr ʿulamāʾ al-amṣār*), Ibn ʿAbd al-Ḥakam (*Futūḥ Miṣr wa-l-Maghrib*), al-Balādhurī (*Futūḥ al-buldān*, *Ansāb al-ashrāf*), and al-Ṭabarī (*Tārīkh al-rusul wa-l-mulūk*), with smaller numbers from Abū Nuʿaym, Yāqūt al-Ḥamawī, Ibn Kathīr, al-Dhahabī, al-Suyūṭī, and others (page numbers follow the Shāmila editions).

To be included, a textual excerpt must show that the Companion traveled to or was present in that locality (with the Anatolia exception explained [below](#additional-findings--acknowledgments)). Individuals listed in Sections 3 and 4 of *al-Iṣāba* are excluded. Overlapping *istidrāk* entries for the same person and place are not duplicated, and spelling variants are aligned with Akgün’s forms. Thesis records were left untouched except where *Futūḥ al-buldān* citations were checked against the Shāmila edition (Dār wa-Maktabat al-Hilāl, 1988): differing page numbers were corrected, citations confirmed in other classical sources (e.g., al-Ṭabarī, Ibn al-Athīr, al-Baghawī, Abū al-ʿArab) were re-attributed and retained, and unverifiable ones were removed. Companion names were also cross-searched against place names in *Futūḥ al-buldān* and *Futūḥ Miṣr wa-l-Maghrib* (Maktabat al-Thaqāfa, 1415), adding verified presence/campaign/office/settlement/death records under the `IST-FTH-` prefix (excluding *wa-yuqāl* reports, ambiguous matches, and mere correspondence/appointments) and adding eight centers: Aynu Şems, Cebele, Cerme, Nesâ, Şehrizor, Veddân (Fizan), Zâtü’s-Savârî, and Zevîle. In some earlier records, the "note" and "source verification" fields contain brief summaries derived from the record's own category, place, and citation without additional information.

Names follow the *TDV İslâm Ansiklopedisi* orthography, and citations follow ISNAD Citation Style (2nd edition).

### Additional Findings & Acknowledgments

Dr. Abdülcelil Alpkıray’s studies were consulted with verification; we extend our thanks to him. The 84 records added from this review carry the `IST-AKP-` prefix.

- **Anatolia:** Findings were cross-checked against classical sources wherever possible. Confirmed Successors (*tābiʿūn*) and entries with errors in name, date, or place were excluded. Following the broader scope adopted for Anatolia, reports resting solely on conquest narratives or local tradition were retained with their basis specified, while figures known to have died elsewhere were not treated as buried in Anatolia. Three entries without an Arabic excerpt belong to this group, and two “Shrine / Local Tradition” records for figures without recognized Companion status are excluded from the unique Companion total.
- **Iran and surroundings:** A classical textual excerpt was required for every record; entries lacking an identifiable excerpt or established Companion status were excluded.

**Bibliography**

- Alpkıray, Abdulcelil. “İran Coğrafyasındaki Sahâbe Hareketliliğinin Dijital Konumlandırması”. *Akademik Siyer Dergisi* 14 (December 2026), 230–271.
- Alpkıray, Abdulcelil. “Türkiye Coğrafyasında Bulunan Sahâbîler”. *Harran İlahiyat Dergisi* 55 (June 2026), 184–214. https://doi.org/10.30623/hij.1853514

### Use of AI

This project was prepared with the assistance of AI (Claude) and al-Maktaba al-Shāmila. Records were cross-checked against loaded primary texts; nevertheless, verifying page numbers and wording in the original sources before citing is recommended.

### Citation

For Akgün records:

> Hüseyin Akgün, *Sahâbe Coğrafyası* (MA Thesis, 1999; Istanbul: Gece Kitaplığı, 1st ed., 2015).

For *istidrāk* records, citing the classical source indicated in each entry directly is recommended.

### License

No license is specified. Terms of use and distribution remain with the author.

# BIL207 Sayısal Mantık Tasarımı - Grup 13 (Proje 13)

## Salon Aydınlatmasında Sahne Seçimi

Bu proje, İstanbul Kent Üniversitesi Bilgisayar Mühendisliği Bölümü **BIL207 Sayısal Mantık Tasarımı** dersi kapsamında hazırlanmıştır. Amaç, bir sergi salonundaki genel aydınlatma ile eser aydınlatmasını belirlenen kurallara göre yöneten bir kombinasyonel mantık devresi tasarlamaktır.

### Grup Üyeleri

* Yousif Alkhatib
* Abdulkadir Ahmed Eyyub
* Abdurrahman Ahmad

## 1. Problem Analizi ve Değişken Tanımları

Devre 4 adet 1-bitlik girişe ve 2 adet 1-bitlik çıkışa sahiptir. Çıkışlar yalnızca girişlerin o anki lojik değerlerine bağlıdır. İlgili durum gerçekleştiğinde değer 1, diğer durumda 0 kabul edilir.

### Giriş Değişkenleri

| Simge | Değişken Adı | Lojik 1 Durumu | Lojik 0 Durumu |
| :---: | :--- | :--- | :--- |
| Z | Ziyaretçi var | Salonda ziyaretçi var | Salonda ziyaretçi yok |
| G | Gün ışığı yetersiz | Gün ışığı yetersiz (karanlık) | Gün ışığı yeterli |
| T | Temizlik ekibi içeride | Temizlik yapılıyor | Temizlik ekibi dışarıda |
| M | Gösterim modu açık | Gösterim modu açık | Gösterim modu kapalı |

### Çıkış Değişkenleri ve Çalışma Koşulları

* **F1 (Genel ışığı yak):** Temizlik sırasında (T=1) gün ışığı yetersizse (G=1) veya salonda ziyaretçi yoksa (Z=0) yanar. Temizlik yapılmıyorsa (T=0) yalnızca ziyaretçi varken (Z=1), gün ışığı yetersiz (G=1) ve gösterim modu kapalı (M=0) olduğunda yanar.
* **F2 (Eser ışığını yak):** Ziyaretçi varken (Z=1) gösterim modu açıksa (M=1) veya gün ışığı yetersizse (G=1) yanar. Temizlik sırasında (T=1) her durumda kapalı kalır.

## 2. Doğruluk Tablosu

| Minterm | Z | G | T | M | F1 | F2 | Durum Açıklaması |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| m0 | 0 | 0 | 0 | 0 | **0** | **0** | Ziyaretçi ve temizlik yok |
| m1 | 0 | 0 | 0 | 1 | **0** | **0** | Ziyaretçi ve temizlik yok |
| m2 | 0 | 0 | 1 | 0 | **1** | **0** | Temizlik var, ziyaretçi yok -> Genel ışık açık |
| m3 | 0 | 0 | 1 | 1 | **1** | **0** | Temizlik var, ziyaretçi yok -> Genel ışık açık |
| m4 | 0 | 1 | 0 | 0 | **0** | **0** | Ziyaretçi ve temizlik yok |
| m5 | 0 | 1 | 0 | 1 | **0** | **0** | Ziyaretçi ve temizlik yok |
| m6 | 0 | 1 | 1 | 0 | **1** | **0** | Temizlik var, karanlık ve ziyaretçi yok -> Genel ışık açık |
| m7 | 0 | 1 | 1 | 1 | **1** | **0** | Temizlik var, karanlık ve ziyaretçi yok -> Genel ışık açık |
| m8 | 1 | 0 | 0 | 0 | **0** | **0** | Ziyaretçi var, gün ışığı yeterli, gösterim kapalı |
| m9 | 1 | 0 | 0 | 1 | **0** | **1** | Ziyaretçi var, gösterim açık, temizlik yok -> Eser ışığı açık |
| m10 | 1 | 0 | 1 | 0 | **0** | **0** | Temizlik var, ziyaretçi var, gün ışığı yeterli |
| m11 | 1 | 0 | 1 | 1 | **0** | **0** | Temizlik var, ziyaretçi var, gün ışığı yeterli |
| m12 | 1 | 1 | 0 | 0 | **1** | **1** | Ziyaretçi var, karanlık, temizlik ve gösterim kapalı -> İkisi de açık |
| m13 | 1 | 1 | 0 | 1 | **0** | **1** | Ziyaretçi var, karanlık, gösterim açık, temizlik yok -> Eser ışığı açık |
| m14 | 1 | 1 | 1 | 0 | **1** | **0** | Temizlik var ve gün ışığı yetersiz -> Genel ışık açık |
| m15 | 1 | 1 | 1 | 1 | **1** | **0** | Temizlik var ve gün ışığı yetersiz -> Genel ışık açık |

## 3. Boolean Denklemleri ve Karnaugh Haritası Sadeleştirmesi

### 3.1. Genel Işık Çıkışı (F1)

Doğruluk tablosunda `F1 = 1` olan satırlar:

$$
F_1(Z, G, T, M) = \sum m(2, 3, 6, 7, 12, 14, 15)
$$

Kanonik SOP denklemi:

$$
F_1 = Z'G'TM' + Z'G'TM + Z'GTM' + Z'GTM + ZGT'M' + ZGTM' + ZGTM
$$

**Karnaugh Haritası (`ZG \ TM`):**

| ZG \\ TM | 00 (`T'M'`) | 01 (`T'M`) | 11 (`TM`) | 10 (`TM'`) |
| :---: | :---: | :---: | :---: | :---: |
| **00 (`Z'G'`)** | 0 | 0 | **1** (m3) | **1** (m2) |
| **01 (`Z'G`)** | 0 | 0 | **1** (m7) | **1** (m6) |
| **11 (`ZG`)** | **1** (m12) | 0 | **1** (m15) | **1** (m14) |
| **10 (`ZG'`)** | 0 | 0 | 0 | 0 |

Gruplandırmalar:

1. Dörtlü grup (`m2, m3, m6, m7`): $Z'T$
2. Dörtlü grup (`m6, m7, m14, m15`): $GT$
3. İkili grup (`m12, m14`): $ZGM'$ (00 ve 10 sütunları kenardan komşudur)

Sadeleştirilmiş denklem:

$$
F_1 = Z'T + GT + ZGM'
$$

### 3.2. Eser Işığı Çıkışı (F2)

Doğruluk tablosunda `F2 = 1` olan satırlar:

$$
F_2(Z, G, T, M) = \sum m(9, 12, 13)
$$

Kanonik SOP denklemi:

$$
F_2 = ZG'T'M + ZGT'M' + ZGT'M
$$

**Karnaugh Haritası (`ZG \ TM`):**

| ZG \\ TM | 00 (`T'M'`) | 01 (`T'M`) | 11 (`TM`) | 10 (`TM'`) |
| :---: | :---: | :---: | :---: | :---: |
| **00 (`Z'G'`)** | 0 | 0 | 0 | 0 |
| **01 (`Z'G`)** | 0 | 0 | 0 | 0 |
| **11 (`ZG`)** | **1** (m12) | **1** (m13) | 0 | 0 |
| **10 (`ZG'`)** | 0 | **1** (m9) | 0 | 0 |

Gruplandırmalar:

1. İkili grup (`m12, m13`): $ZGT'$
2. İkili grup (`m9, m13`): $ZT'M$

Sadeleştirilmiş denklem:

$$
F_2 = ZGT' + ZT'M = ZT'(G + M)
$$

## 4. CircuitVerse Devre Tasarımı

* **CircuitVerse Proje Bağlantısı:** [S.M.T PROJE - Proje 13](https://www.google.com/search?q=https%3A%2F%2Fcircuitverse.org%2Fusers%2F501209%2Fprojects%2Fs-m-t-proje-proje-13-61631c25-b6d5-4443-90ea-2520ba271312)

### Devre Şeması

Devre; 4 giriş (`Z, G, T, M`), 2 çıkış (`F1, F2`) ve toplam 10 mantık kapısından oluşmaktadır:

| Kapı Türü | Adet | Kullanım |
| :--- | :---: | :--- |
| NOT | 3 | `Z'`, `T'`, `M'` |
| AND (2 girişli) | 4 | `Z'·T`, `G·T`, `Z·G`, `(Z·G)·M'` |
| AND (3 girişli) | 1 | `Z · T' · (G + M)` (`F2` çıkışı) |
| OR (2 girişli) | 1 | `G + M` |
| OR (3 girişli) | 1 | `Z'T + GT + ZGM'` (`F1` çıkışı) |
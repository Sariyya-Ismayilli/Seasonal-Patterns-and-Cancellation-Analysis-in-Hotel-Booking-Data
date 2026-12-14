# Seasonal Patterns and Cancellation Analysis in Hotel Booking Data

## 1\. Data Overview

* **Dataset:** `hotel\_bookings.csv`
* **Ölçü:** 119390 sətir, 32 sütun
* **İstifadə olunan kitabxanalar:** `pandas`, `matplotlib`, `seaborn`
* **Məqsəd:** pivot cədvəllər və zaman üzrə qruplaşdırma ilə otel rezervasiya tələbatını (aylar və otel tipləri üzrə) təhlil etmək və ləğvetmənin səbəblərini araşdırmaq.

## 2\. Methodology

### 2.1 Data Inspection and Preparation

* `shape`, `head()` və `columns` ilə data ilkin yoxlanıldı.
* `dtypes` ilə sütunların data tipləri yoxlanıldı.
* `isnull().sum()` ilə boş dəyərlər yoxlanıldı. Boşluqlar **`agent`**, **`company`** və **`country`** sütunlarında tapıldı.
* Boşluqlar belə dolduruldu:

  * `agent` → `0`
  * `company` → `0`
  * `country` → `"Unknown"`
* Doldurmadan sonra data yenidən yoxlanıldı, boş dəyər qalmadı.

### 2.2 `arrival\_date` sütununun yaradılması

* Ay adlarını rəqəmə çevirmək üçün lüğət (dictionary) yaradıldı və `map()` funksiyası ilə `arrival\_date\_month` sütunu rəqəmlərə çevrildi.
* `arrival\_date\_year`, ay rəqəmi və `arrival\_date\_day\_of\_month` sütunları əvvəlcə mətn kimi `+` ilə birləşdirildi.
* Alınan mətn `pd.to\_datetime()` ilə tarix tipinə çevrilərək `arrival\_date` sütunu yaradıldı.

### 2.3 Ay × otel pivot cədvəli

* Sətirlərdə aylar, sütunlarda otel tipləri olan pivot cədvəl quruldu. Dəyər olaraq rezervasiya sayı götürüldü (ləğv olunanlar da daxil, çünki bu tələbat analizidir).
* Cədvəl əsasında heatmap çəkildi.

|Göstərici|City Hotel|Resort Hotel|
|-|-|-|
|Ən yüksək tələbat (avqust, 8-ci ay)|8983|4894|
|Ən aşağı tələbat (yanvar, 1-ci ay)|3736|2193|

### 2.4 Aylıq ləğvetmə nisbəti (otelə görə)

* Hər otel və ay üzrə bütün rezervasiyaların sayı və ləğv olunanların sayı (`is\_canceled == 1`) hesablandı.
* Ləğv olunanlar ümumi sayına bölünüb 100-ə vurularaq ləğvetmə faizi tapıldı.
* Nəticə pivot cədvələ çevrilib line chart ilə göstərildi.

|Otel|Ən yüksək ləğvetmə ayı|Faiz|
|-|-|-|
|City Hotel|Aprel (4-cü ay)|46.32%|
|Resort Hotel|Avqust (8-ci ay)|33.45%|

City Hotel-in ləğvetmə faizi bütün aylarda Resort Hotel-dən yüksəkdir.

### 2.5 `lead\_time` müqayisəsi

* `is\_canceled` üzrə qruplaşdırılıb `lead\_time`-ın ortalaması tapıldı.

|Status|Orta `lead\_time` (gün)|
|-|-|
|Ləğv olunmayan|79.98|
|Ləğv olunan|144.85|

### 2.6 Top 10 ölkə

* groupby ilə rezervasiya sayına görə ən çox rezervasiya edən 10 ölkə tapıldı.
* `isin()` ilə yalnız bu ölkələrin sətirləri süzüldü.
* Hər ölkə üçün ləğv olunanların sayı ümumi sayına bölünərək ləğvetmə faizi hesablandı.

Ən yüksək ləğvetmə faizləri:

|Ölkə|Ləğvetmə %|
|-|-|
|PRT|56.64|
|BRA|37.32|
|ITA|35.40|

### 2.7 Market segment təhlili

Rezervasiya sayına görə ən böyük segmentlər:

|Segment|Rezervasiya sayı|
|-|-|
|Online TA|56477|
|Offline TA/TO|24219|
|Groups|19811|

Segmentlər üzrə ləğvetmə faizi:

|Segment|Ləğvetmə %|
|-|-|
|Complementary|13.06|
|Direct|15.34|
|Corporate|18.73|
|Aviation|21.94|
|Offline TA/TO|34.32|
|Online TA|36.72|
|Groups|61.06|

## 3\. Visualizations

1. **Heatmap:** ay × otel tipi üzrə rezervasiya sayı.
2. **Line chart:** hər otel üçün aylıq ləğvetmə nisbəti.
3. **Bar chart:** top 10 ölkənin ləğvetmə nisbəti.
4. **Pie chart:** market segmentlər üzrə rezervasiya payı.

## 4\. Bonus Features

* **Bonus 2:** hər market segmenti üçün ləğvetmə faizi hesablandı və ən aşağı nisbətli segment tapıldı: **Complementary (13.06%)**. Kommersiya segmentləri arasında ən aşağısı **Direct**-dir (15.34%).

## 5\. Business Insights for Hotel Revenue Management

1. **Aylara görə tələbat.** Hər iki otel üçün ən çox sifariş avqustda olub (City Hotel 8983, Resort Hotel 4894), ən az yanvarda. Yay aylarında qiymətləri qaldırmaq, yanvar kimi aşağı tələbatlı aylarda isə endirim və xüsusi təkliflər etmək olar.
2. **Ləğvetmə faizi.** City Hotel-də ən çox ləğv aprel ayında (46.32%), Resort Hotel-də avqustda (33.45%) olub. Resort Hotel-də avqust həm ən dolu, həm ən çox ləğv olunan aydır. Bu aylarda depozit  təklif etmək, City Hotel-də isə ümumi ləğvetmə yüksək olduğu üçün overbooking düşünmək olar.
3. **Lead time.** Ləğv olunan sifarişlər orta hesabla gəlişdən 144.85 gün əvvəl edilib, ləğv olunmayanlar 79.98 gün əvvəl. Uzun öncədən edilən sifarişlərə depozit qoymaq, gəlişə yaxın edilənlərə isə çevik şərtlər vermək olar.
4. **Market segment.** Groups segmentində ləğvetmə ən yüksəkdir (61.06%), Direct (15.34%) və Corporate (18.73%) isə ən etibarlıdır. Groups üçün sərt depozit və ləğv şərtləri qoymaq,Direct və Corporate az ləğv olunur, ona görə onları artırmaq üçün otelin öz saytında endirim vermək və şirkətlərlə müqavilə bağlamaq olar.



## 6\. Conclusion

Analiz göstərdi ki, tələbat mövsümidir və hər iki otel üçün avqustda zirvəyə çatır. Ləğvetmə isə otelə, aya, rezervasiyanın nə qədər əvvəl edilməsinə (`lead\_time`), ölkəyə (xüsusilə PRT, 56.64%) və market segmentə (xüsusilə Groups, 61.06%) görə xeyli fərqlənir. Buna görə otel qiymətləndirməni mövsümə uyğunlaşdırmalı, depozit və overbooking siyasətini isə yüksək riskli otel, ay, segment və uzun `lead\_time` rezervasiyalar üçün sərtləşdirməlidir.


# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Emre Gider
* **Öğrenci Numarası:** 230411332
* **Seçilen Senaryo:** Senaryo A (ATM Para Çekme)

## 1. Problem Tanımı ve Süreç

Bu algoritma, bir ATM'den para çekme sürecini modeller. Kullanıcı kartını takar ve PIN kodunu girer; PIN en fazla 3 kez denenebilir, üçüncü yanlış denemede kart bloke edilir. PIN doğruysa kullanıcıdan çekilecek tutar alınır, bakiye yeterliyse para verilip bakiyeden düşülür, yetersizse "Yetersiz bakiye" uyarısı verilir ve kart iade edilir.

* **Girdiler:** Kart, PIN kodu, çekilecek tutar
* **Çıktılar:** Para teslimi ya da "Yetersiz bakiye" / "Kart bloke edildi" mesajı

## 2. Sözde Kod (Pseudocode)

```text
BAŞLA
  GİRDİ: Kart; deneme = 0
  TEKRARLA: PIN al, deneme = deneme + 1 (PIN doğru OLANA ya da deneme = 3 OLANA KADAR)
  EĞER (PIN yanlış) İSE: "Kart bloke edildi" yazdır ve BİTİR
  GİRDİ: Çekilecek tutar
  EĞER (tutar <= bakiye) İSE:
    bakiye = bakiye - tutar, parayı ver
  DEĞİLSE: "Yetersiz bakiye" yazdır
  Kartı iade et
BİTİR
```

## 3. Akış Şeması (Flowchart)

![ATM Para Çekme Akış Şeması](assets/flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

* **Akış Şeması Aracı:** Graphviz
* **Kısa Değerlendirme:** En çok PIN için 3 deneme hakkını akış şemasında döngü olarak göstermekte zorlandım. Deneme sayacını artırıp tekrar PIN girişine dönen ok ile bu döngüyü kurdum.

## 5. Depo Bağlantısı

https://github.com/EmreGider/yzm101-odev

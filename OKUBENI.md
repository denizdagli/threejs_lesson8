# Ders 8: Oyunu Bitirmek (Oyun Durumu)

## Bu derste yeni olan tek sey: OYUN DURUMU
Oyun her an 3 durumdan birinde:

    let durum = "oynaniyor";    // "oynaniyor", "kazandi" veya "kaybetti"

- "oynaniyor"  -> araba surulur, paralar toplanir, sure akar
- "kazandi"    -> tum paralar toplandi, ekranda KAZANDIN yazar
- "kaybetti"   -> sure bitti, ekranda SURE BITTI yazar

Oyun bitince araba durur ve R tusuyla yeniden baslanir.
Karar hep tek yerden verilir: if (durum === "oynaniyor") { ... }

Diger her sey (surus, turbo, agaclar, paralar) onceki derslerden.
Sure icin: kalan = SURE - (gecen sure)  (Ders 4'teki t kullaniliyor)

## Dosyalar
- baslangic.html : BURADAN BASLA. Gorevleri sirayla yap.
- index.html     : Tam oyun. Takilirsan bak.
- three.min.js   : Silme, tasima.
- ogretmen/      : Odev cozumleri (ogretmene ozel).

## Gorevler
1. Oyun durumu degiskenleri (durum, SURE, baslangic, ekran)
2. Kalan sureyi hesapla ve ekrana yaz
3. Hareket ve para toplamayi sadece "oynaniyor" iken calistir (if)
4. Kazandin mi, kaybettin mi? (if / else if)
5. R tusuyla yeniden basla (else)
6. (bonus) Sureyi kisalt
7. (bonus) Kazandin yazisina kalan sureyi ekle

## Konsol deneyi
Oyunu ac, F12 > Console'a su satiri yaz:

    durum

"oynaniyor" yazar. Simdi tum paralari topla ya da sureyi bekle, sonra tekrar yaz: durum degisti!
Sureyi beklemeden denemek icin:  baslangic = -1000   (sure aninda biter)

## Bozma oyunu
- SURE = 40 -> 5 (cok kisa sure; kazanmak imkansiz)
- durum === "oynaniyor" -> durum === "kazandi" (oyun hic baslamaz, neden?)
- yenidenBaslat icinde baslangic satirini sil: R'ye basinca sure bitmis kalir, hemen tekrar kaybedersin
- yenidenBaslat icinde para.visible = true satirini sil: paralar geri gelmez, hemen kazanirsin
- tus["r"] -> tus["q"]: yeniden baslatma Q ile olur

## Odev
- Kolay: Kazandin yazisinda kalan sureyi goster (ogretmen/kalan_sure_cozum.html)
- Orta: Her para +5 saniye eklesin (ogretmen/sure_bonus_cozum.html)
- Zor: Rekor: en kisa kazanma suresini tut ve goster (ogretmen/rekor_cozum.html)

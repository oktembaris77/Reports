# PROD.01B G.4–G.7 — native ortak yerleşim

Kaynak commit `65bc86efbff7f57b9c69ee5d84016938e2703ee4`.

## Sonuç

- İlgili regresyon 133/133 PASS, 21 dosya.
- Gerçek Blender kabulü 10/10 PASS. Sekiz üretim ve iki beklenen ret senaryosu.
- Ana salon örneği 2 sofa, 1 berjer, 1 sehpa, 1 TV, 3 depolama. Fizik, TV görüşü ve kalite PASS, puan 96,68.
- Bitkili salon örneği 1 sofa, 2 berjer, 1 sehpa, 1 TV, 1 depolama, 2 bitki. Fizik ve kalite PASS, puan 96,66.
- Karma salon-ofis örneğinde fizik ve kalite PASS. Ortak arama puanı 99,07'den 99,81'e yükseltti.
- Yemek, mutfak, banyo, yatak odası ve sofa–berjer–sehpa ilişki zinciri geçti. Çelişkili ilişki ve aşırı yastık talebi beklendiği gibi reddedildi.

## Kapsam

G.4 native referans odalarda zorunlu adetleri üretime bağlar. G.5 mevcut geometri ve destek kurallarıyla aday üretir. G.6 ortak geri izleme yordamını kullanır. G.7 salonun hareketli nesnelerini, bağlı parçaları ve karma ofis grubunu birlikte değerlendirir. Geçersiz adaylar fiziksel doğrulamalardan geçmeden kabul edilmez. Geçerli başlangıç düzeninde her kalite ölçüsü korunur veya iyileşir.

Arama sınırlıdır. Bir aramanın bütçesini tüketmesi fiziksel imkânsızlık kanıtı değildir. Her seed için çözüm garantisi verilmez. Diğer oda türlerine ve kategorilere ortak optimizasyonun genişletilmesi HF3.8A kapsamında kalır. Tam 1595 testlik koleksiyon bu koşuda çalıştırılmadı. Docker başlatılmadı.

Seçili SVG gerçek Blender layout.json dönüşümlerinin sınır kutusu izdüşümüdür.

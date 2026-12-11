<img src="assets/logo.png" width="88" height="88" alt="Olta Vadisi logosu">

# Olta Vadisi

Olta Vadisi, tarayıcıda oynanan üç boyutlu bir balıkçılık oyunudur. Çamlı Göl’ün iskelesinden oltanı atabilir veya kovanı alıp Sazlık Kıyı, Çağlayan ve Taşlı Dönemeç’e gidebilirsin. Vadide günün saati ve seçtiğin su, karşına çıkabilecek balık türlerini etkiler.

![Çamlı Göl iskelesinde balık tutan karakter](assets/iskele.webp)

## Yerelde çalıştırma

Proje HTML, CSS, JavaScript ve Three.js kullanır. Three.js depoya dahildir. Proje klasöründe Python 3 ile bir yerel sunucu başlatabilirsin.

```sh
python -m http.server 8000
```

[Tarayıcıda ana sayfayı aç](http://localhost:8000/) ve **Hemen oyna** düğmesine bas. Oyun ekranının sol üstündeki **Ana sayfaya dön** bağlantısı tanıtım sitesine geri götürür.

## Nasıl oynanır?

1. **Avlanmaya Başla** düğmesiyle bir av noktası seç. Balıkçı başka bir noktaya gidecekse kovasını alıp yürür.
2. Güç çubuğunu izle ve istediğin mesafeye göre **Oltayı At** düğmesine bas.
3. Şamandıra battığında **İğnele** düğmesine dokun. Balığı çekmek için sarma düğmesini basılı tut. Gerginlik yükseldiğinde bırak, gösterge yeşile dönünce yeniden sar.
4. Yakaladığın balıkları koleksiyonda incele. Kazandığın parayla mağazadan yeni oltalar alabilirsin.

Kamera açısını değiştirmek için oyun alanını sürükle. Koleksiyon, bakiye ve satın alınan oltalar tarayıcının yerel depolamasına kaydedilir.

## Dosyalar

| Dosya | İçerik |
| --- | --- |
| [index.html](index.html) | Tanıtım sayfası, oynanış rehberi ve av noktaları |
| [game.html](game.html) | Üç boyutlu sahne, av mekanikleri ve oyun arayüzü |
| [site.css](site.css) | Tanıtım sitesinin masaüstü ve mobil görünümü |
| [assets/](assets/) | Logo, oyun görüntüleri ve [Three.js lisansı](assets/three/LICENSE) |
| [favicon.ico](favicon.ico) | Site ve oyun için sekme simgesi |

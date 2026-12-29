# FreeCAD

Açık kaynaklı parametrik 3D CAD programı. Sunucuda çalışır, tarayıcıdan kullanılır.

## Varsayılanlar

- Dahili port: `3001` (HTTPS)
- Host portu: app portu (varsayılan `8395`)
- Program ayarları: `/config` (`APP_DATA_DIR/data/config`)
- Parçalar: `/config/Parcalar` (formdaki **Parça klasörü**, boşsa `APP_DATA_DIR/data/parcalar`)
- Kaynak sınırı: 6 iş parçacığı, 4 GB bellek

## Kullanım

- Adres `https://` ile açılmalı, `http://` çalışmaz.
- Sertifikayı konteyner kendisi üretir, bu yüzden tarayıcı ilk girişte uyarı verir.
- Çalışmalarını `/config/Parcalar` altına kaydet. `/config` dışına kaydedilen dosyalar güncellemede silinir.
- Parça klasörü önceden var olmalı ve `1000` numaralı kullanıcıya ait olmalı. Sonradan değiştirirsen eski dosyalar kendiliğinden taşınmaz.
- FreeCAD içinden Quit deme, program kapanır ve ekran boş kalır. Olursa uygulamayı Runtipi panelinden Restart et.
- İşin bitince sekmeyi kapat, bağlıyken boşta da işlemci harcar.

## Güvenlik

Arayüze giren kişi konteyner içinde root olabilir. İnternete açma, yalnızca yerel ağdan veya Tailscale üzerinden kullan. Uygulama bu yüzden `exposable: false` olarak ayarlı.

## Ekran kartı

`AUTO_GPU=false`: görüntüyü işlemci çizer. Intel HD 3000 ile yapılan ölçümde ekran kartı daha yavaş kaldı (39 yerine 4 kare/sn).

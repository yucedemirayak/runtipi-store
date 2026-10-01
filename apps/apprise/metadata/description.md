# Apprise

Apprise API, tek bir HTTP ucundan 90'dan fazla bildirim servisine mesaj gonderen bir ag gecidi (notification gateway). Uygulamalar her servis icin ayri entegrasyon yazmak yerine Apprise URL semalarini kullanir.

## Varsayilanlar

- Dahili port: `8000`
- Host portu: app portu (varsayilan `8266`)
- Yapilandirma dizini: `/config` (`APP_DATA_DIR/data/config`)
- Stateful mode env: `APPRISE_STATEFUL_MODE` (varsayilan `simple`)

## Diger runtipi uygulamalarindan erisim

Ayni `tipi_main_network` uzerinde oldugu icin servis adiyla erisilir:

- Stateless bildirim ucu: `http://apprise:8000/notify`
- Durum ucu: `http://apprise:8000/status`

## Speedtest Tracker entegrasyonu

Settings -> Notifications -> Apprise sekmesinde:

- `Apprise Server URL`: `http://apprise:8000/notify` (URL `/notify` ile bitmek zorunda)
- `Service URL`: Apprise sema formatinda, ornek `tgram://<bot_token>/<chat_id>`

## Sik kullanilan Apprise URL semalari

| Servis | URL formati |
| --- | --- |
| Telegram | `tgram://<bot_token>/<chat_id>` |
| Discord | `discord://<webhook_id>/<webhook_token>` |
| ntfy | `ntfy://<host>/<topic>` |
| Gotify | `gotify://<host>/<token>` |
| Slack | `slack://<TokenA>/<TokenB>/<TokenC>` |
| Pushover | `pover://<user_key>@<app_token>` |
| E-posta | `mailto://<kullanici>:<sifre>@<sunucu>` |

Tam liste: https://github.com/caronc/apprise/wiki

## Notlar

- Stateless `/notify` ucu icin kalici yapilandirmaya gerek yoktur; gonderilecek servis URL'leri istegin govdesinde gelir.
- Apprise arayuzunde kayitli yapilandirma tutmak istersen `APPRISE_STATEFUL_MODE` degerini `simple` veya `hash` birak, istemiyorsan `disabled` yap.

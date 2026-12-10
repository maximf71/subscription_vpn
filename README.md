# VPN subscription mirror

Подписка для Happ / v2rayN / Streisand / v2rayNG / Hiddify.

Сервер `199.246.127.152` (Нидерланды, Limburg). В подписке одна нода:

| Нода | Протокол | Транспорт |
|---|---|---|
| 🇳🇱 Нидерланды (VLESS) | VLESS + XTLS-Vision | TCP 443, REALITY (Xray v26.10.31) |

Прежний сервер `185.234.22.156` больше не используется — адрес сменился.
Hysteria 2 на новом сервере пока не развёрнута.

## REALITY

Свой сертификат не нужен: сервер заимствует настоящий сертификат
`www.samsung.com`, а посторонним клиентам отдаёт реальный сайт Samsung,
поэтому активное зондирование не отличает сервер от обычного сайта.

> **Фингерпринт `fp=firefox`, не `chrome`.** Отпечатки Chromium (`chrome`, `edge`)
> в ядре Xray 26.10.31, которое использует Happ, не проходят: сервер пишет
> `failed to read client hello`, соединение висит. Проверено перебором:
> `firefox`, `safari`, `randomized` работают, `chrome` и `edge` — нет.
> Версия Xray на сервере совпадает с ядром Happ (26.10.31).

Адрес сервера в ссылке — **IP**, домен используется только как SNI,
поэтому подключение не зависит от DNS.

## Ссылка для клиента

```
https://raw.githubusercontent.com/maximf71/subscription_vpn/main/sub.txt#Мой-VPS
```

В Happ: **+ → Add subscription** → вставить ссылку выше → Update.
Если подписка уже добавлена — нажать **Update** и переподключиться.

## Устаревшие файлы

`install-hysteria2-jp.sh` и `.github/workflows/setup-hysteria2.yml` относятся
к старой ноде в Японии и больше не используются.

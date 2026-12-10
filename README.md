# VPN subscription mirror

Подписка для Happ / v2rayN / Streisand / v2rayNG / Hiddify.

Сейчас в подписке **Hysteria 2 v2.14.0** — сервер `185.234.22.156` (Нью-Йорк):
- 🇺🇸 США (NY) — UDP 443
- 🇺🇸 США (NY, hop) — UDP 40000-49999 (port hopping)

Обфускация `salamander`, TLS self-signed (`insecure=1`, SNI `www.bing.com`).

## Ссылка для клиента

```
https://raw.githubusercontent.com/maximf71/subscription_vpn/main/sub.txt#Мой-VPS
```

В Happ: **+ → Add subscription** → вставить ссылку выше → Update.

## Устаревшие файлы

Ноды Германии и Японии из подписки удалены. `install-hysteria2-jp.sh` и
`.github/workflows/setup-hysteria2.yml` относятся к старой ноде в Японии
и больше не используются.

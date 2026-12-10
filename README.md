# VPN subscription mirror

Подписка для Happ / v2rayN / Streisand / v2rayNG / Hiddify.

Сейчас в подписке **Hysteria 2 v2.14.0** — сервер `185.234.22.156` (Нью-Йорк):
- 🇺🇸 США (NY) — UDP 443
- 🇺🇸 США (NY, hop) — UDP 40000-49999 (port hopping)
- 🇺🇸 США (NY, IP) — UDP 443, подключение по IP (если DNS недоступен)

Обфускация `salamander`. TLS — **валидный сертификат Let's Encrypt** для
`185.234.22.156.nip.io` (SNI), автопродление через certbot. Параметр `insecure`
не нужен: сертификат проверяется обычной цепочкой доверия.

> Self-signed сертификат заменён на Let's Encrypt, потому что Happ не принимает
> самоподписанные сертификаты (флаг `insecure=1` он игнорирует) — TLS-соединение
> обрывалось сразу после обфускации.

## Ссылка для клиента

```
https://raw.githubusercontent.com/maximf71/subscription_vpn/main/sub.txt#Мой-VPS
```

В Happ: **+ → Add subscription** → вставить ссылку выше → Update.
Если подписка уже добавлена — просто нажать **Update**, затем переподключиться.

## Устаревшие файлы

Ноды Германии и Японии из подписки удалены. `install-hysteria2-jp.sh` и
`.github/workflows/setup-hysteria2.yml` относятся к старой ноде в Японии
и больше не используются.

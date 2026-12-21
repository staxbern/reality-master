# Reality-Мастер: генератор конфигов VLESS Reality (Xray)

**Открыть онлайн: [staxbern.github.io/reality-master](https://staxbern.github.io/reality-master/)**

Бесплатный генератор конфигов **VLESS Reality** для Xray: ключи X25519, UUID, shortId, серверный JSON, скрипт `install.sh`, клиентская ссылка `vless://`, QR-код и outbound для sing-box. Один HTML-файл, без бэкенда и регистрации: всё считается в браузере.

> **Реклама.** Не хотите настраивать сервер вручную? Попробуйте **[Trust VPN](https://t.me/trust_vpn_robot?start=seo)**: 40+ серверов в 9 странах, протоколы VLESS Reality и Hysteria2, **3 дня бесплатно**.

## Что умеет

- генерирует ключи X25519 (base64url), UUID v4 и shortId;
- собирает JSON-конфиг Xray и `install.sh` для Ubuntu/Debian: официальный установщик Xray, BBR, автозапуск;
- выдаёт ссылку `vless://` с параметрами Reality и QR-код для импорта с телефона;
- показывает готовый outbound для sing-box и Hiddify;
- подсказывает, как подключить Android, Windows, iOS и macOS.

## Гайды

- [Как настроить VLESS Reality на VPS за 5 минут](https://staxbern.github.io/reality-master/kak-nastroit-vless-reality-na-vps.html)
- [VLESS Reality на Android](https://staxbern.github.io/reality-master/vless-reality-android.html)
- [VLESS Reality на Windows](https://staxbern.github.io/reality-master/vless-reality-windows.html)
- [VLESS Reality на iPhone](https://staxbern.github.io/reality-master/vless-reality-ios.html)
- [Белые списки и VLESS Reality](https://staxbern.github.io/reality-master/belye-spiski-vless-reality.html)
- [VLESS Reality или AmneziaWG](https://staxbern.github.io/reality-master/vless-reality-ili-amneziawg.html)
- [sing-box и Hiddify](https://staxbern.github.io/reality-master/sing-box-vless-reality.html)
- [Все гайды](https://staxbern.github.io/reality-master/guides.html)

## Другие проекты

- [Все проекты](https://staxbern.github.io/tools/): хаб всех инструментов.

- [WG-Мастер](https://staxbern.github.io/wg-master/): генератор конфигов AmneziaWG и WireGuard и 18 гайдов.
- [mt-proxy.world](https://mt-proxy.world/): бесплатные MTProto-прокси для Telegram.
- [Trust VPN](https://t.me/trust_vpn_robot?start=seo): готовый VPN без настройки.
- [VPN-Панель](https://staxbern.github.io/vpn-panel/): веб-управление AmneziaWG / WireGuard сервером.
- [Hysteria2-Мастер](https://staxbern.github.io/hysteria2-master/): генератор конфигов Hysteria2.
- [DPI-Тест](https://staxbern.github.io/dpi-test/): проверка доступности сервисов.
- [IP-Доктор](https://staxbern.github.io/ip-doctor/): проверка IP и утечек WebRTC.
- [Пароль-Мастер](https://staxbern.github.io/password-master/): генератор паролей.
- [Trust VPN Гид](https://staxbern.github.io/trust-vpn-guide/): статьи о белых списках.

## Сборка

```bash
python3 sitegen/build.py
```

- `src/app.html`: исходник генератора;
- `sitegen/build.py`: тексты гайдов и генератор статических страниц (JSON-LD, sitemap, robots, llms.txt);
- `dist/`: готовый сайт для GitHub Pages (библиотеки TweetNaCl и qrcode-generator встроены).

## Ограничения

- Нужен VPS с публичным IPv4 и свободным портом 443 (TCP).
- Генератор настраивает только ваш собственный сервер.
- В сетях с белыми списками многое зависит от конкретного провайдера: VLESS Reality обычно устойчивее других протоколов, но 100% гарантии нет.

## Лицензия

MIT. Встроенные библиотеки: TweetNaCl (public domain), qrcode-generator (MIT, Kazuhiko Arase).

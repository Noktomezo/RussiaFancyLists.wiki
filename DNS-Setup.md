# 🌐 Настройка DNS over HTTPS (DoH)

В рамках проекта **RussiaFancyLists** поддерживается защищенный резолвер на базе **Cloudflare Zero Trust Gateway**, который автоматически синхронизируется со списками `smart.hosts` каждые 3 часа.

```text
https://ys39tfku2v.cloudflare-gateway.com/dns-query
```

---

## 🎯 Как это работает
* **Точечный оверрайд (Exact Match)**: Заблокированные сервисы и нейросети (ChatGPT, Claude, Gemini, Spotify, Instagram и др.) резолвятся строго в проверенные рабочие Smart DNS эндпоинты зарубежных провайдеров (Comss, GeoHide, Bezmezhau и др.).
* **Без лишнего вмешательства**: Все незаблокированные ресурсы резолвятся напрямую через стандартный upstream Cloudflare без промежуточных прокси, обеспечивая максимальную скорость и низкий пинг.
* **Без VPN**: Трафик к геоблокируемым сервисам направляется через легитимные зарубежные обратные прокси.

---

## 🚀 Настройка на клиентах

### В браузерах (Chrome, Edge, Firefox, Brave)
1. Откройте **Настройки** ➔ **Конфиденциальность и безопасность** (Privacy & Security).
2. Найдите раздел **Безопасный DNS** (Use secure DNS / DNS over HTTPS).
3. Выберите **Свой поставщик** (Custom) и укажите URL:
   ```text
   https://ys39tfku2v.cloudflare-gateway.com/dns-query
   ```

### В AdGuard Home
В веб-интерфейсе перейдите в **Настройки** ➔ **Настройки DNS** ➔ **Вышестоящие DNS-серверы (Upstream DNS)** и добавьте:
```text
https://ys39tfku2v.cloudflare-gateway.com/dns-query
```

### В sing-box / Mihomo (Clash.Meta)
В секции `dns.servers`:
```yaml
# Mihomo / Clash
dns:
  enable: true
  enhanced-mode: redir-host
  nameserver:
    - https://ys39tfku2v.cloudflare-gateway.com/dns-query
```

---

## 📡 Настройка на роутере OpenWrt (`https-dns-proxy` + `dnsmasq`)

Для раздачи DoH на всю домашнюю сеть рекомендуется связка системного `dnsmasq` и пакета `https-dns-proxy`.

### Шаг 1. Установка пакетов
```sh
opkg update
opkg install https-dns-proxy luci-app-https-dns-proxy
```

В конфигурации `/etc/config/https-dns-proxy` укажите наш эндпоинт:
```sh
uci set https-dns-proxy.@https-dns-proxy[0].url_prefix='https://ys39tfku2v.cloudflare-gateway.com/dns-query'
uci commit https-dns-proxy
/etc/init.d/https-dns-proxy restart
```

### Шаг 2. Критически важная настройка dnsmasq (устранение утечек)
По умолчанию OpenWrt опрашивает DNS провайдера и пропускает IPv6-запросы, что ломает работу Smart DNS. Чтобы исключить утечки, выполните в терминале роутера:

```sh
# 1. Отключить использование DNS от провайдера и локального файла resolv.conf.auto
uci set dhcp.@dnsmasq[0].noresolv='1'

# 2. Включить фильтрацию AAAA (IPv6) для исключения обхода Smart DNS через Happy Eyeballs
uci set dhcp.@dnsmasq[0].filter_aaaa='1'

# 3. Применить настройки и перезапустить dnsmasq
uci commit dhcp
/etc/init.d/dnsmasq restart
```

> [!IMPORTANT]
> **Почему `noresolv='1'` обязателен:** Без этой опции `dnsmasq` опрашивает не только `https-dns-proxy`, но и DNS провайдера (или Яндекс DNS). При несовпадении типов записей ответ уходит в российский DNS, возвращая настоящие заблокированные адреса.
>
> **Почему `filter_aaaa='1'` обязателен:** Smart DNS прокси работают по протоколу IPv4. Если браузер получает и IPv4 (прокси), и оригинальный IPv6 от сервиса, по стандарту Happy Eyeballs он попытается подключиться напрямую по IPv6 в обход прокси и будет заблокирован.

---

## 🛡️ Почему необходима связка со средствами обхода DPI (`zapret2`)

В России система ТСПУ (DPI) инспектирует заголовок **SNI** (имя запрашиваемого домена в открытом пакете TLS ClientHello) **независимо от IP-адреса назначения**:
* Даже если запрос отправлен на немецкий или нидерландский IP-адрес Smart DNS, ТСПУ видит заголовок `Server Name: claude.ai` или `chatgpt.com` и разрывает TCP-соединение (посылает TCP RST).
* Утилита **`zapret2`** (nfqws/tpws) обфусцирует TLS ClientHello (разбивает пакет, меняет порядок или отправляет фейковый пакет), благодаря чему ТСПУ перестает видеть запрещенный SNI, а Smart DNS прокси спокойно принимает запрос и транслирует его за рубеж.

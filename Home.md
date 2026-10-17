# 📖 База знаний RussiaFancyLists

Добро пожаловать в официальную документацию и базу знаний проекта **[RussiaFancyLists](https://github.com/Noktomezo/RussiaFancyLists)**.

Здесь собраны подробные технические руководства, инструкции по настройке DNS и сетевого стека, справочные материалы по категориям списков и варианты решения частых проблем при обходе ограничений и геоблокировок.

---

## 🧭 Навигация по разделам

### 🛠️ Настройка и подключение
* **[🌐 Настройка DNS over HTTPS (DoH)](DNS-Setup)** — всё о готовом защищенном DNS-сервере Cloudflare Zero Trust:
  * Быстрый старт в браузерах и роутерах.
  * Тонкая настройка OpenWrt (`https-dns-proxy` + `dnsmasq`).
  * Предотвращение утечек DNS к апстримам WAN/провайдера (`noresolv`).
  * Фильтрация IPv6 (`filter_aaaa`).
  * Защита Cloudflare DoH и SNI: связка с VPN (`#PROXY`) и Anti-DPI утилитами (`zapret`, `ByeDPI`, `GoodbyeDPI` и др.).

* **[🔧 Решение проблем (Troubleshooting)](Troubleshooting)** — разбор частых сбоев и ошибок:
  * Ошибка подмены сертификата в Firefox Developer Edition (коллизия сокетов HTTP/2 Connection Coalescing).
  * Почему SNI-прокси ломаются от ECH (Encrypted Client Hello) и как его отключить.
  * Утечки через системный IPv6 и Type 65 (HTTPS RR).
  * Зависание капчи Cloudflare Turnstile и ошибки `403 Forbidden`.

---

### 📚 Справочник по спискам и форматам
* **[📋 Категории списков](List-Categories)** — подробное описание списков репозитория:
  * Черный список (Blacklist: домены и IP-подсети).
  * Геоблокировки (Geoblock).
  * Белый список (Whitelist).
  * Служебные списки: `prefer-direct` (WAF/Anti-Bot) и `direct-with-ech` (домены с поддержкой ECH).

* **[🛡️ Варианты Hosts и AdGuard Home](Hosts-and-AdGuard)**:
  * Разница между **Smart** (проверенными SNI-рукопожатием) и **Combined**.
  * Что такое «Костыли» (`# Crutch`).
  * Варианты `-no-crutch` и `only-crutch`.
  * Правила в формате AdGuard Home (`.adguard.txt`).

* **[🌍 Альтернативы для 100% покрытия геоблоков](Geoblock-Alternatives)**:
  * Ограничения Smart DNS.
  * Бесплатный Relay для Cloudflare WARP.
  * Бесплатные профили Proton VPN.
  * Поиск зарубежных нод WARP через Warpscout.
  * Собственный VPS как золотой стандарт стабильности.

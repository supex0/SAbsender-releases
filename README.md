<div align="center">

# SAbsender — Программа для автоматической рассылки в разные мессенджеры (Telegram, WhatsApp, MAX)

### Multi-Messenger Broadcasting & Smart Auto-Posting Software for macOS, Windows & Server (24/7)

[![Latest Release](https://img.shields.io/github/v/release/supex0/SAbsender-releases?label=Latest%20Release&color=0a84ff&style=for-the-badge)](https://github.com/supex0/SAbsender-releases/releases/latest)
[![Platform macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20ARM64-1c1c1e?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/supex0/SAbsender-releases/releases/latest)
[![Platform Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/supex0/SAbsender-releases/releases/latest)
[![Bot Activation](https://img.shields.io/badge/Telegram%20Bot-%40Sabsender__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Sabsender_bot)
[![Support](https://img.shields.io/badge/Support-%40supex0-30d158?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/supex0)

**[🇷🇺 Русский](#-о-программе-sabsender)** · **[💳 Тарифы и цены](#-тарифы-и-цены-pricing)** · **[⬇️ Скачать (macOS / Windows)](#-скачать-и-установить)** · **[🇬🇧 English](#-sabsender--multi-messenger-bulk-sender-en)** · **[❓ FAQ](#-частые-вопросы-faq)**

</div>

---

## 🇷🇺 О программе SAbsender

Ищете **как делать рассылку в разные мессенджеры** одновременно без блокировок аккаунтов, лишних таблиц и тяжёлого софта? **SAbsender** — это нативное десктопное и серверное решение для **автоматической рассылки сообщений и объявлений по группам, чатам и барахолкам сразу в Telegram, WhatsApp и MAX** на **macOS (Apple Silicon M1–M4)**, **Windows 10/11** и **24/7 VPS/Docker-сервере**.

В отличие от облачных сервисов с помесячной абоненткой за каждый чат и тяжёлых браузерных ботов, **SAbsender работает локально на вашем устройстве** (`0% Electron`, `0% Chromium`, `0.0% CPU` в простое): все сессии, прокси и базы объявлений остаются исключительно у вас.

### Почему выбирают SAbsender для рассылки в Telegram, WhatsApp и MAX

- **Единый центр рассылок в 3 мессенджера**: подключайте личные аккаунты **Telegram** (прямой MTProto без эмулятора), **WhatsApp** (QR-сессия без открытого браузера) и **MAX** (быстрый бинарный протокол v10) и ведите рассылку по разным площадкам из одного окна.
- **Умный SMART-планировщик с антибаном**:
  - случайные интервалы между отправками, стартовые задержки и гибкое окно времени работы (например, строго с `09:00` до `20:00` по вашему часовому поясу);
  - **пропуск при тишине (`external_msg_skip`)**: программа проверяет количество новых чужих сообщений в группе и не спамит повторно в пустой чат;
  - **ротация разных объявлений и фото**: умный выбор наименее недавно отправленной карточки товара, шаблоны подвалов (контакты, призыв к действию) и лимиты на число одинаковых и разных сообщений за период;
  - поддержка **SOCKS5, HTTP(S) и IPv6 прокси** отдельно для каждого аккаунта.
- **Двухступенчатый Антиспам-контроль и защита аккаунта**: после отправки система проверяет, не удалило ли сообщение антиспам-бот или модератор чата, фиксирует причину ограничения (требуется подписка на канал, запрет рекламы, суточный лимит) и автоматически ставит проблемную группу на паузу (карантин), продолжая рассылку по остальным чатам.
- **Удалённое управление через собственного Telegram-бота**: старт/пауза задач, сводка очередей и моментальные уведомления о завершении рассылки или ошибках прямо в ваш Telegram.
- **Нативная скорость и нулевая нагрузка**: интерфейсы в системном трее написаны на чистом **Swift/AppKit** для macOS и **C# .NET WinForms** для Windows — открываются мгновенно и почти не расходуют оперативную память.

---

## 💳 Тарифы и цены / Pricing

> **Актуальная доступность модулей:** в продаже и активной поддержке сейчас доступны **версия с поддержкой мессенджеров (Telegram + WhatsApp + MAX)** и **серверная командная версия (24/7 Server / Team)**.
> **Instant Trial & Keys:** вы можете скачать программу бесплатно и получить **бесплатный 3-дневный Trial** или лицензионный ключ за 10 секунд через бота [**@Sabsender_bot**](https://t.me/Sabsender_bot).

| Тариф / Edition | Цена / Price | Площадки и возможности / Features | Лицензия и устройства / Licensing |
|---|---|---|---|
| **Free** *(Базовая)* | **0 ₽** | 1 аккаунт мессенджера (`TG`/`WA`/`MAX`), до `5` чатов/групп, до `5` задач рассылки, **безлимит** карточек, правил и шаблонов | Бессрочно, без привязки к сроку / Free forever (`1 user`) |
| **Trial** *(Тест-драйв)* | **0 ₽ / 3 дня** | Полное снятие лимитов для проверки всех функций перед покупкой | Выдаётся автоматически в [**@Sabsender_bot**](https://t.me/Sabsender_bot) |
| **Messengers Pro** *(Desktop macOS / Windows)* | **600 ₽ / 6 мес** *(~100 ₽/мес)* | **Безлимит** аккаунтов, групп и задач в **Telegram + WhatsApp + MAX**, SMART-антибан, антиспам-карантин, прокси на каждый аккаунт, управление через Telegram-бота | `1` активный ПК с переносом (до 3 раз/сутки) + **вечный доступ к установленной версии** |
| **Server / Team** *(24/7 Сервер и Команда)* | **1 000 ₽ / мес** или **5 000 ₽ / 6 мес** | Все возможности **Messengers Pro** + **автономная работа 24/7** (VPS / Docker / Linux / Windows Server), **безлимит пользователей** с раздельными кабинетами, **безлимит админов Telegram-бота**, **приоритетная поддержка** | Работа 24/7 на сервере **или до `3` ПК**; серверный пакет `ZeroConfig` выдаётся при покупке у [**@supex0**](https://t.me/supex0) |

> **Прозрачная политика без «подписочной кабалы»:** для персональной лицензии **Messengers Pro (600 ₽ / полгода)** даже после окончания 6-месячного периода обновлений **вы НЕ теряете купленную версию** — программа продолжает работать на уже установленном релизе бессрочно.

---

## ⬇️ Скачать и установить

1. Перейдите в раздел **[Latest Release (`v27.1.2`)](https://github.com/supex0/SAbsender-releases/releases/latest)** и скачайте архив для вашей системы:
   - **macOS (Apple Silicon M1 / M2 / M3 / M4):** `SAbsender_macOS_v*_ARM64.zip`
   - **Windows 10 / 11 (64-bit):** `SAbsender_Desktop_v*_Windows_x64.zip`
2. Распакуйте в **локальную папку** (например `~/SAbsender` на Mac или `C:\SAbsender` / `D:\SAbsender` на Windows — не запускайте из папок автосинхронизации iCloud / Google Drive во избежание блокировки БД).
3. Запустите `SAbsender.app` (macOS) или `SAbsender.exe` (Windows) — откроется панель в строке меню / трее и локальный веб-интерфейс в браузере.
   - *На macOS при первом запуске:* клик правой кнопкой по `SAbsender.app → Открыть` (либо выполните `xattr -cr ~/SAbsender/SAbsender.app`).
4. Получите бесплатный 3-дневный Trial или активируйте **Messengers Pro** в [**@Sabsender_bot**](https://t.me/Sabsender_bot), либо напишите автору [**@supex0**](https://t.me/supex0) для подключения **Server / Team Edition**.

---

## 🇬🇧 SAbsender — Multi-Messenger Bulk Sender (EN)

Looking for **how to send bulk messages to multiple messengers** at once without getting your accounts banned or paying SaaS subscriptions for every chat? **SAbsender** is a fast, local-first **multi-messenger automation & group broadcasting app** for **Telegram**, **WhatsApp**, and **MAX**, available natively for **macOS (Apple Silicon ARM64)**, **Windows (x64)**, and **Server / Team 24/7 deployments**.

### Key Highlights (Telegram + WhatsApp + MAX Broadcaster)

- **All Messengers in One Workspace**: Connect multiple **Telegram** (native MTProto), **WhatsApp** (QR session, no browser overhead), and **MAX** accounts side-by-side.
- **Smart Anti-Ban Delivery Engine**: Randomized intervals, start-delay jitter, timezone-aware time windows, external-message skip thresholds (`external_msg_skip` so you never spam silent groups), multi-ad card rotation, and per-account **SOCKS5 / HTTP(S) / IPv6 proxies**.
- **Two-Stage Anti-Spam Shield**: Automatically verifies post delivery, detects group anti-spam deletions/restrictions, and quarantines noisy chats cleanly while keeping safe groups running.
- **Zero-Bloat Native Footprint**: Built with native **Swift/AppKit** (macOS) and **.NET WinForms** (Windows) trays (`0% Electron`, `0% Chromium`, `0.0% idle CPU`), plus headless **Docker / VPS Server** support for **Team Edition**.
- **Privacy & Security First**: All account sessions and databases (`sabsender.db`) stay strictly on your own machine or private server. Releases contain obfuscated runtime binaries only (verified against leaked keys/tokens/source).

### Pricing Summary (EN)

- **Free Edition** — **$0 (`0 ₽`)**: `1` messenger account, up to `5` target groups/chats, `5` broadcast tasks, unlimited product cards, rules & templates.
- **3-Day Full Trial** — **$0 (`0 ₽`)**: Instant self-service activation in Telegram via [**@Sabsender_bot**](https://t.me/Sabsender_bot).
- **Messengers Pro (Desktop macOS / Windows)** — **`600 ₽` / 6 months**: Unlimited Telegram + WhatsApp + MAX accounts, groups & tasks, smart anti-ban & anti-spam quarantine, proxies, Telegram remote bot control, `1` active PC (transferable) + **perpetual fallback** to your covered version.
- **Server / Team Edition (24/7 VPS / Docker + Multi-User)** — **`1 000 ₽` / month** or **`5 000 ₽` / 6 months**: Full **24/7 headless Server** (`ZeroConfig` bundle) or up to `3` active PCs, **unlimited team users**, **unlimited bot admins**, and priority support via [**@supex0**](https://t.me/supex0).

---

## ❓ Частые вопросы (FAQ)

<details>
<summary><b>Как делать рассылку одновременно в Telegram, WhatsApp и MAX?</b></summary>
<p>Подключите аккаунты нужных мессенджеров в разделе <b>Аккаунты</b>, выберите целевые чаты и группы во вкладке <b>Группы</b> (можно фильтровать по мессенджеру, оператору и прокси), прикрепите карточки товаров/объявлений и правило с интервалами в <b>Задачи</b> — SMART-планировщик автоматически распределит отправку по всем площадкам.</p>
</details>

<details>
<summary><b>Можно ли оставлять рассылку работать круглосуточно (24/7)?</b></summary>
<p>Да: для домашнего/офисного ПК есть встроенный автозапуск на macOS и Windows, а для круглосуточной автономной работы без включённого компьютера и с несколькими операторами предназначена версия <b>Server / Team Edition</b> (Linux / Windows Server / Docker ZeroConfig) — оформите её через <a href="https://t.me/supex0">@supex0</a>.</p>
</details>

<details>
<summary><b>Насколько безопасно хранить свои аккаунты Telegram и WhatsApp в программе?</b></summary>
<p>Программа работает полностью локально на вашем ПК или вашем сервере и никуда не передаёт сессии мессенджеров. Репозиторий <code>supex0/SAbsender-releases</code> содержит только готовые бинарные дистрибутивы; каждая сборка автоматически проходит аудит безопасности на отсутствие ключей, токенов, пользовательских баз и исходного кода, а лицензирование защищено асимметричной подписью Ed25519.</p>
</details>

<details>
<summary><b>Что произойдёт через 6 месяцев по тарифу Messengers Pro (600 ₽)?</b></summary>
<p>Вы получаете 6 месяцев новых версий и обновлений. Если решите не продлевать доступ к новым версиям, уже установленная сборка SAbsender продолжит работать у вас бессрочно — без блокировки оплаченного функционала.</p>
</details>

---

<div align="center">

**Купить лицензию / Получить 3-дневный Trial:** [**@Sabsender_bot**](https://t.me/Sabsender_bot) · **Серверная версия 24/7, команда и поддержка:** [**@supex0**](https://t.me/supex0)

*Ключевые запросы / Tags: программа для рассылки в мессенджеры, рассылка в Telegram, рассылка в WhatsApp, рассылка в MAX, автопостинг в группы и чаты, рассылка без бана, умный планировщик рассылок, macOS, Windows, Docker, multi-messenger bulk sender, Telegram WhatsApp group broadcaster, auto-poster software.*

</div>

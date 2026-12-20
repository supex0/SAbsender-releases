<div align="center">

# SAbsender — Программа для автоматической рассылки в разные мессенджеры (Telegram, WhatsApp, MAX)

### Multi-Messenger Broadcasting & Smart Auto-Posting Software for macOS, Windows & Server

[![Latest Release](https://img.shields.io/github/v/release/supex0/SAbsender-releases?label=Latest%20Release&color=0a84ff&style=for-the-badge)](https://github.com/supex0/SAbsender-releases/releases/latest)
[![Platform macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20ARM64-1c1c1e?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/supex0/SAbsender-releases/releases/latest)
[![Platform Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/supex0/SAbsender-releases/releases/latest)
[![Bot Activation](https://img.shields.io/badge/Telegram%20Bot-%40Sabsender__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Sabsender_bot)
[![Support](https://img.shields.io/badge/Support%20%26%20Server-%40supex0-30d158?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/supex0)

**[🌐 Сайт / Docs](https://supex0.github.io/SAbsender-releases/)** · **[🇷🇺 Русский](#-о-программе-sabsender)** · **[💳 Тарифы и цены](#-тарифы-и-цены-pricing)** · **[⬇️ Скачать (macOS / Windows)](#-скачать-и-установить)** · **[🇬🇧 English](#-sabsender--multi-messenger-bulk-sender-en)** · **[❓ FAQ](#-частые-вопросы-faq)**

</div>

---

## 🇷🇺 О программе SAbsender

Ищете, **как делать рассылку в разные мессенджеры** одновременно без блокировок аккаунтов, лишних таблиц и тяжёлого софта? **SAbsender** — это быстрая нативная программа для **автоматической рассылки сообщений и объявлений по группам, чатам и барахолкам сразу в Telegram, WhatsApp и MAX** на **macOS (Apple Silicon M1–M4)** и **Windows 10/11** (а для крупных размещений доступна также серверная сборка **ZeroConfig в Docker**).

В отличие от облачных сервисов с помесячной платой за каждый чат и тяжёлых браузерных ботов, **SAbsender работает локально на вашем компьютере** (`0% Electron`, `0% Chromium`, `0.0% CPU` в простое): все сессии аккаунтов, прокси и базы объявлений остаются только у вас.

### Почему выбирают SAbsender для рассылки в Telegram, WhatsApp и MAX

- **Единый центр рассылок в 3 мессенджера**: подключайте личные аккаунты **Telegram** (прямой MTProto без эмулятора), **WhatsApp** (QR-сессия без открытого браузера) и **MAX** (быстрый бинарный протокол v10) и ведите рассылку по разным площадкам из одного окна.
- **Умный SMART-планировщик с антибаном**:
  - случайные интервалы между отправками, стартовые задержки и гибкое расписание работы (например, строго с `09:00` до `20:00` по вашему часовому поясу);
  - **пропуск при тишине (`external_msg_skip`)**: программа проверяет количество новых чужих сообщений в группе и не спамит повторно в пустой чат;
  - **ротация разных объявлений и фото**: автоматический выбор наименее недавно отправленной карточки товара, шаблоны подвалов (контакты, призыв к действию) и лимиты на число одинаковых и разных сообщений за период;
  - поддержка **SOCKS5, HTTP(S) и IPv6 прокси** отдельно для каждого аккаунта.
- **Двухступенчатый Антиспам-контроль и защита аккаунта**: после отправки система проверяет, не удалило ли сообщение антиспам-бот или модератор чата, фиксирует причину ограничения (требуется подписка на канал, запрет рекламы, суточный лимит) и автоматически ставит проблемную группу на паузу (карантин), продолжая рассылку по остальным чатам.
- **Удалённое управление через собственного Telegram-бота**: старт/пауза задач, сводка очередей и моментальные уведомления о завершении рассылки или ошибках прямо в ваш Telegram.
- **Нативная скорость и нулевая нагрузка**: интерфейсы в системном трее написаны на чистом **Swift/AppKit** для macOS и **C# .NET WinForms** для Windows — открываются мгновенно и почти не расходуют оперативную память.

### 📸 Интерфейс программы / Screenshots

| Дашборд и SMART-очередь | Аккаунты (Telegram · WhatsApp · MAX) |
|---|---|
| ![Дашборд и SMART-очередь](https://raw.githubusercontent.com/supex0/SAbsender-releases/main/assets/screenshots/01-dashboard.png) | ![Мультимессенджерные аккаунты](https://raw.githubusercontent.com/supex0/SAbsender-releases/main/assets/screenshots/02-accounts.png) |
| **Настройки SMART-антибана** | **Карточки товаров со Spintax** |
| ![Правила антибана и интервалы](https://raw.githubusercontent.com/supex0/SAbsender-releases/main/assets/screenshots/03-smart-rules.png) | ![Карточки товаров](https://raw.githubusercontent.com/supex0/SAbsender-releases/main/assets/screenshots/04-cards.png) |

---

## 💳 Тарифы и цены / Pricing

> **Актуальные модули сейчас:** в продаже доступны **версия с поддержкой мессенджеров (`Telegram + WhatsApp + MAX`)** для **Windows и macOS** и **индивидуальная серверная версия `ZeroConfig` (Docker)** для крупных проектов.
> **Быстрый старт:** скачайте программу бесплатно и активируйте **3-дневный Trial (`0 ₽`)** или лицензию за 10 секунд через Telegram-бота [**@Sabsender_bot**](https://t.me/Sabsender_bot).

| Тариф / Edition | Формат оплаты / Стоимость | Площадки и возможности / Features | Устройства и условия работы |
|---|---|---|---|
| **Free** *(Базовая)* | **0 ₽** *(бесплатно навсегда)* | 1 аккаунт мессенджера (`TG`/`WA`/`MAX`), до `5` чатов/групп, до `5` задач рассылки, **безлимит** карточек, правил и шаблонов | Локально на Windows или macOS (`1` пользователь, без ограничений по сроку) |
| **Trial** *(Тест-драйв)* | **0 ₽ на 3 дня** | Полное снятие лимитов в мессенджерах на 3 дня для проверки всех функций перед покупкой | Автоматически выдаётся в [**@Sabsender_bot**](https://t.me/Sabsender_bot) |
| **Messengers Pro** *(Покупка программы для Desktop)* | **600 ₽ — единоразово за продукт** *(включены `6` мес. обновлений и поддержки)* | **Безлимит** аккаунтов, групп и задач в **Telegram + WhatsApp + MAX**, SMART-антибан, антиспам-карантин, прокси на каждый аккаунт, управление из Telegram-бота | Для приложений **macOS и Windows** (`1` активный ПК с переносом). **Через 6 мес.** программа **не отключается**, но поддержка и обновления прекращаются (подробнее ниже) |
| **Team Desktop** *(Командная подписка для Windows / macOS)* | **1 000 ₽ / мес** или **5 000 ₽ / 6 мес** | Все возможности **Messengers Pro** + **безлимит пользователей/операторов** с раздельными кабинетами, **безлимит админов Telegram-бота**, приоритетная поддержка | Работает **только в рамках приложений Windows и macOS** (до `3` ПК с командой, **без** Linux/Docker ZeroConfig). Подключение у [**@supex0**](https://t.me/supex0) |
| **Server ZeroConfig** *(Docker для крупных размещений)* | **Обсуждается в ЛС** ([**@supex0**](https://t.me/supex0)) | Автономная серверная сборка **24/7 в Docker (Linux или Windows Server)**, преднастройка, нагрузочное тестирование и индивидуальное сопровождение | Только для **крупных размещений и высоких объёмов**, требующих отдельной конфигурации и тестирования ([**@supex0**](https://t.me/supex0)) |

### ⚠️ Важно про единоразовую покупку Messengers Pro за 600 ₽

- **600 ₽ — это единоразовая оплата за сам десктопный продукт**, а не автоматическая подписка. В стоимость сразу входят **6 месяцев обновлений программы и поддержки протоколов мессенджеров**.
- **Что происходит по окончании 6 месяцев (если не продлевать обновления):**
  - сама программа и уже оплаченный функционал **не отключаются** и продолжают запускаться на вашей версии;
  - при этом **поддержка и выход обновлений прекращаются**;
  - если Telegram, WhatsApp или MAX со своей стороны **изменят протокол или способ отправки сообщений**, отправка в изменившийся мессенджер на старой версии **прекратится** — чтобы вернуть совместимость, потребуется выпустить/приобрести актуальное обновление.

---

## ⬇️ Скачать и установить

1. Перейдите в раздел **[Latest Release](https://github.com/supex0/SAbsender-releases/releases/latest)** и скачайте архив для вашей системы:
   - **macOS (Apple Silicon M1 / M2 / M3 / M4):** `SAbsender_macOS_v*_ARM64.zip`
   - **Windows 10 / 11 (64-bit):** `SAbsender_Desktop_v*_Windows_x64.zip`
2. Распакуйте в **локальную папку** (например `~/SAbsender` на Mac или `C:\SAbsender` / `D:\SAbsender` на Windows — не запускайте из папок автосинхронизации iCloud / Google Drive во избежание блокировки БД).
3. Запустите `SAbsender.app` (macOS) или `SAbsender.exe` (Windows) — откроется панель в строке меню / трее и локальный веб-интерфейс в браузере.
   - *На macOS при первом запуске:* клик правой кнопкой по `SAbsender.app → Открыть` (либо выполните `xattr -cr ~/SAbsender/SAbsender.app`).
4. Активируйте бесплатный 3-дневный Trial или купите **Messengers Pro (600 ₽)** в [**@Sabsender_bot**](https://t.me/Sabsender_bot). По вопросам **Team Desktop** или **Server ZeroConfig (Docker)** напишите напрямую [**@supex0**](https://t.me/supex0).

---

## 🇬🇧 SAbsender — Multi-Messenger Bulk Sender (EN)

Looking for **how to send bulk messages to multiple messengers** at once without getting your accounts banned or paying monthly SaaS fees per chat? **SAbsender** is a fast, local-first **multi-messenger broadcasting & auto-posting application** for **Telegram**, **WhatsApp**, and **MAX**, built natively for **macOS (Apple Silicon ARM64)** and **Windows (x64)** — with an optional custom **Docker Server ZeroConfig** deployment for large-scale workloads.

### Key Highlights (Telegram + WhatsApp + MAX Broadcaster)

- **All Messengers in One Workspace**: Connect multiple **Telegram** (native MTProto), **WhatsApp** (QR session, no browser overhead), and **MAX** (binary WebSocket v10) accounts side-by-side.
- **Smart Anti-Ban Delivery Engine**: Randomized intervals, start-delay jitter, timezone-aware schedules, external-message skip thresholds (`external_msg_skip` so silent groups are never spammed), multi-card rotation, and per-account **SOCKS5 / HTTP(S) / IPv6 proxies**.
- **Two-Stage Anti-Spam Shield**: Verifies sent posts, detects chat anti-spam removals/restrictions, and quarantines noisy groups automatically while continuing safe broadcasts.
- **Zero-Bloat Native Footprint**: Native **Swift/AppKit** (macOS) and **.NET WinForms** (Windows) tray shells (`0% Electron`, `0% Chromium`, `0.0% idle CPU`).
- **Privacy & Security First**: All messenger sessions and SQLite databases (`sabsender.db`) stay locally on your device. Every public Desktop release is automatically audited to ensure zero private keys, tokens, source code, or Server files are exposed.

### Pricing Summary (EN)

- **Free Edition** — **$0 (`0 ₽`)**: `1` messenger account, up to `5` groups/chats, `5` broadcast tasks, unlimited product cards, rules & templates.
- **3-Day Full Trial** — **$0 (`0 ₽`)**: Instant self-service key via Telegram bot [**@Sabsender_bot**](https://t.me/Sabsender_bot).
- **Messengers Pro (Desktop macOS / Windows)** — **`600 ₽` one-time purchase**: You buy the desktop application once (includes `6` months of updates & protocol support). After 6 months, features stay unlocked on your installed build, **but support/updates stop** — if Telegram, WhatsApp, or MAX changes its sending protocol/API later, sending to that messenger stops working until updated.
- **Team Desktop (Windows & macOS Apps Only)** — **`1 000 ₽` / month** or **`5 000 ₽` / 6 months**: Unlimited team operators & Telegram bot admins across up to `3` Windows/macOS machines + priority support (**excludes Docker/Linux ZeroConfig**). Contact [**@supex0**](https://t.me/supex0).
- **Server ZeroConfig (Docker on Linux / Windows — Large Deployments)** — **Custom pricing in DM** ([**@supex0**](https://t.me/supex0)): Dedicated headless Docker bundle for high-volume enterprise placements requiring custom setup and testing.

---

## ❓ Частые вопросы (FAQ)

<details>
<summary><b>Как делать рассылку одновременно в Telegram, WhatsApp и MAX?</b></summary>
<p>Подключите аккаунты нужных мессенджеров в разделе <b>Аккаунты</b>, выберите целевые чаты и группы во вкладке <b>Группы</b> (можно фильтровать по мессенджеру, оператору и прокси), прикрепите карточки товаров/объявлений и правило с интервалами в <b>Задачи</b> — SMART-планировщик автоматически распределит отправку по всем площадкам.</p>
</details>

<details>
<summary><b>За 600 ₽ я покупаю программу навсегда или это ежемесячная подписка? Что будет через 6 месяцев?</b></summary>
<p><b>600 ₽ — это единоразовая покупка самой десктопной программы Messengers Pro</b> для Windows или macOS (включая 6 месяцев обновлений). Через 6 месяцев функционал программы <b>не отключается</b>, но поддержка и выход обновлений прекращаются: если Telegram, WhatsApp или MAX изменят способ отправки сообщений со своей стороны, отправка в этот мессенджер на старой сборке перестанет работать до обновления.</p>
</details>

<details>
<summary><b>Чем отличается Team Desktop (1 000 ₽/мес) от Server ZeroConfig в Docker?</b></summary>
<p><b>Team Desktop (1 000 ₽ / мес или 5 000 ₽ / 6 мес)</b> работает <b>только внутри десктопных приложений Windows и macOS</b> (добавляет безлимит пользователей-операторов, безлимит админов бота и работу до 3 ПК). Серверная же версия <b>ZeroConfig</b> для развёртывания в <b>Docker на Linux или Windows</b> предназначена для <b>крупных размещений</b> — она требует предварительного тестирования и настройки под задачу, поэтому её стоимость обсуждается индивидуально в ЛС с <a href="https://t.me/supex0">@supex0</a>.</p>
</details>

<details>
<summary><b>Насколько безопасно хранить свои аккаунты Telegram и WhatsApp в программе?</b></summary>
<p>Программа работает полностью локально на вашем ПК (или вашем сервере) и никуда не передаёт сессии мессенджеров. Публичный репозиторий <code>supex0/SAbsender-releases</code> содержит только готовые десктоп-сборки, каждая из которых автоматически проверяется на отсутствие ключей, токенов, пользовательских баз и приватного кода; проверка лицензий основана на асимметричной криптографии Ed25519.</p>
</details>

---

<div align="center">

**Скачать / Купить Messengers Pro (600 ₽ единоразово) / Trial:** [**@Sabsender_bot**](https://t.me/Sabsender_bot) · **Team Desktop и Server ZeroConfig (Docker) для крупных размещений:** [**@supex0**](https://t.me/supex0)

*Ключевые запросы / Tags: как делать рассылку в разные мессенджеры, программа для рассылки в Telegram, рассылка в WhatsApp, рассылка в MAX, автопостинг в группы и чаты, рассылка без бана, умный планировщик рассылок, macOS, Windows, Docker, multi-messenger bulk sender, Telegram WhatsApp group broadcaster, auto-poster software.*

</div>

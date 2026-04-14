# 🐂🐄 Бики та Корови — Telegram-бот

[![Python](https://img.shields.io/badge/python-3.14-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![python-telegram-bot](https://img.shields.io/badge/python--telegram--bot-22.6-2CA5E0?logo=telegram&logoColor=white)](https://github.com/python-telegram-bot/python-telegram-bot)
[![SQLite](https://img.shields.io/badge/SQLite-aiosqlite-003B57?logo=sqlite&logoColor=white)](https://github.com/omnilib/aiosqlite)
[![python-dotenv](https://img.shields.io/badge/python--dotenv-1.0+-ECD53F?logo=dotenv&logoColor=white)](https://github.com/theskumar/python-dotenv)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/soulshockers/bulls_and_cows/pulls)

Telegram-бот класичної логічної гри **«Бики та Корови»**, написаний на `python-telegram-bot` з асинхронним SQLite. Проєкт задуманий одночасно як **навчальний приклад** (детально прокоментований код українською, чіткий поділ на модулі, типові патерни PTB v22) і як **повноцінний бот**, якого можна одразу запустити на своєму токені.

---

## 📑 Зміст

- [Про гру](#-про-гру)
- [Можливості](#-можливості)
- [Технології](#-технології)
- [Структура проєкту](#-структура-проєкту)
- [Швидкий старт](#-швидкий-старт)
- [Конфігурація](#️-конфігурація)
- [Команди та інтерфейс](#-команди-та-інтерфейс)
- [Схема бази даних](#️-схема-бази-даних)
- [FAQ / Troubleshooting](#-faq--troubleshooting)
- [Ліцензія](#-ліцензія)
- [Автор](#-автор)

---

## 🎯 Про гру

«Бики та Корови» — класична логічна гра на відгадування числа:

- Бот загадує **4-значне число з унікальними цифрами** (перша цифра не нуль).
- Гравець набирає свою спробу на inline-клавіатурі прямо в чаті.
- У відповідь бот повертає **биків** та **корів**:
  - 🐂 **Бик** — цифра на правильній позиції;
  - 🐄 **Корова** — цифра присутня в загаданому числі, але на іншій позиції.
- Мета — відгадати число за якомога меншу кількість спроб.

---

## ✨ Можливості

- 🎮 **Inline-набірник цифр** — натиснуті цифри зникають з клавіатури, підтвердження активне лише коли введено всі 4 цифри.
- 📜 **Історія спроб** прямо в ігровому повідомленні (останні 8 + лічильник прихованих).
- 📊 **Персональна статистика** кожного гравця (перемоги, програші, найкращий результат).
- 🏆 **Таблиця лідерів** топ-10 за найменшою кількістю спроб.
- 👑 **Рольова модель** `player` / `admin` з декоратором `@admin_only` і динамічною клавіатурою.
- ⚙️ **Адмін-панель**: перегляд усіх користувачів, глобальна статистика бота, команди `/promote`, `/resetstats`.
- 💾 **Асинхронна SQLite** через `aiosqlite` — без блокування event loop.
- 🛡️ **Глобальний error handler**, який не «падає» від випадкової помилки в одній спробі.

---

## 🧰 Технології

| Компонент                                                                         | Версія | Призначення                     |
|-----------------------------------------------------------------------------------|--------|---------------------------------|
| Python                                                                            | 3.14   | Мова                            |
| [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) | 22.6   | Асинхронний Telegram-фреймворк  |
| [aiosqlite](https://github.com/omnilib/aiosqlite)                                 | 0.22+  | Асинхронна обгортка над SQLite  |
| [python-dotenv](https://github.com/theskumar/python-dotenv)                       | 1.0+   | Завантаження змінних з `.env`   |
| SQLite                                                                            | —      | Зберігання користувачів та ігор |

---

## 📂 Структура проєкту

```
ptb/
├── main.py            # Точка входу: ApplicationBuilder + реєстрація обробників
├── .env               # TOKEN, OWNER_ID (не комітиться в git)
├── .env.example       # Шаблон для .env
├── config.py          # Завантаження .env + DATABASE, DIGIT_COUNT, logger
├── db.py              # Усі SQL-запити (users, games) через aiosqlite
├── game.py            # Чиста ігрова логіка: generate_secret, count_bulls_and_cows
├── ui.py              # Reply/Inline клавіатури та форматування повідомлень
├── auth.py            # Декоратор @admin_only
├── errors.py          # Глобальний error handler
└── handlers/
    ├── __init__.py    # Реекспорт усіх обробників
    ├── nav.py         # /start, Нова гра, Здатися, Статистика, Лідери
    ├── admin.py       # Адмін-панель, /promote, /resetstats
    └── game.py        # Обробники inline-кнопок під час гри
```

Архітектура **пошарова**: `main.py` — це єдина таблиця маршрутизації; `handlers/*` тримає бізнес-логіку кожної команди; `db.py`, `game.py`, `ui.py` — це «бібліотеки» без знання про Telegram-контекст.

---

## 🚀 Швидкий старт

### 1. Клонування

```bash
git clone https://github.com/soulshockers/bulls_and_cows.git
cd bulls_and_cows
```

### 2. Створення віртуального середовища

```bash
python3.14 -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows PowerShell
```

### 3. Встановлення залежностей

```bash
pip install "python-telegram-bot==22.6" aiosqlite python-dotenv
```

### 4. Отримання токена бота

1. Відкрийте [@BotFather](https://t.me/BotFather) у Telegram.
2. Надішліть `/newbot`, дайте ім'я та username.
3. Скопіюйте виданий токен.

### 5. Налаштування `.env`

Скопіюйте файл-приклад та заповніть власними значеннями:

```bash
cp .env.example .env
```

Відкрийте `.env` та замініть два поля:

```dotenv
TOKEN=ВАШ_ТОКЕН_ВІД_BOTFATHER
OWNER_ID=123456789
```

> 💡 Свій Telegram ID для `OWNER_ID` можна дізнатися у [@userinfobot](https://t.me/userinfobot) — надішліть йому будь-яке повідомлення, і він поверне ваш числовий ID.

> Файл `.env` додано до `.gitignore`, тож секрети не потраплять у репозиторій.

### 6. Запуск

```bash
python main.py
```

При першому запуску автоматично створиться файл `bulls_cows.db`. Надішліть `/start` своєму боту — і ви одразу отримаєте роль `admin` (бо ваш `OWNER_ID` збігається з `config.OWNER_ID`).

---

## ⚙️ Конфігурація

Секретні значення (`TOKEN`, `OWNER_ID`) зберігаються у файлі `.env` і завантажуються через [python-dotenv](https://github.com/theskumar/python-dotenv). Решта налаштувань — у `config.py`.

| Параметр | Джерело | Тип | За замовчуванням | Опис |
|---|---|---|---|---|
| `TOKEN` | `.env` | `str` | — | Токен бота від [@BotFather](https://t.me/BotFather) |
| `OWNER_ID` | `.env` | `int` | — | Telegram ID, який автоматично стає `admin` при першому `/start` |
| `DATABASE` | `config.py` | `str` | `"bulls_cows.db"` | Шлях до файлу SQLite |
| `DIGIT_COUNT` | `config.py` | `int` | `4` | Кількість цифр у загаданому числі (впливає і на генерацію, і на UI) |

> Шаблон `.env.example` входить у репозиторій — копіюйте його в `.env` і заповнюйте власними значеннями. Сам `.env` додано до `.gitignore`, тож секрети не потраплять у git.

---

## 🎮 Команди та інтерфейс

### Команди

| Команда | Роль | Опис |
|---|---|---|
| `/start` | всі | Реєстрація та привітання, показ клавіатури |
| `/promote <telegram_id>` | admin | Видати користувачу роль `admin` |
| `/resetstats <telegram_id>` | admin | Очистити історію ігор користувача |

### Reply-клавіатура (гравець)

```
🎮 Нова гра    🏳️ Здатися
📊 Статистика  🏆 Лідери
```

### Reply-клавіатура (адмін)

```
🎮 Нова гра    🏳️ Здатися
📊 Статистика  🏆 Лідери
⚙️ Адмін-панель
```

### Inline-кнопки (під час гри)

- Цифри `0–9` — додати в набір (натиснута цифра зникає).
- `⌫ Стерти` — видалити останню цифру.
- `✅ Підтвердити` — надіслати спробу (активна лише коли набрано всі 4 цифри).
- `🎮 Ще гру!` — розпочати нову партію після перемоги.

---

## 🗄️ Схема бази даних

```sql
-- Користувачі (реєстрація + рольова модель)
CREATE TABLE users (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    telegram_id INTEGER UNIQUE NOT NULL,
    username    TEXT NOT NULL,
    role        TEXT NOT NULL DEFAULT 'player',   -- 'player' | 'admin'
    created_at  TEXT NOT NULL
);

-- Завершені ігри (для статистики та лідерборду)
CREATE TABLE games (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    telegram_id INTEGER NOT NULL,
    secret      TEXT NOT NULL,
    attempts    INTEGER NOT NULL,
    won         INTEGER NOT NULL DEFAULT 0,       -- 0 = програш, 1 = перемога
    played_at   TEXT NOT NULL
);
```

Активна гра (поточне число, введені цифри, історія) **не зберігається в БД** — вона живе у `context.user_data` і скидається при рестарті бота. Це свідомий компроміс: простота > відновлення in-progress партій.

---

## ❓ FAQ / Troubleshooting

<details>
<summary><b>Бот запускається, але не відповідає на повідомлення.</b></summary>

- Перевірте, що у `.env` стоїть **правильний токен** (скопійований без пробілів).
- Переконайтеся, що ви не запустили бота двічі — Telegram віддає оновлення лише одному long-polling клієнту.
- Подивіться в консоль: `python-telegram-bot` друкує `Application started` при успішному старті.
</details>

<details>
<summary><b>При <code>/start</code> я не отримую роль <code>admin</code>.</b></summary>

- Перевірте, що ваш справжній Telegram ID збігається зі значенням `OWNER_ID` у `.env`. Дізнатися свій ID можна у [@userinfobot](https://t.me/userinfobot).
- Якщо ви вже запускали `/start` до зміни `OWNER_ID` — ваш запис у БД створився з роллю `player`. Або видаліть файл `bulls_cows.db`, або запустіть `/promote <ваш_id>` з іншого облікового запису-адміна.
</details>

<details>
<summary><b>Помилка <code>ModuleNotFoundError: No module named 'telegram'</code>.</b></summary>

Ви забули активувати `.venv` перед запуском. Зробіть:

```bash
source .venv/bin/activate
python main.py
```
</details>

<details>
<summary><b>Помилка <code>telegram.error.Conflict: terminated by other getUpdates request</code></b>.</summary>

Десь уже запущений інший екземпляр цього ж бота (локально, на сервері, або в іншому терміналі). Завершіть його — Telegram дозволяє тільки один long-polling клієнт на токен.
</details>

<details>
<summary><b>Числа не генеруються, або постійно одне й те саме.</b></summary>

Перевірте, що ви не патчили `random.seed(...)` у `game.py`. За замовчуванням `random.sample` використовує системний PRNG, і кожна гра має бути унікальною.
</details>

<details>
<summary><b>Як змінити кількість цифр (наприклад, на 5)?</b></summary>

Відредагуйте `DIGIT_COUNT` у `config.py`:

```python
DIGIT_COUNT = 5
```

Значення використовується і в `game.generate_secret`, і в `ui.build_numpad`, і в перевірках підтвердження — жодних інших змін не потрібно.
</details>

<details>
<summary><b>Як скинути всю базу даних?</b></summary>

Просто видаліть файл:

```bash
rm bulls_cows.db
```

При наступному запуску `init_db()` створить його заново з порожніми таблицями.
</details>

---

## 📄 Ліцензія

Цей проєкт розповсюджується за ліцензією **MIT** — див. файл [LICENSE](LICENSE).

Коротко: можна використовувати у власних (зокрема комерційних) проєктах за умови збереження тексту ліцензії та авторських прав.

---

## 👤 Автор

**Василь Совяк**

- GitHub: [@soulshockers](https://github.com/soulshockers)
- Репозиторій: [soulshockers/bulls_and_cows](https://github.com/soulshockers/bulls_and_cows)

Якщо проєкт був корисним — постав ⭐ на GitHub, це найкраща подяка. Знайшли баг або маєте ідею? Відкривайте [Issue](https://github.com/soulshockers/bulls_and_cows/issues) або Pull Request — я радо розгляну.

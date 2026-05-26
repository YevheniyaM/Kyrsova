# 📚 Читальня — Платформа для читання книг

**Читальня** — це повнофункціональна вебплатформа для читання та прослуховування книг з підтримкою тексту та аудіо, системою рекомендацій, досягненнями, підписками та кабінетом автора.

---

## Зміст

- [Стек технологій](#стек-технологій)
- [Архітектура проєкту](#архітектура-проєкту)
- [Функціональність](#функціональність)
- [Структура бази даних](#структура-бази-даних)
- [API — Огляд маршрутів](#api--огляд-маршрутів)
- [Запуск через Docker Compose](#запуск-через-docker-compose)
- [Локальний запуск без Docker](#локальний-запуск-без-docker)
- [Змінні середовища](#змінні-середовища)
- [Деплой (Render + Vercel)](#деплой-render--vercel)
- [Структура файлів](#структура-файлів)

---

## Стек технологій

### Backend
| Технологія | Версія | Призначення |
|---|---|---|
| Python | 3.11 | Мова програмування |
| FastAPI | 0.115 | Веб-фреймворк |
| SQLAlchemy | 2.0 | ORM |
| Alembic | 1.13 | Міграції БД |
| Pydantic v2 | 2.9 | Валідація даних |
| PostgreSQL | 16 | База даних |
| Uvicorn | 0.30 | ASGI-сервер |
| python-jose | 3.3 | JWT токени |
| passlib + bcrypt | 1.7 / 4.0 | Хешування паролів |
| Stripe | 10.12 | Платіжна система |
| edge-tts | ≥7.2 | Синтез мовлення (TTS) |
| aiosmtplib | 3.0 | Відправка email |
| httpx | 0.27 | HTTP-клієнт |
| BeautifulSoup4 + lxml | 4.12 / 5.3 | Скрейпінг зовнішніх книг |
| numpy | 1.26 | TF-IDF рекомендації |

### Frontend
| Технологія | Версія | Призначення |
|---|---|---|
| React | 18.3 | UI-фреймворк |
| TypeScript | 5.6 | Типізація |
| Vite | 5.4 | Збірник |
| TailwindCSS | 3.4 | Стилізація |
| React Router | 6.26 | Навігація |
| TanStack Query | 5.59 | Серверний стан |
| Zustand | 5.0 | Клієнтський стан |
| Axios | 1.7 | HTTP-запити |
| Framer Motion | 12 | Анімації |
| Lucide React | 0.453 | Іконки |

### Інфраструктура
- **Docker / Docker Compose** — контейнеризація всіх сервісів
- **Render** — деплой бекенду
- **Vercel** — деплой фронтенду

---

## Архітектура проєкту

```
┌─────────────────────────────────────────────────────┐
│                    Docker Compose                   │
│                                                     │
│  ┌──────────┐    ┌──────────┐    ┌───────────────┐  │
│  │ postgres │    │ backend  │    │   frontend    │  │
│  │ :5432    │◄───│ :8000    │◄───│   :5173       │  │
│  └──────────┘    └──────────┘    └───────────────┘  │
│                       ▲                             │
│                  ┌────┴─────┐                       │
│                  │   sync   │  (фонова синхронізація)│
│                  └──────────┘                       │
└─────────────────────────────────────────────────────┘
```

- **postgres** — PostgreSQL 16, зберігає всі дані
- **backend** — FastAPI, обробляє API-запити, фонові задачі
- **frontend** — React SPA, Vite dev-сервер у розробці
- **sync** — окремий контейнер, що кожні 15 хвилин синхронізує зовнішні книги (Gutenberg, Archive.org)

---

## Функціональність

### Автентифікація та користувачі
- Реєстрація / вхід з видачею пари токенів (access + refresh)
- JWT з ролями: `user`, `author`, `admin`
- Оновлення профілю, завантаження аватара
- Скидання пароля через email
- Верифікація email-адреси

### Каталог книг
- Повний текстовий пошук і фільтрація за жанрами, мовою, форматом
- Перегляд детальної інформації про книгу: опис, обкладинка, автор, жанри, рейтинг
- Підтримка текстових файлів (`.txt`, `.md`) та аудіо (`.mp3`, `.m4a`, `.ogg`, `.wav`)
- Завантаження обкладинок, текстів, аудіофайлів
- Позначки: перегляди, завантаження
- Статуси книг: `draft`, `published`, `banned`

### Читач (Reader)
- Читання тексту в браузері з відстеженням позиції
- Збереження прогресу читання (символьний офсет)
- Підтримка зовнішніх джерел тексту (Project Gutenberg, Archive.org) із проксі та HTML-стрипером

### Аудіоплеєр (Player)
- Відтворення аудіокниг із відстеженням позиції (секунди)
- Синтез мовлення (TTS) через **Microsoft Edge TTS** для книг без аудіофайлу
- Підтримувані мови TTS: 🇺🇦 українська, 🇬🇧 англійська, 🇩🇪 німецька, 🇫🇷 французька, 🇪🇸 іспанська, 🇵🇱 польська, 🇷🇺 російська
- Інтеграція з **LibriVox** для автоматичного знаходження аудіо до класичних книг

### Рекомендації
- **Персональні рекомендації**: TF-IDF + косинусна подібність (чиста NumPy, без sklearn)
  - Сигнали: обране, рецензії ≥ 4 зірки, завершені книги
- **Трендові книги**: за кількістю переглядів
- **Новинки**: за датою додавання

### Досягнення (26 ачівок, 8 категорій)
| Категорія | Приклади |
|---|---|
| 📖 Читання | Перші кроки, Книгогриз, Легендарний читач |
| 🎧 Аудіо | Нічна сова, Аудіофіл, Аудіо-марафон |
| ✍️ Рецензії | Критик, Лідер думок, Літературний пундит |
| 📦 Колекція | Дослідник, Колекціонер, Книжковий скарбник |
| 🗺️ Жанри | Мандрівник жанрами, Всеїдний читач |

### Соціальні функції
- Рецензії (1–5 зірок) + коментарі до рецензій (з вкладеністю)
- Додавання до обраного
- Підписка на авторів / користувачів (follow/unfollow)
- Сповіщення в реальному часі (нова рецензія, підписник, коментар)
- Скарги на контент (ContentReport)

### Підписки
| Тариф | Ціна | Можливості |
|---|---|---|
| Безкоштовно | 0 грн | Безкоштовні книги, рецензії, синхронізація тексту/аудіо |
| Преміум | $4.99/міс | Преміум-бібліотека, без реклами, розумні рекомендації |

Платежі через **Stripe** (або демо-активація якщо ключі не налаштовані).

### Кабінет автора
- Публікація та управління власними книгами
- Детальна аналітика по кожній книзі: перегляди, читання, прослуховування, завершення, обране, рейтинг
- Загальна статистика: кількість книг, перегляди, рецензії

### Панель адміністратора
- Управління користувачами: пошук, зміна ролі, блокування
- Перегляд і обробка скарг на контент
- Управління книгами (бан, видалення)
- Запуск фонової синхронізації каталогу

### Синхронізація зовнішніх книг
- Фоновий сервіс `sync` автоматично імпортує книги кожні 15 хвилин
- Джерела: **Project Gutenberg** і **Archive.org** (через `catalog_sync`)
- Парсер **Booknet.ua** з автентифікацією через сесійний кукі (`BOOKNET_SESSION_COOKIE`)
- При старті — прогрів каталогу з 40+ пошуковими запитами (класика, жанри, українська literatura)

---

## Структура бази даних

```
users
  ├── books          (1→N)
  ├── reviews        (1→N)
  ├── book_progress  (1→N)
  └── subscription   (1→1)

books
  ├── reviews        (1→N)
  └── book_progress  (1→N, через users)

reviews
  └── comments       (1→N, з self-reference parent_id)

achievements        ← визначення ачівок
user_achievements   ← зароблені ачівки (user ↔ achievement)

subscription_plans  ← тарифні плани
user_subscriptions  ← активна підписка користувача

book_favorites      ← обране (user ↔ book)
user_follows        ← підписки (user → user)
notifications       ← сповіщення
book_events         ← аналітичні події (read/listen/complete)
content_reports     ← скарги на контент
```

---

## API — Огляд маршрутів

### Auth `/api/auth`
| Метод | Шлях | Опис |
|---|---|---|
| POST | `/register` | Реєстрація нового користувача |
| POST | `/login` | Вхід, отримання токенів |
| POST | `/refresh` | Оновлення access-токена |
| GET | `/me` | Профіль поточного користувача |
| PUT | `/me` | Оновлення профілю |
| POST | `/me/avatar` | Завантаження аватара |
| POST | `/forgot-password` | Запит на скидання пароля |
| POST | `/reset-password` | Скидання пароля за токеном |

### Books `/api/books`
| Метод | Шлях | Опис |
|---|---|---|
| GET | `/` | Список книг (пошук, фільтри, пагінація) |
| POST | `/` | Створити книгу |
| GET | `/{id}` | Деталі книги |
| PUT | `/{id}` | Оновити книгу |
| DELETE | `/{id}` | Видалити книгу |
| POST | `/{id}/cover` | Завантажити обкладинку |
| POST | `/{id}/text` | Завантажити текстовий файл |
| POST | `/{id}/audio` | Завантажити аудіофайл |
| GET | `/{id}/read` | Читати текст (з проксі зовнішніх джерел) |
| GET | `/{id}/stream-audio` | Стримінг аудіо або TTS |

### Social `/api`
| Метод | Шлях | Опис |
|---|---|---|
| POST | `/reviews` | Створити рецензію |
| GET | `/books/{id}/reviews` | Рецензії до книги |
| PUT | `/reviews/{id}` | Оновити рецензію |
| DELETE | `/reviews/{id}` | Видалити рецензію |
| POST | `/reviews/{id}/comments` | Додати коментар |
| GET | `/favorites` | Мої обрані |
| POST | `/favorites/{book_id}` | Додати до обраного |
| DELETE | `/favorites/{book_id}` | Видалити з обраного |
| GET | `/notifications` | Список сповіщень |
| PUT | `/notifications/{id}/read` | Позначити як прочитане |
| POST | `/follow/{user_id}` | Підписатись на користувача |
| DELETE | `/follow/{user_id}` | Відписатись |
| POST | `/reports` | Поскаржитись на контент |

### Recommendations `/api/recommendations`
| Метод | Шлях | Опис |
|---|---|---|
| GET | `/` | Персональні рекомендації |
| GET | `/trending` | Трендові книги |
| GET | `/new` | Новинки |

### Achievements `/api/achievements`
| Метод | Шлях | Опис |
|---|---|---|
| GET | `/` | Список усіх досягнень з прогресом |

### Subscriptions `/api/subscriptions`
| Метод | Шлях | Опис |
|---|---|---|
| GET | `/plans` | Доступні тарифи |
| GET | `/current` | Поточна підписка |
| POST | `/checkout` | Створити Stripe Checkout Session |
| POST | `/webhook` | Stripe webhook |

### Author `/api/author`
| Метод | Шлях | Опис |
|---|---|---|
| GET | `/books` | Мої книги (тільки для авторів) |
| GET | `/analytics/{book_id}` | Аналітика книги |
| GET | `/summary` | Загальна статистика автора |

### Admin `/api/admin`
| Метод | Шлях | Опис |
|---|---|---|
| GET | `/users` | Список користувачів |
| PUT | `/users/{id}` | Змінити роль / заблокувати |
| GET | `/reports` | Скарги на контент |
| PUT | `/reports/{id}` | Обробити скаргу |
| GET | `/books` | Усі книги |
| PUT | `/books/{id}` | Змінити статус книги |
| POST | `/sync` | Запустити синхронізацію каталогу |

---

## Запуск через Docker Compose

### Передумови
- Docker ≥ 24
- Docker Compose ≥ 2.20

### Кроки

```bash
# 1. Клонувати репозиторій
git clone <repo-url>
cd K_K

# 2. Скопіювати та налаштувати змінні середовища
cp backend/.env.example backend/.env
# Відредагуйте backend/.env (SECRET_KEY, SMTP, Stripe тощо)

# 3. Запустити всі сервіси
docker compose up --build

# 4. Відкрити браузер
# Frontend: http://localhost:5173
# Backend API: http://localhost:8000
# Swagger UI: http://localhost:8000/docs
```

### Зупинка

```bash
docker compose down          # зупинити контейнери
docker compose down -v       # зупинити + видалити томи (БД!)
```

---

## Локальний запуск без Docker

### Backend

```bash
cd backend

# Створити та активувати virtualenv
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS

# Встановити залежності
pip install -r requirements.txt

# Налаштувати .env
cp .env.example .env
# Відредагуйте .env, зокрема DATABASE_URL

# Запустити сервер
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend

# Встановити залежності
npm install

# Запустити dev-сервер
npm run dev
# Відкрити http://localhost:5173
```

### База даних (локально)

```bash
# Запустити тільки PostgreSQL через Docker
docker compose up postgres -d

# Або встановити PostgreSQL вручну і створити БД:
psql -U postgres -c "CREATE USER chytalnya WITH PASSWORD 'chytalnya_dev';"
psql -U postgres -c "CREATE DATABASE chytalnya OWNER chytalnya;"
```

---

## Змінні середовища

Файл `backend/.env` (на основі `.env.example`):

```dotenv
# ── Загальні ──────────────────────────────────────
APP_NAME=Читальня
ENV=development                    # development | production
SECRET_KEY=your-very-secret-key    # мінімум 32 символи

# ── База даних ─────────────────────────────────────
DATABASE_URL=postgresql://chytalnya:chytalnya_dev@localhost:5432/chytalnya

# ── Токени ─────────────────────────────────────────
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# ── CORS ───────────────────────────────────────────
FRONTEND_ORIGIN=http://localhost:5173
PUBLIC_FRONTEND_URL=http://localhost:5173

# ── Email (SMTP) ────────────────────────────────────
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=your@gmail.com

# ── Stripe ─────────────────────────────────────────
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_ID_PREMIUM=price_...

# ── Завантаження файлів ────────────────────────────
UPLOAD_DIR=./uploads
MAX_UPLOAD_MB=200

# ── Booknet.ua скрейпер ───────────────────────────
BOOKNET_SESSION_COOKIE=         # cookie 'litera-frontend' з авторизованого браузера
BOOKNET_BOOKS_PER_RUN=5
BOOKNET_INTERVAL_MINUTES=30
```

Файл `frontend/.env` (необов'язковий):

```dotenv
VITE_API_URL=http://localhost:8000
```

---

## Деплой (Render + Vercel)

### Backend → Render

Файл `backend/render.yaml` вже налаштований. Підключіть репозиторій до Render, встановіть змінні середовища у Dashboard.

```yaml
# render.yaml (приклад)
services:
  - type: web
    name: chytalnya-backend
    runtime: docker
    dockerfilePath: ./backend/Dockerfile
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: chytalnya-db
          property: connectionString
```

### Frontend → Vercel

Файл `frontend/vercel.json` налаштовує SPA-роутинг. Встановіть змінну середовища:

```
VITE_API_URL=https://your-backend.onrender.com
```

---

## Структура файлів

```
K_K/
├── docker-compose.yml              # Оркестрація контейнерів
│
├── backend/
│   ├── Dockerfile                  # Образ Python 3.11-slim
│   ├── requirements.txt            # Python залежності
│   ├── render.yaml                 # Конфіг деплою на Render
│   ├── seed.py                     # Заповнення БД тестовими даними
│   ├── sync_external_books.py      # Фоновий синхронізатор (запускається контейнером sync)
│   └── app/
│       ├── main.py                 # Точка входу FastAPI + lifespan
│       ├── models.py               # SQLAlchemy моделі
│       ├── schemas.py              # Pydantic схеми (вхід/вихід)
│       ├── deps.py                 # FastAPI залежності (get_current_user тощо)
│       ├── utils.py                # Допоміжні функції (сповіщення, серіалізація)
│       ├── core/
│       │   ├── config.py           # Налаштування (pydantic-settings)
│       │   ├── database.py         # SQLAlchemy engine, session, міграції
│       │   ├── security.py         # JWT, хешування паролів
│       │   ├── email.py            # Відправка email через aiosmtplib
│       │   └── storage.py          # Збереження/видалення файлів на диску
│       ├── routers/
│       │   ├── auth.py             # Автентифікація, профіль
│       │   ├── books.py            # CRUD книг, читання, аудіо
│       │   ├── social.py           # Рецензії, коментарі, обране, follow, сповіщення
│       │   ├── recommendations.py  # Персональні, трендові, нові
│       │   ├── achievements.py     # Досягнення
│       │   ├── subscriptions.py    # Тарифи, Stripe
│       │   ├── author.py           # Кабінет автора, аналітика
│       │   └── admin.py            # Адмін-панель
│       └── services/
│           ├── recommender.py      # TF-IDF + cosine similarity рекомендації
│           ├── achievements.py     # Движок оцінки досягнень
│           ├── audio.py            # edge-tts TTS + LibriVox
│           ├── catalog_sync.py     # Gutenberg / Archive.org синхронізація
│           ├── booknet_scraper.py  # Booknet.ua парсер
│           └── text_scraper.py     # Загальний текстовий скрейпер
│
├── frontend/
│   ├── index.html
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── vercel.json                 # SPA redirect rules
│   └── src/
│       ├── App.tsx                 # Роутер, lazy-loading сторінок
│       ├── api/
│       │   ├── client.ts           # Axios instance + interceptors
│       │   └── types.ts            # TypeScript типи API
│       ├── components/
│       │   ├── Layout.tsx          # Спільний layout (хедер, навбар)
│       │   ├── BookCard.tsx        # Картка книги
│       │   └── BackgroundAmbient.tsx
│       ├── pages/
│       │   ├── Landing.tsx         # Головна сторінка
│       │   ├── Login.tsx / Register.tsx
│       │   ├── ForgotPassword.tsx / ResetPassword.tsx
│       │   ├── Catalog.tsx         # Каталог з пошуком і фільтрами
│       │   ├── BookDetail.tsx      # Сторінка книги
│       │   ├── Reader.tsx          # Читач тексту
│       │   ├── Player.tsx          # Аудіоплеєр
│       │   ├── Favorites.tsx       # Обрані книги
│       │   ├── Profile.tsx / Settings.tsx
│       │   ├── Achievements.tsx    # Досягнення користувача
│       │   ├── Notifications.tsx   # Сповіщення
│       │   ├── Subscriptions.tsx   # Тарифи та оплата
│       │   ├── AuthorCabinet.tsx   # Кабінет автора
│       │   ├── AuthorAnalytics.tsx # Аналітика автора
│       │   └── Admin.tsx           # Адмін-панель
│       └── store/
│           └── auth.ts             # Zustand store (токени, профіль)
│
└── uploads/                        # Локальні завантажені файли
    ├── audio/
    ├── avatars/
    ├── books/
    └── covers/
```

---

## Ліцензія

MIT License — вільне використання, модифікація та розповсюдження.

# AI Coach

## Структура

- `AI Coach.html` — интерфейс сайта.
- `api/chat.js` — серверный endpoint Gemini; API-ключ читается только из переменных окружения.
- `chat.test.js` — тесты backend.
- `package.json` — зависимости и команды.
- `vercel.json` — настройки Vercel.
- `.env.example` — пример имён переменных (без секретов).

## Настройка Vercel

1. Загрузи все файлы и папку `api` в корень GitHub-репозитория. Не загружай `.env`, `node_modules` или реальный API-ключ.
2. Импортируй репозиторий в Vercel. Framework Preset: Other; Root Directory: `./`.
3. В Project → Settings → Environment Variables добавь:
   - `GEMINI_API_KEY` — твой ключ из Google AI Studio.
   - `GEMINI_MODEL` — `gemini-2.5-flash` (если эта модель доступна для твоего API key).
4. Нажми Redeploy после добавления переменных.
5. Открой сайт по адресу Vercel и отправь тестовый вопрос в AI Tutor.

## Локальная проверка

Нужен Node.js 20+. Выполни `npm install`, затем `npm test`. Для локального запуска установи Vercel CLI (`npm i -g vercel`), создай локальный `.env` с переменными и выполни `vercel dev`.

## Важно

- Не публикуй API-ключ и не вставляй его в HTML/JavaScript.
- Текстовый AI Tutor подключён к `/api/chat`. Отправка изображений в Gemini пока не реализована; интерфейс сообщает об этом вместо имитации распознавания.
- Ограничение частоты запросов в backend хранится в памяти одного serverless instance и является best-effort, а не полноценной глобальной защитой.

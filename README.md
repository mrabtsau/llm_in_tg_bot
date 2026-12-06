# llm_in_tg_bot

Простой Telegram-бот для ручного тестирования языковой модели. Бот отправляет текст и историю текущего чата в API модели и возвращает ответ в Telegram.

## Настройка

1. В каталоге проекта создай виртуальное окружение и установи зависимости:

   ```sh
   python3 -m venv venv
   source venv/bin/activate
   python -m pip install pyTelegramBotAPI python-dotenv requests
   ```

2. Получи токен бота у `@BotFather`. Создай файл `.env` рядом с `llm_in_tg_bot.py`:

   ```dotenv
   BOT_TOKEN=токен_бота
   LLM_BASE_URL=http://localhost:1234/v1
   LLM_MODEL=имя_модели
   ```

   Подставь адрес своего сервера и имя модели. Бот добавляет к `LLM_BASE_URL` путь `/chat/completions`. Укажи префикс API (например, `/v1`) в базовом адресе, если сервер его требует.



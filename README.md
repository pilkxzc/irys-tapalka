# TamagIRYS Game

Віртуальна гра-пітомець з інтеграцією Discord OAuth2 та системою NFT предметів.

## Особливості

- 🐾 Віртуальний пітомець з системою статів
- 🎮 Інтерактивні дії: годування, сон, чищення, тренування, дослідження
- 🎁 Система кейсів з випадковими предметами
- 🛒 Маркетплейс для купівлі/продажу предметів
- 🎨 Система екіпіровки з візуальними ефектами
- ⭐ Рідкісні предмети включаючи "Galactic NFT" з особливими ефектами
- 🔐 Discord OAuth2 авторизація
- 💾 Автоматичне збереження прогресу

## Технології

- **Backend**: Node.js, Express.js
- **Frontend**: HTML, CSS, JavaScript
- **Авторизація**: Discord OAuth2
- **Хостинг**: Vercel

## Локальний запуск

1. Встановіть залежності:
```bash
npm install
```

2. Налаштуйте Discord OAuth2:
   - Створіть додаток на [Discord Developer Portal](https://discord.com/developers/applications)
   - Скопіюйте Client ID та Client Secret
   - Оновіть `DISCORD_CLIENT_ID` та `DISCORD_CLIENT_SECRET` в `server.js`

3. Запустіть сервер:
```bash
npm start
```

4. Відкрийте http://localhost:3000

## Деплой на Vercel

1. Зареєструйтесь на [Vercel](https://vercel.com)
2. Встановіть Vercel CLI:
```bash
npm i -g vercel
```

3. Увійдіть в Vercel:
```bash
vercel login
```

4. Деплойте проект:
```bash
vercel
```

5. Налаштуйте змінні середовища в Vercel Dashboard:
   - `SESSION_SECRET` - секретний ключ для сесій
   - Оновіть `DISCORD_REDIRECT_URI` в коді на ваш Vercel URL

6. Оновіть Discord OAuth2 налаштування:
   - Додайте ваш Vercel URL в Redirect URIs
   - Оновіть `DISCORD_REDIRECT_URI` в коді

## Структура проекту

```
├── server.js          # Express сервер
├── index.html         # Головна сторінка
├── package.json       # Залежності
├── vercel.json        # Vercel конфігурація
├── asets/            # Зображення предметів
└── README.md         # Документація
```

## Особливі предмети

- **Galactic NFT** (Neon рідкість): Робить пітомця безсмертним, максимізує всі стати, збільшує XP
- Доступний тільки в маркетплейсі, не випадає з кейсів

## Ліцензія

MIT 
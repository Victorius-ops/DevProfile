
**DevProfile**

Персональное веб-приложение — портфолио и профиль разработчика, построенное на Next.js и TypeScript.

Демо: https://dev-profile-jplb.vercel.app

🛠 Стек технологий

• Фреймворк: Next.js (App Router)

• Язык: TypeScript

• Стилизация: CSS / PostCSS / Tailwind (папка styles/)

• Аутентификация и прокси: auth.ts, proxy.ts

• Деплой и контейнеризация: Vercel, Docker (Dockerfile)

📂 Структура проекта
``` bash
├── app/          # Маршруты и страницы приложения (App Router)
├── components/   # Переиспользуемые UI-компоненты
├── data/         # Статические данные для портфолио и проектов
├── lib/          # Вспомогательные функции и утилиты
├── public/       # Статические ассеты (изображения, иконки)
├── styles/       # Глобальные стили
├── types/        # TypeScript-интерфейсы и типы
├── auth.ts       # Конфигурация аутентификации
└── Dockerfile    # Инструкция для сборки Docker-образа
```


🚀 Локальный запуск

1. Клонируйте репозиторий:
```bash 
git clone https://github.com/Victorius-ops/DevProfile.git
cd DevProfile
```
Используйте код с осторожностью.
2. Установите зависимости:
```bash 
npm install 
 ```
3. Запустите сервер для разработки:
``` bash
npm run dev
```
4. Откройте http://localhost:3000 в браузере.

🐳 Запуск через Docker

```bash
docker build -t dev-profile 
docker run -p 3000:3000 dev-profile 
```


📄 Лицензия

Проект распространяется под лицензией Apache-2.0 (подробнее в файле LICENSE).

# PersonAPI — OOP TypeScript

Полноценное full-stack приложение с архитектурой routes → controllers.

---

## 📁 Структура проекта

```
Type/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   └── personController.ts   ← логика каждого эндпоинта
│   │   ├── routes/
│   │   │   └── personRoutes.ts       ← маршруты Express
│   │   ├── store.ts                  ← in-memory хранилище (массив)
│   │   ├── types.ts                  ← все TypeScript-интерфейсы
│   │   └── index.ts                  ← точка входа сервера
│   ├── package.json
│   └── tsconfig.json
│
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── api/
    │   │   └── index.ts              ← axios-вызовы к бэкенду
    │   ├── components/
    │   │   └── ResponseBox.tsx       ← компонент вывода ответа/ошибки
    │   ├── types/
    │   │   └── index.ts              ← TypeScript-интерфейсы
    │   ├── App.tsx                   ← главный компонент
    │   ├── App.css                   ← стили
    │   └── index.tsx                 ← точка входа React
    ├── package.json
    └── tsconfig.json
```

---

## 🚀 Установка и запуск

### 1. Бэкенд

```bash
cd Type/backend
npm install
npm run dev
```

Сервер запустится на **http://localhost:5000**

### 2. Фронтенд (в другом терминале)

```bash
cd Type/frontend
npm install
npm start
```

Откроется браузер на **http://localhost:3000**

---

## 🔌 Эндпоинты

| Метод | URL       | Тело запроса                          | Описание                                   |
|-------|-----------|---------------------------------------|--------------------------------------------|
| POST  | /sign     | `{ firstName: string }`               | Регистрирует имя, возвращает id             |
| POST  | /check    | `{ firstName: string }`               | Проверяет наличие имени, возвращает объект  |
| POST  | /create   | `{ firstName, lastName: string }`     | Добавляет фамилию или создаёт нового        |
| POST  | /pet      | `{ id: number, pet: string }`         | Добавляет питомца в массив пользователя     |
| POST  | /colors   | `{ id: number, colors: string[] }`    | Добавляет цвета в массив пользователя       |

---

## 🧠 Как это работает

### Бэкенд

- **store.ts** — один глобальный массив `people: Person[]` — всё хранится в памяти
- **types.ts** — строгие TypeScript-интерфейсы для всех запросов и ответов
- **controllers/personController.ts** — 5 функций, каждая типизирована через `Request<{}, ResponseType, BodyType>`
- **routes/personRoutes.ts** — Router Express подключает контроллеры к путям
- **index.ts** — настройка сервера: cors, json, подключение роутов

### Фронтенд

- **types/index.ts** — зеркало бэкендовых типов
- **api/index.ts** — все axios-вызовы в одном месте, строго типизированы
- **App.tsx** — useState для каждого эндпоинта (input + result + error), обработчики async/await
- **ResponseBox.tsx** — переиспользуемый компонент, показывает JSON или ошибку
- Ошибки извлекаются из `err.response.data.error` через `axios.isAxiosError()`

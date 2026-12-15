<p align="center">
  <img src="./assets/profile-banner.svg" alt="Илья Гажиенко — Frontend Developer" width="100%" />
</p>

**Middle Frontend Developer · React · TypeScript · Next.js · Redux Toolkit · Zustand**  
Открыт к удалённой и гибридной работе.

## Основные проекты

### 1. Сайт рецептов · работающий продукт

Развиваю магазин PDF-рецептов на Next.js и TypeScript. В мобильном каталоге добавил поиск по названию и категории, чтобы до нужного рецепта можно было добраться без прокрутки всего списка.

[Открыть каталог и попробовать поиск](https://www.olgagazhienko.ru/catalog) · Исходный код закрыт.

### 2. Dino Game · командный проект на React и TypeScript

В учебной команде был тимлидом. В своём PR реализовал переходы «Старт → Игра → Game Over» на Redux Toolkit. Игровой цикл запускается только во время игры, а при выходе останавливается и снимает обработчики. Это позволяет начать заново без второго запущенного цикла.

[**Сыграть в Dino Game**](https://dino-game-pi-black.vercel.app/game) · [Мой PR #26: игровой цикл](https://github.com/suetin/dino-game/pull/26) · [Командный PR: офлайн-режим](https://github.com/suetin/dino-game/pull/29)

### 3. Bookshelf · поиск книг с сохранением страницы

В каталоге на React и TypeScript исправлен возврат из карточки: поиск сохраняет запрос и номер страницы. Если открыть карточку по прямой ссылке, кнопка «Назад» ведёт к поиску. Возврат на вторую страницу покрыт тестом Playwright.

[**Попробовать поиск книг**](https://richbanker.github.io/Bookshelf/) · [Код](https://github.com/Richbanker/Bookshelf) · [PR #54: возврат на ту же страницу](https://github.com/Richbanker/Bookshelf/pull/54) · [PR #43: возврат по прямой ссылке](https://github.com/Richbanker/Bookshelf/pull/43)

**Сценарий в демо:** найдите «Лев Толстой», перейдите на вторую страницу, откройте книгу и нажмите «Назад». Вы вернётесь к тем же результатам на второй странице.

## Обо мне

Разрабатываю интерфейсы на React и TypeScript: проектирую состояние приложений, интегрирую REST API, создаю таблицы и визуализации. Работаю с существующим кодом, добавляю тесты и довожу изменения до выпуска.

## Технологии

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Next.js-111111?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white" alt="Zustand" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

**Frontend:** React 17–19, TypeScript, JavaScript, Next.js App Router, Redux Toolkit, RTK Query, Zustand, React Router.

**UI и данные:** HTML, CSS, Sass, Tailwind CSS, Bootstrap, Recharts, Canvas API, Leaflet, адаптивная вёрстка.

**Инженерная практика:** REST API, SSR, WebSocket, Service Worker, Vitest, Jest, Testing Library, Playwright, Vite, Webpack, Git, Docker, CI/CD.

### Ещё проекты с демо

| Проект | Что реализовано | Стек |
|---|---|---|
| **[Stellar Burger](https://github.com/Richbanker/react-burger)** · [Демо](https://richbanker.github.io/react-burger/) | Конструктор заказов, drag-and-drop, лента заказов, WebSocket, маршрутизация и тестирование пользовательских сценариев | React, TypeScript, Redux Toolkit, React DnD, Playwright |
| **[TypeScript Messenger](https://github.com/Richbanker/middle.messenger.praktikum.yandex)** · [Демо](https://richbanker.github.io/middle.messenger.praktikum.yandex/) | Мессенджер без фреймворка: собственная компонентная модель, EventBus, Router, HTTP и WebSocket; приватные сценарии требуют входа | TypeScript, Vite, Handlebars, WebSocket |
| **[PROGIS Map](https://github.com/Richbanker/PROGIS-Map)** · [Демо](https://richbanker.github.io/PROGIS-Map/) | Интерактивная карта с XYZ/WMS/WFS-слоями, GetFeatureInfo, GeoJSON и управлением порядком слоёв | React, TypeScript, Leaflet, Zustand, dnd-kit |
| **[DataGrid Designer](https://github.com/Richbanker/UI-BUILDER)** · [Демо](https://ui-builder-green.vercel.app/) | Визуальный конструктор таблиц: колонки, фильтры, сортировка и агрегации | React, TypeScript, CI |
| **[PulseBoard](https://github.com/Richbanker/pulseboard)** · [Демо](https://pulseboard-delta.vercel.app/) | Дашборд с потоком событий, графиками, состоянием подключения и адаптивным интерфейсом | React, TypeScript, Zustand, Recharts, WebSocket |
| **[MAX Chat](https://github.com/Richbanker/green-api-max-chat)** · **[Demo](https://richbanker.github.io/green-api-max-chat/)** | Адаптивный интерфейс личной переписки через GREEN-API MAX | React 19, TypeScript, Vite, REST API |

## Другие проекты

### Интерфейсы, дизайн-системы и визуализация

| Проект | Направление |
|---|---|
| [StyleLab](https://github.com/Richbanker/StyleLab) | Редактор дизайн-систем, интеграция с Figma API и Storybook |
| [Historical Dates](https://github.com/Richbanker/Historical-dates) · [Демо](https://richbanker.github.io/Historical-dates/) | Интерактивный временной блок по техническому заданию |
| [Z-score Line Chart](https://github.com/Richbanker/zscore-linechart) | Визуализация статистических данных |
| [Map Assist](https://github.com/Richbanker/map-assist) | Работа с картами, местами, фильтрами и избранным |
| [Amino Aligner](https://github.com/Richbanker/Amino-Aligner) | Визуализация аминокислотных последовательностей |

### Приложения и продуктовые прототипы

| Проект | Направление |
|---|---|
| [Finance Mini App](https://github.com/Richbanker/Finance-Mini-App) · [Демо](https://finance-mini-app.vercel.app/) | Учёт личных финансов и аналитика |
| [Good Deeds Calendar](https://github.com/Richbanker/good-deeds-calendar) | Telegram Mini App для календаря добрых дел |
| [DevGamify](https://github.com/Richbanker/DevGamify-) | Геймификация задач разработчика, XP, серии и достижения |
| [Game Inventory](https://github.com/Richbanker/game-inventory) · [Демо](https://richbanker.github.io/game-inventory/) | Управление игровым инвентарём и расчёт характеристик |
| [Auto Shop](https://github.com/Richbanker/autoshop) | Каталог автомобилей с сортировкой, пагинацией и URL-state |
| [Online Shop](https://github.com/Richbanker/online-shop) | Каталог, корзина, оформление и история заказов |

### Компоненты и управление состоянием

| Проект | Направление |
|---|---|
| [Parameter Editor](https://github.com/Richbanker/Parameter-Editor) | Drag-and-drop, история изменений, Zustand и валидация |
| [Param Editor](https://github.com/Richbanker/param-editor) | Типизированный React-компонент редактора параметров |
| [SPA Task Manager](https://github.com/Richbanker/SPA_TASK) | Управление задачами через Redux Toolkit |
| [Vue Todo](https://github.com/Richbanker/vue3-todo-vuex-ts) | Vue 3, TypeScript и Vuex |

## Что умею решать

- проектировать масштабируемые React-интерфейсы и состояние приложения;
- интегрировать REST API, WebSocket, платежи и внешние сервисы;
- создавать таблицы, фильтры, графики, карты и административные панели;
- переносить JavaScript-код на TypeScript и развивать legacy-проекты;
- настраивать SSR, Service Worker, CSP, тесты, Docker и CI/CD;
- вести командную разработку и отвечать за архитектурные решения.

## Сейчас в фокусе

- развитие production-магазина PDF-рецептов;
- завершение учебных проектов React Burger и TypeScript Messenger;
- развитие практики Next.js, SSR, тестирования и frontend-архитектуры;
- поиск позиции Middle / Middle+ Frontend Developer.

## English summary

Middle Frontend Developer building React and TypeScript applications. Experienced in state management, REST integrations, data visualization, SSR, testing, CI/CD and maintaining legacy code. Open to remote and hybrid frontend opportunities.

## Контакты

- GitHub: [github.com/Richbanker](https://github.com/Richbanker)
- Production-проект: [olgagazhienko.ru](https://www.olgagazhienko.ru)
- Все репозитории: [github.com/Richbanker?tab=repositories](https://github.com/Richbanker?tab=repositories)

<!-- profile-maintenance: 2026-09-28 -->

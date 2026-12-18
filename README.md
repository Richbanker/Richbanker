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

Пишу на React и TypeScript. В портфолио есть магазин на Next.js, командная игра на Canvas и проекты с поиском, картами и таблицами. Ниже можно открыть демо или посмотреть код.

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

## Ещё проекты с демо

| Проект | Что можно посмотреть | Стек |
|---|---|---|
| **[Stellar Burgers](https://github.com/Richbanker/react-burger)** · [Собрать бургер](https://richbanker.github.io/react-burger/) | Добавьте булку и начинку: сумма пересчитается. На телефоне работает кнопка «В бургер», на компьютере можно перетаскивать ингредиенты. | React, TypeScript, Redux Toolkit, React DnD, Playwright |
| **[TypeScript Messenger](https://github.com/Richbanker/middle.messenger.praktikum.yandex)** · [Учебное демо](https://richbanker.github.io/middle.messenger.praktikum.yandex/) | Чат без React: собственные компоненты и маршрутизация. В демо можно проверить формы и локальный чат на вымышленных данных, без настоящего аккаунта. | TypeScript, Vite, Handlebars |
| **[PROGIS Map](https://github.com/Richbanker/PROGIS-Map)** · [Открыть карту](https://richbanker.github.io/PROGIS-Map/) | Включите и выключите слой OpenStreetMap. Проект также поддерживает WMS, WFS, GeoJSON и изменение порядка слоёв. | React, TypeScript, Leaflet, Zustand, dnd-kit |
| **[DataGrid Designer](https://github.com/Richbanker/UI-BUILDER)** · [Настроить таблицу](https://ui-builder-green.vercel.app/) | Найдите строку, отсортируйте столбец, скройте его и верните через настройки. | React, TypeScript |
| **[PulseBoard](https://github.com/Richbanker/pulseboard)** · [Посмотреть график](https://pulseboard-delta.vercel.app/) | График обновляется по мере поступления событий. В открытом демо поток симулируется, рядом виден статус подключения. | React, TypeScript, Zustand, Recharts, WebSocket |
| **[MAX Chat](https://github.com/Richbanker/green-api-max-chat)** · [Демо: требуется GREEN-API](https://richbanker.github.io/green-api-max-chat/) | Интерфейс личной переписки в MAX. Без данных инстанса доступна форма подключения. | React, TypeScript, Vite, REST API |

## Другие проекты

### Интерфейсы и визуализация

| Проект | Что делает |
|---|---|
| [StyleLab](https://github.com/Richbanker/StyleLab) | Импортирует компоненты через Figma API и позволяет редактировать их стили; документация компонентов в Storybook. |
| [Historical Dates](https://github.com/Richbanker/Historical-dates/) · [Открыть шкалу времени](https://richbanker.github.io/Historical-dates/) | Переключайте темы, например кино и космос, и листайте события внутри выбранной темы. |
| [Z-score Line Chart](https://github.com/Richbanker/zscore-linechart) · [Открыть график](https://zscore-linechart.vercel.app/) | Сравнивает UV и PV по семи страницам. Красные точки отмечают отклонения более чем на одно стандартное отклонение от среднего ряда. |
| [Map Assist](https://github.com/Richbanker/map-assist) · [Открыть карту](https://map-assist.vercel.app/) | Найдите «кофе»: список мест рядом с картой отфильтруется по запросу. |
| [Amino Aligner](https://github.com/Richbanker/Amino-Aligner) | Показывает две аминокислотные последовательности одинаковой длины и подсвечивает различия. |

### Приложения

| Проект | Что делает |
|---|---|
| [Finance Mini App](https://github.com/Richbanker/Finance-Mini-App) · [Открыть журнал](https://finance-mini-app.vercel.app/) | Добавьте доход или расход: баланс пересчитается, а запись появится в списке. Есть фильтры по операциям. |
| [Good Deeds Calendar](https://github.com/Richbanker/good-deeds-calendar) | В календаре можно отметить поступок, выбрать эмодзи и сохранить запись на устройстве. Проект рассчитан на Telegram Mini Apps. |
| [DevGamify](https://github.com/Richbanker/DevGamify-) · [Открыть квесты](https://dev-gamify.vercel.app/) | Добавьте свой квест на день или неделю. На панели видны опыт, уровень и серия активных дней. |
| [Game Inventory](https://github.com/Richbanker/game-inventory) · [Открыть инвентарь](https://richbanker.github.io/game-inventory/) | Добавьте предмет и измените его количество: инвентарь сохранится после перезагрузки. |
| [AutoShop](https://github.com/Richbanker/autoshop) · [Открыть каталог авто](https://autoshop-azure.vercel.app/) | Сортировка и номер страницы сохраняются в ссылке. Сейчас демо показывает примерные данные, продаж нет. |
| [Online Shop](https://github.com/Richbanker/online-shop) · [Открыть каталог товаров](https://online-shop-delta-gilt.vercel.app/) | Можно выбрать категорию, отсортировать товары и собрать корзину. Реальных покупок в демо нет. |

### Редакторы и списки задач

| Проект | Что делает |
|---|---|
| [Parameter Editor](https://github.com/Richbanker/Parameter-Editor) | Редактирует параметры модели: строки можно перетаскивать, изменения отменять и повторять. |
| [Param Editor](https://github.com/Richbanker/param-editor) | Компонент по ТЗ: строит поля по списку параметров, а `getModel()` возвращает модель с изменёнными значениями. |
| [SPA Task Manager](https://github.com/Richbanker/SPA_TASK) | Хранит задачи в Redux Toolkit и сортирует их по дате или приоритету. |
| [Vue Todo](https://github.com/Richbanker/vue3-todo-vuex-ts) · [Открыть список задач](https://vue3-todo-vuex-ts.vercel.app/) | Добавьте задачу, отметьте её выполненной и переключите фильтр. Список хранится в Vuex. |

## English summary

Frontend developer focused on React and TypeScript. My portfolio includes a Next.js recipe store, a team-built Canvas game, and apps for search, maps and data tables. I’m open to remote and hybrid work.

## Контакты

- GitHub: [github.com/Richbanker](https://github.com/Richbanker)
- Production-проект: [olgagazhienko.ru](https://www.olgagazhienko.ru)
- Все репозитории: [github.com/Richbanker?tab=repositories](https://github.com/Richbanker?tab=repositories)

<!-- profile-maintenance: 2026-09-28 -->

my-nuxt-app/
├── app/
│   ├── components/        # Глобальные компоненты UI
│   ├── composables/       # Глобальные composables
│   ├── plugins/           # Глобальные плагины
│   ├── styles/            # Глобальные стили и переменные SCSS
│   └── config/            # Конфиги (например, theme config)
├── shared/
│   ├── components/        # Переиспользуемые независимые UI-компоненты
│   ├── composables/       # Утилитарные функции и hooks
│   └── utils/             # Вспомогательные утилиты (например, дата, форматирование)
├── pages/                 # Страницы (маршруты)
├── layouts/               # Лейауты для страниц
├── server/                # API и серверный код
├── stores/                # Pinia-хранилище
├── nuxt.config.ts
└── package.json

# SCSS Темизация через CSS-переменные

![file_000000005414620a8257717c214d3390](https://github.com/user-attachments/assets/b3b4aecd-dc0e-4b17-87c7-6240d170b2d4)

---

## 🎨 Цветовые темы

### :root — Светлая тема

```css
:root {
  /* Цвета */
  --color-background: #ffffff;
  --color-surface: #f5f5f5;
  --color-text: #111111;
  --color-text-secondary: #4b4b4b;
  --color-primary: #1e1e1e;
  --color-accent: #6366f1;
  --color-border: #e0e0e0;

  /* Типографика */
  --font-family-base: 'Inter', sans-serif;
  --font-size-base: 1rem;
  --font-size-h1: 2.5rem;
  --font-size-h2: 2rem;
  --font-size-h3: 1.5rem;
  --font-size-small: 0.875rem;

  /* Отступы и размеры */
  --spacing-xs: 0.5rem;
  --spacing-sm: 1rem;
  --spacing-md: 2rem;
  --spacing-lg: 4rem;

  /* Скругления и тени */
  --radius-base: 0.5rem;
  --shadow-base: 0 4px 12px rgba(0, 0, 0, 0.05);
  --transition-base: 0.2s ease-in-out;
}
```

---

### [data-theme="dark"] — Тёмная тема

```css
[data-theme="dark"] {
  --color-background: #0f0f0f;
  --color-surface: #1c1c1c;
  --color-text: #f0f0f0;
  --color-text-secondary: #a5a5a5;
  --color-primary: #ffffff;
  --color-accent: #818cf8;
  --color-border: #2a2a2a;

  --shadow-base: 0 4px 12px rgba(0, 0, 0, 0.3);
}
```

---

## 🧩 Использование CSS-переменных в компонентах

#### Кнопка
```css
.button {
  background-color: var(--color-primary);
  color: var(--color-background);
  padding: var(--spacing-xs) var(--spacing-sm);
  border-radius: var(--radius-base);
  font-family: var(--font-family-base);
  font-size: var(--font-size-base);
  transition: background-color var(--transition-base);
}
```

#### Карточка
```css
.card {
  background-color: var(--color-surface);
  box-shadow: var(--shadow-base);
  padding: var(--spacing-md);
  border-radius: var(--radius-base);
  border: 1px solid var(--color-border);
  color: var(--color-text);
}
```

#### Заголовок
```css
.hero h1 {
  font-size: var(--font-size-h1);
  font-family: var(--font-family-base);
  color: var(--color-text);
}
```

---

## 📁 Структура файлов SCSS

```
assets/styles/
│
├── abstracts/
│   ├── _variables.scss       // CSS-переменные по темам
│   ├── _mixins.scss          // Миксины (в т.ч. доступ к переменным)
│
├── base/
│   ├── _reset.scss
│   ├── _typography.scss
│   ├── _theme.scss           // Тема через data-theme
│
├── components/
│   ├── _button.scss
│   ├── _card.scss
│
├── main.scss                 // Главный SCSS-файл
```

---

## 1. abstracts/_variables.scss

```scss
:root {
  --color-background: #ffffff;
  --color-surface: #f5f5f5;
  --color-text: #111111;
  --color-text-secondary: #4b4b4b;
  --color-primary: #1e1e1e;
  --color-accent: #6366f1;
  --color-border: #e0e0e0;

  --font-family-base: 'Inter', sans-serif;
  --font-size-base: 1rem;
  --font-size-h1: 2.5rem;
  --spacing-sm: 1rem;
  --radius-base: 0.5rem;
  --shadow-base: 0 4px 12px rgba(0, 0, 0, 0.05);
}

[data-theme="dark"] {
  --color-background: #0f0f0f;
  --color-surface: #1c1c1c;
  --color-text: #f0f0f0;
  --color-text-secondary: #a5a5a5;
  --color-primary: #ffffff;
  --color-accent: #818cf8;
  --color-border: #2a2a2a;

  --shadow-base: 0 4px 12px rgba(0, 0, 0, 0.3);
}
```

---

## 2. abstracts/_mixins.scss

```scss
@mixin themed($property, $var-name) {
  #{$property}: var(--#{$var-name});
}
```

---

## 3. base/_theme.scss

```scss
@import "../abstracts/variables";
@import "../abstracts/mixins";

// Тестовая глобальная стилизация
body {
  @include themed(background-color, color-background);
  @include themed(color, color-text);
  font-family: var(--font-family-base);
}
```

---

## 4. components/_button.scss

```scss
.button {
  @include themed(background-color, color-primary);
  @include themed(color, color-background);
  border-radius: var(--radius-base);
  padding: var(--spacing-sm);
  font-family: var(--font-family-base);
  transition: background-color 0.2s ease-in-out;
}
```

---

## 5. main.scss

```scss
@import "base/reset";
@import "base/typography";
@import "base/theme";
@import "components/button";
@import "components/card";
```

---

## 6. Переключение темы через JS (например, Nuxt 3)

```js
const toggleTheme = () => {
  const current = document.documentElement.getAttribute('data-theme');
  const next = current === 'dark' ? 'light' : 'dark';
  document.documentElement.setAttribute('data-theme', next);
};
```

---

> Используйте эту структуру для удобной и расширяемой поддержки тем с помощью CSS-переменных и SCSS в ваших проектах.

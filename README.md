# 🚀 Driver.js Demo

Демонстрационный сайт для библиотеки Driver.js - легковесного JavaScript движка для создания интерактивных туров по веб-странице.

## ✨ Особенности

- 🎯 **Spotlight элементы** - фокус на конкретных элементах
- 💬 **Popover контент** - заголовки, описания, кастомные кнопки
- 🔄 **Многошаговые туры** - упорядоченные пошаговые экскурсии
- ♿ **Доступность** - навигация с клавиатуры и ARIA-совместимость

## 🛠️ Технологии

- **HTML5** - семантическая разметка
- **CSS3** - современные стили и анимации
- **Vanilla JavaScript** - чистый JS без фреймворков
- **Driver.js** - библиотека для создания туров
- **SVG** - векторные иконки

## 🚀 Запуск

1. Клонируйте репозиторий:
```bash
git clone https://github.com/ваш-username/driver-js-demo.git
cd driver-js-demo
```

2. Запустите локальный сервер:
```bash
# Python 3
python3 -m http.server 8000

# Или Python 2
python -m SimpleHTTPServer 8000

# Или с помощью Node.js (если установлен)
npx serve .
```

3. Откройте браузер: `http://localhost:8000`

## 📁 Структура проекта

```
driver-js-demo/
├── main.html          # Основной HTML файл
├── driver.svg         # SVG иконка водителя
├── star.svg          # SVG иконка звезды
├── arrow.svg         # SVG иконка стрелки
├── thumbs.svg        # SVG иконка большого пальца
├── README.md         # Документация
└── .gitignore        # Git ignore файл
```

## 🎮 Использование

### Основные функции:

- **"Show Demo Tour"** - запускает полный тур по странице
- **"Highlight one"** - подсвечивает один элемент
- **Авто-старт** - тур запускается автоматически при первом посещении

### Настройки:

- Тур можно отключить кнопкой "Don't show again"
- Настройки сохраняются в localStorage
- Полностью адаптивный дизайн

## 📚 Документация Driver.js

- [Официальный сайт](https://driverjs.com/)
- [GitHub репозиторий](https://github.com/kamranahmedse/driver.js)
- [NPM пакет](https://www.npmjs.com/package/driver.js)

## 🤝 Вклад в проект

1. Fork репозитория
2. Создайте feature branch (`git checkout -b feature/amazing-feature`)
3. Commit изменения (`git commit -m 'Add amazing feature'`)
4. Push в branch (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

## 📄 Лицензия

Этот проект распространяется под лицензией MIT. См. файл `LICENSE` для подробностей.

## 👨‍💻 Автор

Создано с ❤️ для демонстрации возможностей Driver.js

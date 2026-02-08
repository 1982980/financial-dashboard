# Financial Report Dashboard

Статический дашборд для финансовой диагностики бизнеса. Готов для публикации на GitHub Pages.

## Структура проекта

```
financial_report/
├── index.html
└── assets/
    ├── css/
    │   └── main.css
    └── pdf/
        └── PDF_STYLES_PATCH.css
```

## Локальный запуск

Откройте `index.html` в браузере.

## GitHub Pages

1. Создайте репозиторий `financial_report`.
2. Загрузите содержимое этой папки в корень репозитория.
3. В GitHub: Settings → Pages → Source: `Deploy from a branch`.
4. Выберите ветку (например, `main`) и папку `/root`.
5. Сохраните — страница станет доступна через несколько минут.

## Настройка

- Основные стили: `assets/css/main.css`.
- PDF-стили: `assets/pdf/PDF_STYLES_PATCH.css`.
- Логика и разметка: `index.html`.

Если нужно вынести/подключить другие ассеты — добавляйте их в `assets/`.

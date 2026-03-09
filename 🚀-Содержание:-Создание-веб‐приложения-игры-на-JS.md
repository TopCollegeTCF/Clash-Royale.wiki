<details> <summary><strong>📁 Часть 1: Подготовка проекта</strong></summary>

[![Итерация 1 - Готова](https://img.shields.io/badge/Итерация_1-Основы_Git,_canvas,_первый_рисунок-d8a903?style=for-the-badge)](##-итерация-1-canvas)

# Подготавливаем личное пространство для разработки в своей команде

> [!TIP]
> "Весь наш код будет жить в этом репозитории.
> <br>
> Даже если вы работаете в `fork` - копии, 
> <br>
> все равно изменения будут фиксироваться здесь.
> <br>
> Давайте разберём, как мы будем работать:"

> **Ветки:**
> - `main` — это наша "золотая" ветка. Здесь только идеальный, оттестированный код. Никто не коммитит сюда напрямую.
> - `develop` — ветка разработки. Сюда сливаются все новые фичи.
> - `feature/название` — ваши личные ветки. От каждой задачи — своя ветка.
>
> **Процесс:**
> 1. Вы берёте задачу (issue)
> 2. Создаёте ветку от `develop`: `feature_что-делаем`
> 3. Пишете код
> 4. Открываете Pull Request в `develop`
> 5. Другой разработчик (не из вашей команды) проверяет код
> 6. Я (ментор) смотрю и мёржу

> [!IMPORTANT]
> **Переходим по ссылке для подробностей первого задания**
> [➡️ Цели для команд - Этап 1 ](https://github.com/TopCollegeTCF/Clash-Royale/wiki/%F0%9F%93%8B-%D0%A6%D0%B5%D0%BB%D0%B8-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-%D0%BF%D0%BE-%D1%8D%D1%82%D0%B0%D0%BF%D0%B0%D0%BC-%D0%B4%D0%BB%D1%8F-%D0%B2%D1%81%D0%B5%D1%85-%D0%BD%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B9-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8)
</details>

<details> <summary><strong>📁 Часть 2: Работа с рендерингом</strong></summary>

[![Итерация 2 - Готова](https://img.shields.io/badge/Итерация_2-Работа_с_Canvas_рендеринг-c435aa?style=for-the-badge)](##-итерация-2-работа_с_canvas)

### Как работает canvas на минималках? : Разбираем общий пример

```html
<canvas id="gameCanvas" width="800" height="600" style="border:1px solid black;"></canvas>
<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    
    // Круг
    ctx.fillStyle = 'red';
    ctx.beginPath();
    ctx.arc(100, 100, 30, 0, 2 * Math.PI);
    ctx.fill();
    
    // Прямоугольник
    ctx.fillStyle = 'blue';
    ctx.fillRect(200, 100, 50, 50);
    
    // Линия
    ctx.strokeStyle = 'green';
    ctx.lineWidth = 3;
    ctx.beginPath();
    ctx.moveTo(300, 100);
    ctx.lineTo(400, 200);
    ctx.stroke();
</script>
```

## 📋 Порядок работы для каждого участника

### Шаг 1: Обновить develop


### Шаг 2: Создать свою ветку


### Шаг 3: Написать код
- Открыть нужный файл в `js/`
- Добавить свою функцию с `window.`
- Сохранить файл

### Шаг 4: Проверить локально
- Открыть `index.html` в браузере
- Открыть консоль (F12)
- Временно добавить вызов функции в консоли для проверки:
  ```javascript
  drawYourFunction(ctx, 400, 300);
  ```

### Шаг 5: Закоммитить

### Шаг 6: Запушить и открыть PR
- Зайти на GitHub
- Открыть Pull Request
- Заполнить описание
- Назначить ревьювера

---

## ✅ Готово, если?
- [ ] Все функции работают вместе
- [ ] В консоли нет ошибок
- [ ] На canvas отображается полная сцена

> [➡️ Цели для команд - Этап 2 ](https://github.com/TopCollegeTCF/Clash-Royale/wiki/%F0%9F%93%8B-%D0%A6%D0%B5%D0%BB%D0%B8-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-%D0%BF%D0%BE-%D1%8D%D1%82%D0%B0%D0%BF%D0%B0%D0%BC-%D0%B4%D0%BB%D1%8F-%D0%B2%D1%81%D0%B5%D1%85-%D0%BD%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B9-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8)

</details>
<!-- Разделитель -->
![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)

> [!NOTE]
> Обновлено 19.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.6-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![refactoring](https://img.shields.io/badge/refactoring-structure-purple)

> [!IMPORTANT]
> **Перед началом работы:**
> 1. Мы перераспределяемся на 3 команды вместо 6 (как прежде) - Core (ai & core), View (graphics & ui), State (qa & state).
> 2. Освежите взгляд на проект, зафиксируйте в issue своего fork файлы и классы которые относятся к вашей команде.
> 3. Убедитесь, что все изображения существуют в папке `assets/`
> 4. Добавьте отсутствующий файл `assets/images/towers/king-enemy-tower.png`


<details> <summary><strong>📁 Часть 6: Улучшения геймплея </strong></summary>


---

## 🎮 **Команда State & UI** (Отвечает за логику выбора карт, спавн, расход эликсира и пополнение руки)

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: Рефакторинг UI - выбор карты по клику**

**Файл:** `js/ui/ui.js`

```javascript
// ============================================================
// ui.js - Обработка пользовательского ввода (ОБНОВЛЕНО)
// ============================================================

class UI {
    constructor(canvas, gameState, deck) {
        this.canvas = canvas;
        this.gameState = gameState;
        this.deck = deck;
        this.selectedCardIndex = 0;
        this.setupEventListeners();
        this.setupResetButton();
        this.isPlacingMode = false; // Режим размещения юнита
    }
    
    setupEventListeners() {
        // Клик по канвасу для призыва юнита (ТОЛЬКО если выбран активный режим)
        this.canvas.addEventListener('click', (e) => {
            if (!this.gameState.isActive) return;
            
            // Если не в режиме размещения - ничего не делаем
            if (!this.isPlacingMode) return;
            
            const rect = this.canvas.getBoundingClientRect();
            const scaleX = this.canvas.width / rect.width;
            const scaleY = this.canvas.height / rect.height;
            
            const canvasX = (e.clientX - rect.left) * scaleX;
            const canvasY = (e.clientY - rect.top) * scaleY;
            
            // Проверяем, что клик на нижней половине (игрок может ставить только на своей стороне)
            if (canvasY > window.CONFIG.GAME.height / 2) {
                this.deployAtPosition(canvasX, canvasY);
            }
        });
        
        // Убираем старую обработку цифр, теперь выбор через клик по картам
        // Карты теперь кликабельны на canvas
    }
    
    // Новый метод: обработка клика по карте в руке
    handleCardClick(index, card) {
        if (!this.gameState.isActive) return;
        
        // Проверяем, хватает ли эликсира
        if (!this.gameState.canDeploy(card.cost)) {
            console.log(`❌ Не хватает эликсира! Нужно ${card.cost}, есть ${Math.floor(this.gameState.elixir)}`);
            // Визуальная обратная связь
            if (window.Effects) {
                window.Effects.screenFlash('255,0,0', 0.2);
            }
            return;
        }
        
        // Выбираем карту и активируем режим размещения
        this.selectedCardIndex = this.deck.hand.indexOf(card);
        this.isPlacingMode = true;
        this.gameState.selectedCardIndex = this.selectedCardIndex;
        
        // Визуальная обратная связь - подсветка карты в graphics.js
        
        console.log(`🃏 Выбрана карта ${card.name} (${card.cost}⚡). Кликните на арене для призыва.`);
        
        // Сброс режима размещения через 5 секунд
        if (this.placementTimeout) clearTimeout(this.placementTimeout);
        this.placementTimeout = setTimeout(() => {
            this.isPlacingMode = false;
            console.log('⏰ Режим размещения отменен');
        }, 5000);
    }
    
    setupResetButton() {
        const btnReset = document.getElementById('btnReset');
        if (btnReset) {
            btnReset.onclick = () => {
                this.gameState.startBattle();
                if (this.deck) this.deck.resetCycle();
                this.selectedCardIndex = 0;
                this.isPlacingMode = false;
                console.log('🔄 Новая битва!');
            };
        }
    }
    
    deployAtPosition(x, y) {
        const card = this.deck.getCard(this.selectedCardIndex);
        if (!card) {
            console.log('❌ Нет карты в этой позиции');
            this.isPlacingMode = false;
            return;
        }
        
        if (!this.gameState.canDeploy(card.cost)) {
            console.log(`❌ Не хватает эликсира! Нужно ${card.cost}, есть ${Math.floor(this.gameState.elixir)}`);
            this.isPlacingMode = false;
            return;
        }
        
        // Определяем дорожку по позиции X
        const lane = x < window.CONFIG.GAME.width / 2 ? 'left' : 'right';
        
        // Корректируем Y для правильного положения на дорожке
        let finalY = y;
        if (lane === 'left') {
            finalY = Math.max(window.CONFIG.GAME.height / 2 + 50, Math.min(window.CONFIG.GAME.height - 100, y));
        } else {
            finalY = Math.max(window.CONFIG.GAME.height / 2 + 50, Math.min(window.CONFIG.GAME.height - 100, y));
        }
        
        // Создаем юнита
        const unit = new Unit(
            x, finalY, 
            card.unitType, 
            true,  // isPlayer
            lane,
            card  // ссылка на карту
        );
        
        if (this.gameState.deployUnit(unit)) {
            // Используем карту (удаляем из руки, добавляем в конец колоды)
            this.deck.useCard(this.selectedCardIndex);
            
            // Выходим из режима размещения
            this.isPlacingMode = false;
            if (this.placementTimeout) clearTimeout(this.placementTimeout);
            
            if (window.SoundFX) window.SoundFX.playDeploy();
            console.log(`✅ Призван ${card.name} (${card.cost}⚡) на ${lane} дорожку`);
        } else {
            this.isPlacingMode = false;
        }
    }
    
    updateSelectedCard(index) {
        this.selectedCardIndex = index;
        if (this.gameState) {
            this.gameState.selectedCardIndex = index;
        }
    }
    
    // Новый метод для отмены режима размещения
    cancelPlacement() {
        this.isPlacingMode = false;
        if (this.placementTimeout) clearTimeout(this.placementTimeout);
        console.log('❌ Режим размещения отменен');
    }
}

window.UI = null;
```

---

### **Задача 2: Добавление метода в Deck для автоматического пополнения руки**

**Файл:** `js/classes/deck.js` (добавить метод)

```javascript
// Добавить в класс Deck:

/**
 * Проверяет и пополняет руку до нужного размера
 */
refillHand() {
    while (this.hand.length < this.handSize && (this.allCards.length > 0 || this.discardPile.length > 0)) {
        if (this.allCards.length === 0 && this.discardPile.length > 0) {
            // Перемешиваем сброс в колоду
            this.allCards = [...this.discardPile];
            this.discardPile = [];
            this.shuffle();
        }
        
        if (this.allCards.length > 0) {
            this.hand.push(this.allCards.shift());
        }
    }
}

/**
 * Обновленный метод useCard с автоматическим добором
 */
useCard(index) {
    if (index < 0 || index >= this.hand.length) return false;
    
    const usedCard = this.hand[index];
    
    // Удаляем из руки
    this.hand.splice(index, 1);
    
    // Добавляем в сброс
    this.discardPile.push(usedCard);
    
    // Автоматически добираем новую карту
    this.refillHand();
    
    return true;
}
```

---

### **Задача 3: Обновление GameState для отслеживания выбранной карты**

**Файл:** `js/state/state.js` (добавить в конструктор)

```javascript
// Добавить в конструктор GameState:
this.selectedCard = null; // Выбранная карта для размещения

// Добавить методы:
selectCard(card) {
    this.selectedCard = card;
}

clearSelectedCard() {
    this.selectedCard = null;
}
```

---

### **Задача 4: Обновление Graphics для отрисовки кликабельных карт**

**Файл:** `js/graphics/graphics.js` (обновить метод drawUI)

```javascript
// Обновить метод drawUI:
drawUI(gameState, deck, selectedCardIndex, ui) {
    // Эликсир бар
    const elixirPercent = gameState.elixir / window.CONFIG.GAME.maxElixir;
    this.ctx.fillStyle = '#2c1a0e';
    this.ctx.fillRect(15, 10, 220, 22);
    this.ctx.fillStyle = '#d13aff';
    this.ctx.fillRect(15, 10, 220 * elixirPercent, 22);
    
    this.ctx.fillStyle = 'white';
    this.ctx.font = 'bold 18px monospace';
    this.ctx.fillText(`⚡ ${Math.floor(gameState.elixir)}/${window.CONFIG.GAME.maxElixir}`, 25, 28);
    
    // Отрисовка карт в руке
    if (deck && deck.hand) {
        const cardWidth = 70;
        const cardHeight = 90;
        const startX = window.CONFIG.GAME.width / 2 - (cardWidth * deck.hand.length) / 2;
        const startY = window.CONFIG.GAME.height - 100;
        
        // Сохраняем области карт для обработки кликов
        const cardAreas = [];
        
        for (let i = 0; i < deck.hand.length; i++) {
            const card = deck.hand[i];
            const x = startX + i * (cardWidth + 10);
            const isSelected = (ui && ui.isPlacingMode && ui.selectedCardIndex === i);
            const canAfford = gameState.elixir >= card.cost;
            
            // Рамка карты
            this.ctx.fillStyle = isSelected ? '#ffd700' : '#333';
            this.ctx.fillRect(x - 3, startY - 3, cardWidth + 6, cardHeight + 6);
            
            // Фон карты
            this.ctx.fillStyle = canAfford ? '#1a1a2e' : '#2a2a3e';
            this.ctx.fillRect(x, startY, cardWidth, cardHeight);
            
            // Если не хватает эликсира - затемнение
            if (!canAfford) {
                this.ctx.fillStyle = 'rgba(0,0,0,0.5)';
                this.ctx.fillRect(x, startY, cardWidth, cardHeight);
            }
            
            // Иконка юнита на карте
            this.drawImage(card.unitType, x + cardWidth/2 - 15, startY + 15, 30, 30);
            
            // Стоимость
            this.ctx.fillStyle = canAfford ? '#4eff6e' : '#ff6666';
            this.ctx.font = 'bold 16px monospace';
            this.ctx.fillText(`⚡${card.cost}`, x + 5, startY + 25);
            
            // Название
            this.ctx.fillStyle = '#ffd700';
            this.ctx.font = '10px monospace';
            this.ctx.fillText(card.name, x + cardWidth/2 - 20, startY + 65);
            
            // Сохраняем область для клика
            cardAreas.push({ x, y: startY, width: cardWidth, height: cardHeight, card, index: i });
        }
        
        // Сохраняем области карт в глобальный объект для обработки кликов
        this.lastCardAreas = cardAreas;
    }
}

// Добавить метод для получения областей карт:
getCardAreas() {
    return this.lastCardAreas || [];
}
```

---

### **Задача 5: Обновление main.js для обработки кликов по картам**

**Файл:** `js/main.js` (обновить)

```javascript
// Добавить обработчик кликов по картам в DOMContentLoaded:

// Обработка кликов по картам
canvas.addEventListener('click', (e) => {
    if (!core.gameState.isActive) return;
    
    const rect = canvas.getBoundingClientRect();
    const scaleX = canvas.width / rect.width;
    const scaleY = canvas.height / rect.height;
    
    const clickX = (e.clientX - rect.left) * scaleX;
    const clickY = (e.clientY - rect.top) * scaleY;
    
    // Проверяем клик по картам
    const cardAreas = core.graphics.getCardAreas();
    for (let area of cardAreas) {
        if (clickX >= area.x && clickX <= area.x + area.width &&
            clickY >= area.y && clickY <= area.y + area.height) {
            // Клик по карте
            core.ui.handleCardClick(area.index, area.card);
            e.stopPropagation();
            return;
        }
    }
    
    // Если не кликнули по карте, передаем в UI для размещения
    // UI сам проверит режим размещения
    const fakeEvent = { clientX: e.clientX, clientY: e.clientY };
    const fakeMouseEvent = new MouseEvent('click', fakeEvent);
    canvas.dispatchEvent(fakeMouseEvent);
});
```

</details>

---

## 🎨 **Команда View** (Отвечает за графику: дорожки, река, башни противника)

<details>
<summary><strong>📁 Развернуть задание для команды Graphics</strong></summary>

### **Задача 1: Исправление отрисовки арены (дорожки и река)**

**Файл:** `js/graphics/graphics.js` (обновить метод drawArena)

```javascript
/**
 * Рисует игровое поле с правильными дорожками к башням
 * Структура:
 * - Левая дорожка: от левой башни игрока к левой башне врага
 * - Правая дорожка: от правой башни игрока к правой башне врага
 * - Река: горизонтальная полоса в центре, пересекающая обе дорожки
 */
drawArena() {
    const width = window.CONFIG.GAME.width;
    const height = window.CONFIG.GAME.height;
    const centerY = height / 2;
    
    // 1. Фон - трава
    this.drawTiledImage('grass', 0, 0, width, height, 50, 50);
    
    // 2. Левая дорожка (от левой башни игрока к левой башне врага)
    const leftPath = {
        startX: 150, startY: 450,  // левая башня игрока
        endX: 150, endY: 150       // левая башня врага
    };
    this.drawPath(leftPath.startX, leftPath.startY, leftPath.endX, leftPath.endY, 60);
    
    // 3. Правая дорожка (от правой башни игрока к правой башне врага)
    const rightPath = {
        startX: 750, startY: 450,  // правая башня игрока
        endX: 750, endY: 150       // правая башня врага
    };
    this.drawPath(rightPath.startX, rightPath.startY, rightPath.endX, rightPath.endY, 60);
    
    // 4. Центральная дорожка к королевской башне (опционально)
    const kingPath = {
        startX: 450, startY: 500,  // королевская башня игрока
        endX: 450, endY: 100       // королевская башня врага
    };
    this.drawPath(kingPath.startX, kingPath.startY, kingPath.endX, kingPath.endY, 50);
    
    // 5. Река (пересекает дорожки в центре)
    this.drawRiver();
}

/**
 * Рисует дорожку между двумя точками
 * @param {number} startX - Начальная X
 * @param {number} startY - Начальная Y
 * @param {number} endX - Конечная X
 * @param {number} endY - Конечная Y
 * @param {number} width - Ширина дорожки
 */
drawPath(startX, startY, endX, endY, width) {
    // Сохраняем контекст
    this.ctx.save();
    
    // Вычисляем угол поворота
    const dx = endX - startX;
    const dy = endY - startY;
    const angle = Math.atan2(dy, dx);
    const length = Math.hypot(dx, dy);
    
    // Поворачиваем и рисуем
    this.ctx.translate(startX, startY);
    this.ctx.rotate(angle);
    
    // Рисуем путь с текстурой
    this.drawTiledImage('path', 0, -width/2, length, width, 50, 50);
    
    // Восстанавливаем контекст
    this.ctx.restore();
}

/**
 * Рисует реку, пересекающую дорожки
 */
drawRiver() {
    const width = window.CONFIG.GAME.width;
    const centerY = window.CONFIG.GAME.height / 2;
    const riverWidth = 25;
    
    // Река - горизонтальная полоса через всю арену
    this.drawTiledImage('river', 0, centerY - riverWidth/2, width, riverWidth, 50, riverWidth);
    
    // Добавляем эффект воды (блики)
    this.ctx.fillStyle = 'rgba(100, 200, 255, 0.3)';
    for (let i = 0; i < 10; i++) {
        this.ctx.fillRect(
            50 + i * 80, 
            centerY - 5 + Math.sin(Date.now() / 1000 + i) * 3, 
            40, 
            4
        );
    }
}
```

---

### **Задача 2: Добавление изображения королевской башни врага**

**Файл:** `js/graphics/graphics.js` (обновить метод drawKingTower)

```javascript
/**
 * Рисует башню короля (центральную башню)
 * @param {Object} tower - Объект башни со свойствами x, y, hp, maxHp
 * @param {boolean} isPlayer - true для башни игрока, false для врага
 */
drawKingTower(tower, isPlayer = true) {
    const imgKey = isPlayer ? 'kingTower' : 'kingEnemyTower';
    this.drawImage(imgKey, tower.x - 40, tower.y - 50, 80, 90);
    
    const percent = tower.hp / tower.maxHp;
    this.ctx.fillStyle = '#aa2e2e';
    this.ctx.fillRect(tower.x - 35, tower.y - 60, 70, 6);
    this.ctx.fillStyle = '#4eff6e';
    this.ctx.fillRect(tower.x - 35, tower.y - 60, 70 * percent, 6);
    
    this.ctx.fillStyle = 'white';
    this.ctx.font = 'bold 10px monospace';
    this.ctx.fillText(`❤️ ${Math.floor(tower.hp)}`, tower.x - 20, tower.y - 63);
}
```

---

### **Задача 3: Обновление конфигурации для новой картинки**

**Файл:** `js/config/config.js` (добавить в IMAGES)

```javascript
IMAGES: {
    // ... существующие ...
    kingEnemyTower: 'assets/images/towers/king-enemy-tower.png'
}
```

---

### **Задача 4: Обновление отрисовки в main.js**

**Файл:** `js/main.js` (обновить вызовы отрисовки)

```javascript
// В функции render обновить:
Graphics.drawKingTower(towers.playerKing, true);
Graphics.drawKingTower(towers.enemyKing, false);
```

---

### **Задача 5: Анимация реки**

**Файл:** `js/graphics/graphics.js` (добавить переменную для анимации)

```javascript
// Добавить в начало класса Graphics:
this.waterOffset = 0;

// Обновить drawRiver:
drawRiver() {
    const width = window.CONFIG.GAME.width;
    const centerY = window.CONFIG.GAME.height / 2;
    const riverWidth = 25;
    
    // Анимация воды
    this.waterOffset = (this.waterOffset + 0.02) % (Math.PI * 2);
    
    // Река - горизонтальная полоса через всю арену
    this.drawTiledImage('river', 0, centerY - riverWidth/2, width, riverWidth, 50, riverWidth);
    
    // Добавляем эффект воды (блики с анимацией)
    this.ctx.fillStyle = 'rgba(100, 200, 255, 0.4)';
    for (let i = 0; i < 12; i++) {
        const waveY = Math.sin(this.waterOffset + i * 0.5) * 3;
        this.ctx.fillRect(
            40 + i * 70, 
            centerY - 5 + waveY, 
            35, 
            4
        );
    }
}
```

</details>

---

## 🎼 **Команда Core** (Отвечает за логику: проверки, звуки, эффекты)

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1: Обновление проверок в GameState**

**Файл:** `js/state/state.js` (добавить методы)

```javascript
/**
 * Проверяет, может ли игрок разместить юнита в указанной позиции
 * @param {number} x - X координата
 * @param {number} y - Y координата
 * @param {string} lane - Дорожка
 * @returns {boolean}
 */
canPlaceAt(x, y, lane) {
    // Проверка, что позиция на своей половине поля
    if (y < window.CONFIG.GAME.height / 2) {
        return false;
    }
    
    // Проверка, что позиция на правильной дорожке
    const isLeftLane = (lane === 'left' && x < window.CONFIG.GAME.width / 2);
    const isRightLane = (lane === 'right' && x > window.CONFIG.GAME.width / 2);
    
    if (!isLeftLane && !isRightLane && lane !== 'king') {
        return false;
    }
    
    return true;
}
```

---

### **Задача 2: Обновление SoundFX с новыми звуками**

**Файл:** `js/audio/sound.js` (добавить методы)

```javascript
/**
 * Воспроизводит звук выбора карты
 */
playCardSelect() {
    this.play('cardSelect');
}

/**
 * Воспроизводит звук недостатка эликсира
 */
playInsufficientElixir() {
    this.play('insufficient');
}

/**
 * Воспроизводит звук победы над башней
 */
playTowerDestroyed() {
    this.play('towerDestroyed');
}
```

**Файл:** `js/config/config.js` (добавить звуки)

```javascript
SOUNDS: {
    // ... существующие ...
    cardSelect: 'assets/sounds/card-select.mp3',
    insufficient: 'assets/sounds/error.mp3',
    towerDestroyed: 'assets/sounds/tower-down.mp3'
}
```

---

### **Задача 3: Обновление Core для новой логики**

**Файл:** `js/core/core.js` (обновить метод render)

```javascript
render() {
    if (!this.graphics || !this.ctx) return;
    
    this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
    
    // Отрисовка арены
    this.graphics.drawArena();
    
    // Отрисовка башен
    const towers = this.gameState.towers;
    this.graphics.drawTower(towers.playerLeft, true);
    this.graphics.drawTower(towers.playerRight, true);
    this.graphics.drawKingTower(towers.playerKing, true);
    this.graphics.drawTower(towers.enemyLeft, false);
    this.graphics.drawTower(towers.enemyRight, false);
    this.graphics.drawKingTower(towers.enemyKing, false);
    
    // Отрисовка юнитов
    const units = this.gameState.getUnits();
    for (let unit of units) {
        this.graphics.drawUnit(unit);
    }
    
    // Отрисовка эффектов
    if (window.Effects) {
        window.Effects.draw();
    }
    
    // Отрисовка UI с передачей объекта UI для режима размещения
    this.graphics.drawUI(this.gameState, this.deck, this.ui.selectedCardIndex, this.ui);
    
    // Отрисовка индикатора режима размещения
    if (this.ui.isPlacingMode) {
        this.drawPlacementIndicator();
    }
}

/**
 * Рисует индикатор режима размещения
 */
drawPlacementIndicator() {
    this.ctx.fillStyle = 'rgba(255, 215, 0, 0.3)';
    this.ctx.strokeStyle = '#ffd700';
    this.ctx.lineWidth = 2;
    
    // Подсветка нижней половины поля
    this.ctx.fillRect(0, window.CONFIG.GAME.height / 2, window.CONFIG.GAME.width, window.CONFIG.GAME.height / 2);
    this.ctx.strokeRect(0, window.CONFIG.GAME.height / 2, window.CONFIG.GAME.width, window.CONFIG.GAME.height / 2);
    
    // Текст подсказки
    this.ctx.fillStyle = '#ffd700';
    this.ctx.font = 'bold 14px monospace';
    this.ctx.shadowBlur = 0;
    this.ctx.fillText('👉 Кликните на арене для призыва юнита 👈', 
        window.CONFIG.GAME.width / 2 - 200, 
        window.CONFIG.GAME.height - 20);
}
```

---

### **Задача 4: Добавление визуальных эффектов**

**Файл:** `js/graphics/effects.js` создать файл и внести код, прежний удалить

```javascript
// ============================================================
// effects.js - Полный менеджер визуальных эффектов
// ============================================================

/**
 * Менеджер визуальных эффектов для игры
 * Отвечает за частицы, вспышки, анимации и спецэффекты
 */
class EffectsManager {
    constructor() {
        /** @type {Array} Массив активных эффектов */
        this.particles = [];
        
        /** @type {Array} Массив вспышек экрана */
        this.flashes = [];
        
        /** @type {CanvasRenderingContext2D} Контекст для рисования */
        this.ctx = null;
        
        /** @type {number} Время последнего обновления */
        this.lastTime = 0;
        
        /** @type {boolean} Включены ли эффекты */
        this.enabled = true;
        
        /** @type {Object} Конфигурация цветов для разных типов эффектов */
        this.colors = {
            hit: { primary: '255, 100, 50', secondary: '255, 50, 0' },
            towerHit: { primary: '255, 200, 50', secondary: '255, 150, 0' },
            deploy: { primary: '255, 215, 100', secondary: '255, 255, 200' },
            explosion: { primary: '255, 100, 0', secondary: '255, 50, 0' },
            cardSelect: { primary: '255, 215, 0', secondary: '255, 255, 100' },
            insufficient: { primary: '255, 50, 50', secondary: '200, 0, 0' },
            towerDestroyed: { primary: '100, 100, 255', secondary: '50, 50, 200' },
            heal: { primary: '50, 255, 50', secondary: '100, 255, 100' }
        };
    }
    
    /**
     * Инициализация менеджера эффектов
     * @param {CanvasRenderingContext2D} ctx - Контекст Canvas
     */
    init(ctx) {
        this.ctx = ctx;
        this.lastTime = performance.now() / 1000;
        console.log('✨ EffectsManager инициализирован');
    }
    
    /**
     * Добавляет эффект удара по юниту
     * @param {number} x - X координата
     * @param {number} y - Y координата
     */
    addHitEffect(x, y) {
        if (!this.enabled) return;
        
        const particles = [];
        const particleCount = 8 + Math.floor(Math.random() * 5);
        
        for (let i = 0; i < particleCount; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 100 + Math.random() * 150;
            
            particles.push({
                x: x,
                y: y,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed - 50,
                life: 0.3 + Math.random() * 0.3,
                maxLife: 0.6,
                size: 2 + Math.random() * 4,
                color: this.colors.hit
            });
        }
        
        this.particles.push({
            type: 'hit',
            particles: particles,
            life: 0.6,
            maxLife: 0.6,
            x: x,
            y: y
        });
    }
    
    /**
     * Добавляет эффект призыва юнита
     * @param {number} x - X координата
     * @param {number} y - Y координата
     */
    addDeployEffect(x, y) {
        if (!this.enabled) return;
        
        // Круговой эффект
        this.particles.push({
            type: 'deploy',
            x: x,
            y: y,
            radius: 30,
            life: 0.4,
            maxLife: 0.4,
            scale: 1
        });
        
        // Частицы призыва
        const particles = [];
        for (let i = 0; i < 12; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 80 + Math.random() * 120;
            
            particles.push({
                x: x,
                y: y,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed,
                life: 0.4 + Math.random() * 0.3,
                maxLife: 0.7,
                size: 3 + Math.random() * 4,
                color: this.colors.deploy
            });
        }
        
        this.particles.push({
            type: 'deployParticles',
            particles: particles,
            life: 0.7,
            maxLife: 0.7
        });
    }
    
    /**
     * Добавляет эффект попадания по башне
     * @param {number} x - X координата
     * @param {number} y - Y координата
     */
    addTowerHitEffect(x, y) {
        if (!this.enabled) return;
        
        const particles = [];
        const particleCount = 12 + Math.floor(Math.random() * 8);
        
        for (let i = 0; i < particleCount; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 80 + Math.random() * 150;
            
            particles.push({
                x: x,
                y: y,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed - 80,
                life: 0.4 + Math.random() * 0.3,
                maxLife: 0.7,
                size: 3 + Math.random() * 5,
                color: this.colors.towerHit
            });
        }
        
        this.particles.push({
            type: 'towerHit',
            particles: particles,
            life: 0.7,
            maxLife: 0.7,
            x: x,
            y: y
        });
        
        // Добавляем небольшую вспышку
        this.screenFlash('255, 200, 50', 0.1);
    }
    
    /**
     * Добавляет эффект взрыва (для разрушения башен)
     * @param {number} x - X координата
     * @param {number} y - Y координата
     */
    addExplosionEffect(x, y) {
        if (!this.enabled) return;
        
        const particles = [];
        const particleCount = 25 + Math.floor(Math.random() * 15);
        
        for (let i = 0; i < particleCount; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 150 + Math.random() * 250;
            
            particles.push({
                x: x,
                y: y,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed,
                life: 0.5 + Math.random() * 0.5,
                maxLife: 1.0,
                size: 4 + Math.random() * 8,
                color: this.colors.explosion
            });
        }
        
        this.particles.push({
            type: 'explosion',
            particles: particles,
            life: 1.0,
            maxLife: 1.0,
            x: x,
            y: y,
            radius: 50
        });
        
        // Большая вспышка экрана
        this.screenFlash('255, 100, 0', 0.3);
    }
    
    /**
     * Добавляет эффект выбора карты
     * @param {number} x - X координата карты
     * @param {number} y - Y координата карты
     */
    addCardSelectEffect(x, y) {
        if (!this.enabled) return;
        
        // Круговой эффект вокруг карты
        this.particles.push({
            type: 'cardSelect',
            x: x + 35, // Центр карты
            y: y + 45,
            radius: 40,
            life: 0.35,
            maxLife: 0.35,
            scale: 1
        });
        
        // Сверкающие частицы
        const particles = [];
        for (let i = 0; i < 8; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 60 + Math.random() * 100;
            
            particles.push({
                x: x + 35,
                y: y + 45,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed,
                life: 0.3,
                maxLife: 0.5,
                size: 2 + Math.random() * 3,
                color: this.colors.cardSelect
            });
        }
        
        this.particles.push({
            type: 'cardSelectParticles',
            particles: particles,
            life: 0.5,
            maxLife: 0.5
        });
    }
    
    /**
     * Добавляет эффект недостатка эликсира
     * @param {number} x - X координата
     * @param {number} y - Y координата
     */
    addInsufficientEffect(x, y) {
        if (!this.enabled) return;
        
        const particles = [];
        const particleCount = 15;
        
        for (let i = 0; i < particleCount; i++) {
            particles.push({
                x: x + (Math.random() - 0.5) * 40,
                y: y + (Math.random() - 0.5) * 40,
                vx: (Math.random() - 0.5) * 150,
                vy: (Math.random() - 0.5) * 150 - 80,
                life: 0.4 + Math.random() * 0.3,
                maxLife: 0.7,
                size: 2 + Math.random() * 4,
                color: this.colors.insufficient
            });
        }
        
        this.particles.push({
            type: 'insufficient',
            particles: particles,
            life: 0.7,
            maxLife: 0.7
        });
        
        // Красная вспышка
        this.screenFlash('255, 0, 0', 0.15);
    }
    
    /**
     * Добавляет эффект разрушения башни
     * @param {number} x - X координата
     * @param {number} y - Y координата
     */
    addTowerDestroyedEffect(x, y) {
        if (!this.enabled) return;
        
        // Множественные взрывы
        for (let i = 0; i < 3; i++) {
            setTimeout(() => {
                this.addExplosionEffect(
                    x + (Math.random() - 0.5) * 60,
                    y + (Math.random() - 0.5) * 60
                );
            }, i * 100);
        }
        
        // Специальные частицы разрушения
        const particles = [];
        for (let i = 0; i < 30; i++) {
            particles.push({
                x: x + (Math.random() - 0.5) * 80,
                y: y + (Math.random() - 0.5) * 80,
                vx: (Math.random() - 0.5) * 200,
                vy: (Math.random() - 0.5) * 200 - 100,
                life: 0.6 + Math.random() * 0.5,
                maxLife: 1.1,
                size: 3 + Math.random() * 7,
                color: this.colors.towerDestroyed
            });
        }
        
        this.particles.push({
            type: 'towerDestroyed',
            particles: particles,
            life: 1.1,
            maxLife: 1.1
        });
        
        // Яркая вспышка
        this.screenFlash('255, 255, 255', 0.4);
    }
    
    /**
     * Добавляет эффект лечения (для будущих карт)
     * @param {number} x - X координата
     * @param {number} y - Y координата
     */
    addHealEffect(x, y) {
        if (!this.enabled) return;
        
        const particles = [];
        for (let i = 0; i < 10; i++) {
            particles.push({
                x: x + (Math.random() - 0.5) * 30,
                y: y + (Math.random() - 0.5) * 30,
                vx: (Math.random() - 0.5) * 80,
                vy: (Math.random() - 0.5) * 80 - 60,
                life: 0.5,
                maxLife: 0.8,
                size: 2 + Math.random() * 4,
                color: this.colors.heal
            });
        }
        
        this.particles.push({
            type: 'heal',
            particles: particles,
            life: 0.8,
            maxLife: 0.8
        });
    }
    
    /**
     * Добавляет вспышку экрана
     * @param {string} color - Цвет в формате "R,G,B"
     * @param {number} duration - Длительность в секундах
     */
    screenFlash(color = '255,255,255', duration = 0.15) {
        this.flashes.push({
            color: color,
            life: duration,
            maxLife: duration
        });
    }
    
    /**
     * Обновляет все эффекты
     * @param {number} delta - Время, прошедшее с последнего кадра
     */
    update(delta) {
        if (!this.enabled) return;
        
        // Ограничиваем delta для предотвращения скачков
        const safeDelta = Math.min(delta, 0.033);
        
        // Обновляем частицы
        for (let i = 0; i < this.particles.length; i++) {
            const effect = this.particles[i];
            effect.life -= safeDelta;
            
            if (effect.life <= 0) {
                this.particles.splice(i, 1);
                i--;
                continue;
            }
            
            // Обновляем частицы внутри эффекта
            if (effect.particles) {
                for (let p of effect.particles) {
                    p.x += p.vx * safeDelta;
                    p.y += p.vy * safeDelta;
                    p.life -= safeDelta;
                }
            }
            
            // Обновляем масштаб круговых эффектов
            if (effect.type === 'deploy' || effect.type === 'cardSelect') {
                const progress = 1 - (effect.life / effect.maxLife);
                effect.radius = effect.maxLife * 40 * (1 - progress);
                effect.scale = 1 - progress;
            }
        }
        
        // Обновляем вспышки
        for (let i = 0; i < this.flashes.length; i++) {
            this.flashes[i].life -= safeDelta;
            if (this.flashes[i].life <= 0) {
                this.flashes.splice(i, 1);
                i--;
            }
        }
    }
    
    /**
     * Рисует все эффекты
     */
    draw() {
        if (!this.ctx || !this.enabled) return;
        
        // Рисуем частицы
        for (let effect of this.particles) {
            const alpha = Math.min(1, effect.life / (effect.maxLife || effect.life));
            
            // Круговые эффекты
            if (effect.type === 'deploy') {
                this.ctx.save();
                this.ctx.shadowBlur = 0;
                
                // Внешнее свечение
                this.ctx.beginPath();
                this.ctx.arc(effect.x, effect.y, effect.radius, 0, Math.PI * 2);
                this.ctx.fillStyle = `rgba(${this.colors.deploy.primary}, ${alpha * 0.4})`;
                this.ctx.fill();
                
                // Внутренний круг
                this.ctx.beginPath();
                this.ctx.arc(effect.x, effect.y, effect.radius * 0.6, 0, Math.PI * 2);
                this.ctx.fillStyle = `rgba(${this.colors.deploy.secondary}, ${alpha * 0.7})`;
                this.ctx.fill();
                
                // Спарклы
                for (let i = 0; i < 8; i++) {
                    const angle = (Date.now() / 200 + i) * Math.PI * 2 / 8;
                    const rad = effect.radius * 0.8;
                    const sparkX = effect.x + Math.cos(angle) * rad;
                    const sparkY = effect.y + Math.sin(angle) * rad;
                    
                    this.ctx.beginPath();
                    this.ctx.arc(sparkX, sparkY, 2 * alpha, 0, Math.PI * 2);
                    this.ctx.fillStyle = `rgba(255, 255, 200, ${alpha})`;
                    this.ctx.fill();
                }
                
                this.ctx.restore();
                
            } else if (effect.type === 'cardSelect') {
                this.ctx.save();
                this.ctx.shadowBlur = 0;
                
                // Золотое свечение
                this.ctx.beginPath();
                this.ctx.arc(effect.x, effect.y, effect.radius, 0, Math.PI * 2);
                this.ctx.fillStyle = `rgba(${this.colors.cardSelect.primary}, ${alpha * 0.5})`;
                this.ctx.fill();
                
                this.ctx.beginPath();
                this.ctx.arc(effect.x, effect.y, effect.radius * 0.5, 0, Math.PI * 2);
                this.ctx.fillStyle = `rgba(${this.colors.cardSelect.secondary}, ${alpha * 0.8})`;
                this.ctx.fill();
                
                this.ctx.restore();
                
            } else if (effect.particles) {
                // Эффекты с частицами
                for (let p of effect.particles) {
                    if (p.life <= 0) continue;
                    
                    const pAlpha = (p.life / p.maxLife) * alpha;
                    const color = p.color || this.colors.hit;
                    
                    this.ctx.fillStyle = `rgba(${color.primary}, ${pAlpha * 0.9})`;
                    this.ctx.beginPath();
                    this.ctx.arc(p.x, p.y, p.size * pAlpha, 0, Math.PI * 2);
                    this.ctx.fill();
                    
                    // Добавляем свечение для ярких частиц
                    if (p.size > 3) {
                        this.ctx.fillStyle = `rgba(${color.secondary}, ${pAlpha * 0.5})`;
                        this.ctx.beginPath();
                        this.ctx.arc(p.x, p.y, p.size * pAlpha * 1.5, 0, Math.PI * 2);
                        this.ctx.fill();
                    }
                }
            }
        }
        
        // Рисуем вспышки
        for (let flash of this.flashes) {
            const alpha = flash.life / flash.maxLife;
            this.ctx.fillStyle = `rgba(${flash.color}, ${alpha * 0.6})`;
            this.ctx.fillRect(0, 0, window.CONFIG.GAME.width, window.CONFIG.GAME.height);
        }
    }
    
    /**
     * Очищает все эффекты
     */
    clear() {
        this.particles = [];
        this.flashes = [];
    }
    
    /**
     * Включает/выключает эффекты
     * @param {boolean} value
     */
    setEnabled(value) {
        this.enabled = value;
        if (!value) {
            this.clear();
        }
    }
    
    /**
     * Создает текстовый эффект (урон, исцеление)
     * @param {number} x - X координата
     * @param {number} y - Y координата
     * @param {string} text - Текст
     * @param {string} color - Цвет
     */
    addTextEffect(x, y, text, color = '#ff6666') {
        if (!this.enabled) return;
        
        this.particles.push({
            type: 'text',
            text: text,
            x: x,
            y: y,
            life: 0.8,
            maxLife: 0.8,
            color: color,
            vy: -50
        });
    }
    
    /**
     * Рисует текстовые эффекты (дополнительный метод для draw)
     */
    drawTextEffects() {
        for (let effect of this.particles) {
            if (effect.type === 'text') {
                const alpha = effect.life / effect.maxLife;
                this.ctx.font = `bold ${Math.floor(16 * (1 - alpha) + 12)}px monospace`;
                this.ctx.fillStyle = effect.color;
                this.ctx.shadowBlur = 0;
                this.ctx.fillText(
                    effect.text, 
                    effect.x, 
                    effect.y - (1 - alpha) * 30
                );
            }
        }
    }
}

// Создаем глобальный экземпляр
window.EffectsManager = EffectsManager;
window.Effects = new EffectsManager();

console.log('✅ Effects Manager загружен');
```

</details>

---


> [!NOTE]
> **Обновлено 22.04.2026**

### **Пошаговая интеграция:**

1. Каждая команда следит за прогрессом выполнения своих задач - идем поэтапно!
2. Скачиваем синхронизированную версию `develop` со своего форка
3. Запускаем в среде разработки (VSCode, Rider, SublimeText и тд)
4. Вносим изменения только своего задания после того как все остальные изменения внесены другими членами команды.
5. Проводится интеграционное тестирование и после этого заливается пулл-реквест!

### **Тестовый чеклист:**

- [ ] Клик по карте выбирает карту и подсвечивает её
- [ ] После выбора карты нижняя половина поля подсвечивается
- [ ] При клике на подсвеченной области спавнится юнит
- [ ] Эликсир тратится корректно
- [ ] Карта исчезает из руки и появляется новая
- [ ] Дорожки ведут от башни к башне
- [ ] Река находится в центре и анимирована
- [ ] Королевская башня врага отображается правильно
- [ ] Звуки работают при выборе карты и ошибках

### **Дополнительные ресурсы:**

- Создайте недостающие звуковые файлы в `assets/sounds/`
- Убедитесь, что `king-enemy-tower.png` существует в нужной папке

> [!TIP]
> Для тестирования используйте консоль браузера и объект `window.QA.test()`

</details>

<!-- Разделитель -->
![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)


---

<!-- Разделитель -->
![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)

> [!NOTE]
> Обновлено 22.04.2026

![Версия](https://img.shields.io/badge/версия-0.0.7-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![refactoring](https://img.shields.io/badge/refactoring-structure-purple)

> [!IMPORTANT]
> **Перед началом работы:**
> 1. Мы работаем в 3 командах: **Core** (ai & core), **View** (graphics & ui), **State** (qa & state)
> 2. Освежите взгляд на проект, зафиксируйте в issue своего fork файлы и классы которые относятся к вашей команде
> 3. Убедитесь, что все изображения существуют в папке `assets/`
> 4. Добавьте отсутствующий файл `assets/images/towers/enemy_tower_destroyed.png` и `assets/images/towers/player_tower_destroyed.png`
> 5. Создайте папку `assets/sounds/` и добавьте звуковые файлы

> [!WARNING]
> 1. Каждая команда следит за прогрессом выполнения своих задач - идем поэтапно!
> 2. Скачиваем синхронизированную версию `develop` со своего форка
> 3. Запускаем в среде разработки (VSCode, Rider, SublimeText и тд)
> 4. Вносим изменения только своего задания после того как все остальные изменения внесены другими членами команды.
> 5. Проводится интеграционное тестирование и после этого заливается пулл-реквест!

---

<details> <summary><strong>📁 Часть 7: Работа с механиками </strong></summary>


## 🎯 **Цель этапа**

Реализовать полноценный геймплей Clash Royale:
- Раздельный эликсир для игрока и ИИ
- Карты-действия (заклинания)
- Правильные зоны атаки (дальний/ближний бой)
- Полоска эликсира с ячейками
- Мосты и правильные пути движения юнитов
- Разрушаемые башни с анимацией
- Отображение следующей карты в колоде
- Исправление звуков

---

## 🎮 **Команда State** (Отвечает за логику выбора карт, спавн, расход эликсира и пополнение руки)

<details>
<summary><strong>📁 Развернуть задание для команды State & UI</strong></summary>

### **Задача 1: Раздельный эликсир для игрока и ИИ**

**Файл:** `js/state/state.js`

```javascript
class GameState {
    constructor() {
        this.isActive = false;
        this.playerElixir = 5;     // Эликсир игрока
        this.aiElixir = 5;         // Эликсир ИИ
        this.units = [];
        this.towers = { ... };
        this.lastPlayerElixirTime = 0;
        this.lastAIElixirTime = 0;
        this.selectedCardIndex = 0;
        this.selectedCard = null;
    }
    
    startBattle() {
        this.isActive = true;
        this.playerElixir = window.CONFIG.GAME.startElixir;
        this.aiElixir = window.CONFIG.GAME.startElixir;
        this.units = [];
        this.lastPlayerElixirTime = performance.now() / 1000;
        this.lastAIElixirTime = performance.now() / 1000;
        // ... остальная инициализация
    }
    
    updateElixir(now, isPlayer = true) {
        if (!this.isActive) return;
        
        const lastTime = isPlayer ? this.lastPlayerElixirTime : this.lastAIElixirTime;
        const delta = now - lastTime;
        
        if (delta >= window.CONFIG.GAME.elixirRegenRate) {
            if (isPlayer) {
                this.playerElixir = Math.min(this.playerElixir + 1, window.CONFIG.GAME.maxElixir);
                this.lastPlayerElixirTime = now;
            } else {
                this.aiElixir = Math.min(this.aiElixir + 1, window.CONFIG.GAME.maxElixir);
                this.lastAIElixirTime = now;
            }
        }
    }
    
    canDeploy(cost, isPlayer = true) {
        const elixir = isPlayer ? this.playerElixir : this.aiElixir;
        return this.isActive && elixir >= cost;
    }
    
    spendElixir(cost, isPlayer = true) {
        if (isPlayer) {
            this.playerElixir -= cost;
        } else {
            this.aiElixir -= cost;
        }
    }
    
    deployUnit(unit, isPlayer = true) {
        const cost = unit.card ? unit.card.cost : window.CONFIG.CARDS[unit.type].cost;
        
        if (!this.canDeploy(cost, isPlayer)) {
            return false;
        }
        
        this.units.push(unit);
        this.spendElixir(cost, isPlayer);
        return true;
    }
}
```

---

### **Задача 2: Карты-действия (заклинания)**

**Файл:** `js/classes/spell.js` (НОВЫЙ ФАЙЛ)

```javascript
class Spell {
    constructor(cardId, cardData) {
        this.id = cardId;
        this.name = cardData.name;
        this.cost = cardData.cost;
        this.type = 'spell';
        this.spellType = cardData.spellType; // 'arrows', 'fireball'
        this.damage = cardData.damage;
        this.radius = cardData.radius || 100;
        this.description = cardData.description || '';
    }
    
    cast(x, y, gameState) {
        const units = gameState.getUnits();
        let hitCount = 0;
        
        for (let unit of units) {
            const dist = Math.hypot(x - unit.x, y - unit.y);
            if (dist < this.radius && unit.isPlayer !== gameState.isPlayerTurn) {
                unit.hp = Math.max(0, unit.hp - this.damage);
                hitCount++;
                if (window.Effects) window.Effects.addHitEffect(unit.x, unit.y);
            }
        }
        
        if (window.Effects) window.Effects.addExplosionEffect(x, y);
        if (window.SoundFX) window.SoundFX.playSpell();
        
        return hitCount;
    }
}
```

**Файл:** `js/config/config.js` (добавить заклинания)

```javascript
CARDS: {
    // ... существующие юниты ...
    arrows: {
        name: 'Стрелы',
        cost: 3,
        spellType: 'arrows',
        damage: 120,
        radius: 120,
        description: 'Наносит урон всем врагам в области',
        rarity: 'common'
    }
}
```

---

### **Задача 3: Обновление UI для работы с картами-действиями**

**Файл:** `js/ui/ui.js` (обновить deployAtPosition)

```javascript
deployAtPosition(x, y) {
    const card = this.deck.getCard(this.selectedCardIndex);
    if (!card) {
        this.isPlacingMode = false;
        return;
    }
    
    if (!this.gameState.canDeploy(card.cost, true)) {
        if (window.Effects) window.Effects.addInsufficientEffect(x, y);
        this.isPlacingMode = false;
        return;
    }
    
    // Проверка типа карты
    if (card.type === 'spell') {
        // Применяем заклинание
        const spell = new Spell(card.id, card);
        const hitCount = spell.cast(x, y, this.gameState);
        
        if (hitCount > 0) {
            this.gameState.spendElixir(card.cost, true);
            this.deck.useCard(this.selectedCardIndex);
            if (window.SoundFX) window.SoundFX.playSpell();
        }
        
        this.isPlacingMode = false;
        return;
    }
    
    // Существующий код для юнитов...
    const lane = x < window.CONFIG.GAME.width / 2 ? 'left' : 'right';
    // ... остальной код
}
```

---

### **Задача 4: Полоска эликсира с ячейками**

**Файл:** `js/graphics/graphics.js` (обновить drawUI)

```javascript
drawUI(gameState, deck, selectedCardIndex, ui = null) {
    // Отрисовка эликсир-бара с ячейками
    const barWidth = 250;
    const barHeight = 30;
    const barX = window.CONFIG.GAME.width / 2 - barWidth / 2;
    const barY = window.CONFIG.GAME.height - 50;
    const cellCount = 10;
    const cellWidth = barWidth / cellCount;
    
    // Фон бара
    this.ctx.fillStyle = '#2c1a0e';
    this.ctx.fillRect(barX, barY, barWidth, barHeight);
    
    // Ячейки эликсира
    const filledCells = Math.floor(gameState.playerElixir);
    for (let i = 0; i < cellCount; i++) {
        const cellX = barX + i * cellWidth;
        const isFilled = i < filledCells;
        
        this.ctx.fillStyle = isFilled ? '#d13aff' : '#4a2a6e';
        this.ctx.fillRect(cellX + 1, barY + 1, cellWidth - 2, barHeight - 2);
        
        if (isFilled) {
            this.ctx.fillStyle = 'rgba(255,255,255,0.3)';
            this.ctx.fillRect(cellX + 1, barY + 1, cellWidth - 2, 5);
        }
    }
    
    // ... остальной код UI
}
```

---

### **Задача 5: Отображение следующей карты**

**Файл:** `js/graphics/graphics.js` (добавить в drawUI)

```javascript
// После отрисовки карт в руке, добавить:
if (deck && deck.allCards && deck.allCards.length > 0) {
    const nextCard = deck.allCards[0];
    const nextCardX = window.CONFIG.GAME.width - 90;
    const nextCardY = window.CONFIG.GAME.height - 100;
    
    this.ctx.fillStyle = '#333';
    this.ctx.fillRect(nextCardX - 3, nextCardY - 3, 76, 96);
    this.ctx.fillStyle = '#1a1a2e';
    this.ctx.fillRect(nextCardX, nextCardY, 70, 90);
    
    this.drawImage(nextCard.unitType || nextCard.spellType, nextCardX + 20, nextCardY + 15, 30, 30);
    
    this.ctx.fillStyle = '#aaa';
    this.ctx.font = 'bold 16px monospace';
    this.ctx.fillText(`⚡${nextCard.cost}`, nextCardX + 5, nextCardY + 25);
    
    this.ctx.fillStyle = '#888';
    this.ctx.font = '10px monospace';
    this.ctx.fillText('Следующая', nextCardX + 5, nextCardY + 80);
}
```

</details>

---

## 🎨 **Команда View** (Отвечает за графику: дорожки, мосты, разрушенные башни)

<details>
<summary><strong>📁 Развернуть задание для команды View</strong></summary>

### **Задача 1: Мосты и правильные дорожки (без центрального пути)**

**Файл:** `js/graphics/graphics.js`

```javascript
drawArena() {
    const width = window.CONFIG.GAME.width;
    const height = window.CONFIG.GAME.height;
    
    // Фон - трава
    this.drawTiledImage('grass', 0, 0, width, height, 50, 50);
    
    // ЛЕВАЯ ДОРОЖКА с мостом
    // От левой башни игрока до моста
    this.drawPath(150, 450, 150, 350, 60);
    // Мост через реку
    this.drawBridge(150, 300);
    // От моста до левой башни врага
    this.drawPath(150, 250, 150, 150, 60);
    
    // ПРАВАЯ ДОРОЖКА с мостом
    // От правой башни игрока до моста
    this.drawPath(750, 450, 750, 350, 60);
    // Мост через реку
    this.drawBridge(750, 300);
    // От моста до правой башни врага
    this.drawPath(750, 250, 750, 150, 60);
    
    // НЕТ центральной дорожки от королевской башни!
    
    // Река
    this.drawRiver();
}

drawBridge(x, y) {
    const bridgeWidth = 60;
    const bridgeHeight = 25;
    
    // Основание моста
    this.ctx.fillStyle = '#8B5A2B';
    this.ctx.fillRect(x - bridgeWidth/2, y, bridgeWidth, bridgeHeight);
    
    // Деревянные доски
    this.ctx.fillStyle = '#A06B3A';
    for (let i = 0; i < 5; i++) {
        this.ctx.fillRect(x - bridgeWidth/2 + 5 + i * 10, y + 5, 6, 15);
    }
    
    // Перила
    this.ctx.fillStyle = '#6B3A1B';
    this.ctx.fillRect(x - bridgeWidth/2, y, 4, bridgeHeight);
    this.ctx.fillRect(x + bridgeWidth/2 - 4, y, 4, bridgeHeight);
}
```

---

### **Задача 2: Разрушенные башни**

**Файл:** `js/graphics/graphics.js` (обновить drawTower)

```javascript
drawTower(tower, isPlayer) {
    if (!tower) return;
    
    const isDestroyed = tower.hp <= 0;
    const imgKey = isDestroyed 
        ? (isPlayer ? 'playerTowerDestroyed' : 'enemyTowerDestroyed')
        : (isPlayer ? 'playerTower' : 'enemyTower');
    
    this.drawImage(imgKey, tower.x - 35, tower.y - 50, 70, 80);
    
    if (!isDestroyed) {
        const percent = tower.hp / tower.maxHp;
        this.ctx.fillStyle = '#aa2e2e';
        this.ctx.fillRect(tower.x - 30, tower.y - 60, 60, 6);
        this.ctx.fillStyle = '#4eff6e';
        this.ctx.fillRect(tower.x - 30, tower.y - 60, 60 * percent, 6);
        
        this.ctx.fillStyle = 'white';
        this.ctx.font = 'bold 10px monospace';
        this.ctx.fillText(`❤️ ${Math.floor(tower.hp)}`, tower.x - 20, tower.y - 63);
    }
}
```

**Файл:** `js/config/config.js` (добавить изображения)

```javascript
IMAGES: {
    // ... существующие ...
    playerTowerDestroyed: 'assets/images/towers/player_tower_destroyed.png',
    enemyTowerDestroyed: 'assets/images/towers/enemy_tower_destroyed.png'
}
```

---

### **Задача 3: Королевская башня врага**

**Файл:** `js/graphics/graphics.js`

```javascript
drawKingTower(tower, isPlayer = true) {
    if (!tower) return;
    
    const isDestroyed = tower.hp <= 0;
    const imgKey = isDestroyed 
        ? (isPlayer ? 'kingTowerDestroyed' : 'kingEnemyTowerDestroyed')
        : (isPlayer ? 'kingTower' : 'kingEnemyTower');
    
    this.drawImage(imgKey, tower.x - 40, tower.y - 50, 80, 90);
    
    if (!isDestroyed) {
        const percent = tower.hp / tower.maxHp;
        this.ctx.fillStyle = '#aa2e2e';
        this.ctx.fillRect(tower.x - 35, tower.y - 60, 70, 6);
        this.ctx.fillStyle = '#4eff6e';
        this.ctx.fillRect(tower.x - 35, tower.y - 60, 70 * percent, 6);
        
        this.ctx.fillStyle = 'white';
        this.ctx.font = 'bold 10px monospace';
        this.ctx.fillText(`❤️ ${Math.floor(tower.hp)}`, tower.x - 20, tower.y - 63);
    }
}
```

---

### **Задача 4: Анимация реки**

**Файл:** `js/graphics/graphics.js` (обновить drawRiver)

```javascript
drawRiver() {
    const width = window.CONFIG.GAME.width;
    const centerY = window.CONFIG.GAME.height / 2;
    const riverWidth = 30;
    
    // Анимация воды
    this.waterOffset = (this.waterOffset + 0.02) % (Math.PI * 2);
    
    // Река
    this.drawTiledImage('river', 0, centerY - riverWidth/2, width, riverWidth, 50, riverWidth);
    
    // Блики
    this.ctx.fillStyle = 'rgba(255, 255, 255, 0.3)';
    for (let i = 0; i < 15; i++) {
        const waveY = Math.sin(this.waterOffset + i * 0.5) * 4;
        this.ctx.fillRect(30 + i * 60, centerY - 3 + waveY, 25, 3);
    }
}
```

</details>

---

## 🎼 **Команда Core** (Отвечает за логику: пути юнитов, зоны атаки, звуки, ИИ)

<details>
<summary><strong>📁 Развернуть задание для команды Core</strong></summary>

### **Задача 1: Пути юнитов (только через мосты)**

**Файл:** `js/classes/unit.js` (обновить движение)

```javascript
class Unit {
    constructor(x, y, unitType, isPlayer, lane, card = null) {
        // ... существующий код ...
        this.attackType = stats.attackType || 'melee';
        this.bridgeX = lane === 'left' ? 150 : 750;  // X координата моста
        this.hasCrossedBridge = false;
    }
    
    update(delta, allUnits, towers) {
        // Проверка перехода через мост
        const centerY = window.CONFIG.GAME.height / 2;
        
        if (!this.hasCrossedBridge) {
            // Юнит еще не перешел мост
            if (this.isPlayer) {
                // Игрок идет сверху вниз (от своих башен к мосту)
                if (this.y <= centerY + 30 && this.y >= centerY - 30) {
                    this.hasCrossedBridge = true;
                }
            } else {
                // Враг идет снизу вверх (от своих башен к мосту)
                if (this.y <= centerY + 30 && this.y >= centerY - 30) {
                    this.hasCrossedBridge = true;
                }
            }
        }
        
        // ... остальная логика update
    }
    
    moveToTarget() {
        if (!this.target) return;
        
        const dx = this.target.x - this.x;
        const dy = this.target.y - this.y;
        const dist = Math.hypot(dx, dy);
        
        // Для дальних юнитов - останавливаемся на дистанции атаки
        const stopDistance = this.attackType === 'ranged' ? this.attackRange * 0.8 : 15;
        
        if (dist > stopDistance) {
            // Движение только вдоль дорожки (X не меняется)
            const moveY = (dy / Math.abs(dy)) * this.speed;
            this.y += moveY;
            
            // Коррекция X для удержания на дорожке
            const targetX = this.bridgeX;
            const dxToBridge = targetX - this.x;
            if (Math.abs(dxToBridge) > 5) {
                this.x += Math.sign(dxToBridge) * Math.min(Math.abs(dxToBridge), this.speed);
            }
        }
    }
    
    moveToTower(towers) {
        const targetTower = this.getTargetTower(towers);
        if (!targetTower) return;
        
        const dy = targetTower.y - this.y;
        
        if (Math.abs(dy) > 5) {
            const moveY = Math.sign(dy) * this.speed;
            this.y += moveY;
            
            // Коррекция X для удержания на дорожке
            const dxToBridge = this.bridgeX - this.x;
            if (Math.abs(dxToBridge) > 5) {
                this.x += Math.sign(dxToBridge) * Math.min(Math.abs(dxToBridge), this.speed);
            }
        }
    }
}
```

---

### **Задача 2: Зоны атаки (дальний/ближний бой)**

**Файл:** `js/classes/unit.js` (обновить findTarget)

```javascript
findTarget(allUnits, towers) {
    let closestUnit = null;
    let closestDist = Infinity;
    
    for (let unit of allUnits) {
        if (unit.isPlayer !== this.isPlayer && unit.lane === this.lane && unit.hp > 0) {
            const dist = Math.hypot(this.x - unit.x, this.y - unit.y);
            // Для дальних юнитов - атакуем в пределах range
            // Для ближних - подходим вплотную
            const attackDist = this.attackType === 'ranged' ? this.attackRange : this.attackRange;
            if (dist < attackDist && dist < closestDist) {
                closestDist = dist;
                closestUnit = unit;
            }
        }
    }
    
    if (closestUnit) {
        this.target = closestUnit;
        this.targetType = 'unit';
        return;
    }
    
    const targetTower = this.getTargetTower(towers);
    if (targetTower && targetTower.hp > 0) {
        const dist = Math.hypot(this.x - targetTower.x, this.y - targetTower.y);
        const attackDist = this.attackType === 'ranged' ? this.attackRange : this.attackRange;
        if (dist < attackDist) {
            this.target = targetTower;
            this.targetType = 'tower';
            return;
        }
    }
    
    this.target = null;
    this.targetType = null;
}
```

---

### **Задача 3: Обновление ИИ (случайный спавн с разной задержкой)**

**Файл:** `js/core/ai.js`

```javascript
class AI {
    constructor(gameState, deck) {
        this.gameState = gameState;
        this.deck = deck;
        this.lastDeployTime = 0;
        this.deployDelay = 2.0;  // Базовая задержка
        this.lastDecisionTime = 0;
    }
    
    update(now) {
        if (!this.gameState.isActive) return;
        
        if (this.lastDeployTime === 0) {
            this.lastDeployTime = now;
            return;
        }
        
        // Случайная задержка между 2 и 4 секундами
        const currentDelay = 2 + Math.random() * 2;
        
        if (now - this.lastDeployTime >= currentDelay) {
            this.makeDecision(now);
        }
    }
    
    makeDecision(now) {
        const availableCards = this.deck.hand.filter(card =>
            this.gameState.canDeploy(card.cost, false)
        );
        
        if (availableCards.length === 0) return;
        
        // Случайный выбор карты
        const randomIndex = Math.floor(Math.random() * availableCards.length);
        const card = availableCards[randomIndex];
        
        // Случайный выбор дорожки
        const lane = Math.random() < 0.5 ? 'left' : 'right';
        
        const x = lane === 'left' ? 150 : window.CONFIG.GAME.width - 150;
        const y = 80;
        
        let success = false;
        
        if (card.type === 'spell') {
            // ИИ может использовать заклинания
            const spell = new Spell(card.id, card);
            const targetX = lane === 'left' ? 200 : 700;
            spell.cast(targetX, 300, this.gameState);
            success = true;
        } else {
            const unit = new Unit(x, y, card.unitType, false, lane, card);
            success = this.gameState.deployUnit(unit, false);
        }
        
        if (success) {
            this.lastDeployTime = now;
            this.deck.useCard(randomIndex);
            console.log(`🤖 AI призвал ${card.name}`);
        }
    }
}
```

---

### **Задача 4: Исправление звуков**

**Файл:** `js/audio/sound.js`

```javascript
class SoundFX {
    constructor() {
        this.sounds = {};
        this.enabled = true;
        this.loadAllSounds();
    }
    
    loadAllSounds() {
        const soundPaths = window.CONFIG?.SOUNDS || {};
        for (let key in soundPaths) {
            const audio = new Audio();
            audio.src = soundPaths[key];
            audio.preload = 'auto';
            audio.load();
            this.sounds[key] = audio;
        }
        console.log('✅ Все звуки загружены');
    }
    
    play(soundName) {
        if (!this.enabled) return;
        const sound = this.sounds[soundName];
        if (sound) {
            sound.currentTime = 0;
            sound.play().catch(e => console.log(`🔇 Звук ${soundName} заблокирован`));
        }
    }
    
    playDeploy() { this.play('deploy'); }
    playHit() { this.play('hit'); }
    playTowerHit() { this.play('towerHit'); }
    playVictory() { this.play('victory'); }
    playDefeat() { this.play('defeat'); }
    playCardSelect() { this.play('cardSelect'); }
    playInsufficientElixir() { this.play('insufficient'); }
    playSpell() { this.play('spell'); }
}
```

**Файл:** `js/config/config.js`

```javascript
SOUNDS: {
    deploy: 'assets/sounds/deploy.mp3',
    hit: 'assets/sounds/hit.mp3',
    towerHit: 'assets/sounds/tower_hit.mp3',
    victory: 'assets/sounds/victory.mp3',
    defeat: 'assets/sounds/defeat.mp3',
    cardSelect: 'assets/sounds/card_select.mp3',
    insufficient: 'assets/sounds/error.mp3',
    spell: 'assets/sounds/spell.mp3'
}
```

</details>

---

## 📋 **Итоговый тестовый чеклист**

- [ ] Клик по карте выбирает карту и подсвечивает её
- [ ] После выбора карты нижняя половина поля подсвечивается
- [ ] При клике на подсвеченной области спавнится юнит
- [ ] Эликсир тратится только у игрока, у ИИ свой эликсир
- [ ] Карта исчезает из руки и появляется новая
- [ ] Отображается следующая карта в колоде
- [ ] Заклинания (стрелы) работают и наносят урон в области
- [ ] Дорожки ведут только к мостам (нет центральной дорожки)
- [ ] Юниты двигаются строго по своим дорожкам и переходят через мосты
- [ ] Дальние юниты (лучник, маг) атакуют с расстояния
- [ ] Ближние юниты (рыцарь) подходят вплотную
- [ ] Река анимирована
- [ ] Разрушенные башни отображаются корректно
- [ ] Королевская башня врага имеет свою текстуру
- [ ] Звуки работают при всех действиях
- [ ] ИИ спавнит юниты со случайной задержкой

> [!TIP]
> Для тестирования используйте консоль браузера: `window.gameCore`, `window.gameState`, `window.QA.test()`

</details>

<!-- Разделитель -->
![divider](https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif)

Отличный командный проект! Я подготовлю для вас подробный документ с заданиями по шаблону, учитывая все ваши проблемы и требования.

---


> [!NOTE]
> **Обновлено 26.04.2026**

![Версия](https://img.shields.io/badge/версия-0.0.9-brightgreen)
![js](https://img.shields.io/badge/javascript-yellow)
![canvas](https://img.shields.io/badge/canvas-API-cyan)
![team](https://img.shields.io/badge/team-project-purple)

> [!IMPORTANT]
> **Правила выполнения заданий:**
> 1. **Лид команды** распределяет задачи между участниками и следит за выполнением (сам код не пишет)
> 2. Каждый участник получает **одно маленькое задание** на 15-30 минут
> 3. После выполнения - лид проверяет, тестирует и одобряет
> 4. Участник создает **PR с номером шага** (например: `PR #1 - State/Задача1`)
> 5. Только после одобрения PR участник берет следующее задание

> [!WARNING]
> **Важно!** 
> - Каждый PR должен быть **маленьким** (максимум 30 строк изменений)
> - Номер PR = номер задачи (1, 2, 3...)
> - Лид не пишет код, только объясняет путь решения


<details> <summary><strong>📁 Часть 8: Задачи и инструкции</strong></summary>



---

## 📊 **Быстрая навигация**

| Команда | Участники | Лид | Задач |
|---------|-----------|-----|-------|
| 🎮 State | 5 человек | + | 7 |
| 🎨 View | 6 человек | + | 7 |
| 🎼 Core | 4 человека | + | 7 |

---

## 🎮 **Команда State** (Состояние игры, эликсир, юниты, башни)

**Лид:** распределяет задачи, объясняет где искать код, проверяет результат

<details open>
<summary><strong>📁 Задания для команды State</strong></summary>

### **Задача S1: Раздельный эликсир для игрока и ИИ**

**Проблема:** Эликсир общий для игрока и врага

**Файлы:** `js/state/state.js`, `js/core/ai.js`

**Что нужно сделать:**
```javascript
// В GameState (state.js):
// Вместо: this.elixir = 5
// Добавить:
this.playerElixir = 5;
this.enemyElixir = 5;

// Метод canDeploy получает параметр isPlayer
canDeploy(cost, isPlayer) {
    const elixir = isPlayer ? this.playerElixir : this.enemyElixir;
    return this.isActive && elixir >= cost;
}

// Метод spendElixir(cost, isPlayer)
```

**Где искать:** В методе deployUnit нужно передавать isPlayer в canDeploy

**Проверка:** Игрок и ИИ тратят свой эликсир независимо

---

### **Задача S2: Поиск новой цели после уничтожения башни**

**Проблема:** Юниты бездействуют после уничтожения башни

**Файл:** `js/classes/unit.js`

**Что нужно сделать:**
- В методе `update()` после проверки `target.hp <= 0` обнулить `this.target`
- При следующем вызове `findTarget()` юнит найдет новую цель (другую башню или юнита)

```javascript
// В методе attack(), после нанесения урона:
if (this.target && this.target.hp <= 0) {
    this.target = null;
    this.targetType = null;
}
```

**Проверка:** Юнит после уничтожения башни идет к королевской

---

### **Задача S3: Исправление позиций боковых башен**

**Проблема:** Башни слишком далеко от главной

**Файл:** `js/config/config.js`

**Что нужно сделать:**
```javascript
// Изменить координаты башен:
playerLeft: { x: 200, y: 420 },  // было 150, 450
playerRight: { x: 700, y: 420 }, // было 750, 450
enemyLeft: { x: 200, y: 180 },   // было 150, 150
enemyRight: { x: 700, y: 180 },  // было 750, 150
playerKing: { x: 450, y: 480 },  // было 500
enemyKing: { x: 450, y: 120 },   // было 100
```

**Проверка:** Расстояние между башнями визуально уменьшилось

---

### **Задача S4: Изменение размера Canvas под мобилки**

**Проблема:** Игра не адаптирована под мобильные устройства

**Файл:** `js/config/config.js`

**Что нужно сделать:**
```javascript
GAME: {
    width: 800,   // было 900
    height: 500,  // было 600
    // ... остальное
}
```

**А также в index.html:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<style>
    #gameCanvas {
        width: 100%;
        height: auto;
        max-width: 800px;
        margin: 0 auto;
        display: block;
    }
</style>
```

**Проверка:** На мобильном устройстве игра выглядит нормально

---

### **Задача S5: Автоматическая перезарядка руки после использования карты**

**Проблема:** Рука не пополняется автоматически

**Файл:** `js/classes/deck.js`

**Что нужно сделать:**
- Улучшить метод `useCard()` - после удаления карты из руки
- Проверить `refillHand()` - добирает карты пока рука не заполнена
- При пустой колоде - перемешать сброс

**Проверка:** После призыва юнита появляется новая карта

---

### **Задача S6: Добавление эффектов в нужные места**

**Проблема:** Некоторые эффекты не вызываются

**Файлы:** `js/classes/unit.js`, `js/classes/tower.js`, `js/ui/ui.js`

**Где добавить вызовы:**
```javascript
// В unit.js при атаке:
if (window.Effects) {
    window.Effects.addHitEffect(this.x, this.y);
}

// В tower.js при атаке:
if (window.Effects) {
    window.Effects.addTowerHitEffect(target.x, target.y);
}

// В ui.js при выборе карты:
if (window.Effects) {
    window.Effects.addCardSelectEffect(x, y);
}

// В ui.js при ошибке эликсира:
if (window.Effects) {
    window.Effects.addInsufficientEffect(canvasX, canvasY);
}

// В ui.js при призыве:
if (window.Effects) {
    window.Effects.addDeployEffect(x, finalY);
}
```

**Проверка:** При действиях появляются визуальные эффекты

---

### **Задача S7: Добавление звуков в нужные места**

**Проблема:** Звуки не всегда проигрываются

**Файлы:** Те же, что и в S6

**Где добавить вызовы:**
```javascript
// В ui.js при выборе карты:
if (window.SoundFX) window.SoundFX.playCardSelect();

// В ui.js при ошибке эликсира:
if (window.SoundFX) window.SoundFX.playInsufficientElixir();

// В unit.js при уничтожении юнита:
if (window.SoundFX) window.SoundFX.playHit();

// В gameState при уничтожении башни:
if (window.SoundFX) window.SoundFX.playTowerDestroyed();
```

**Проверка:** Звуки соответствуют действиям

</details>

---

## 🎨 **Команда View** (Графика, интерфейс, анимации)

**Лид:** распределяет задачи, объясняет где искать код, проверяет результат

<details>
<summary><strong>📁 Задания для команды View</strong></summary>

### **Задача V1: Исправление отрисовки мостов**

**Проблема:** Мосты маленькие или перекрываются рекой

**Файл:** `js/graphics/graphics.js`

**Что нужно сделать:**
- Найти метод `drawBridge(x, y)`
- Увеличить размер моста: `bridgeWidth = 80`, `bridgeHeight = 20`
- Сместить мост по Y: вместо `y` использовать `y - 10`
- Добавить отрисовку камней на мосту

```javascript
drawBridge(x, y) {
    const bridgeWidth = 80;
    const bridgeHeight = 20;
    const bridgeY = y - 10;
    
    // Тень моста
    this.ctx.fillStyle = 'rgba(0,0,0,0.3)';
    this.ctx.fillRect(x - bridgeWidth/2 + 2, bridgeY + 2, bridgeWidth, bridgeHeight);
    
    // Основная часть
    this.ctx.fillStyle = '#8B5A2B';
    this.ctx.fillRect(x - bridgeWidth/2, bridgeY, bridgeWidth, bridgeHeight);
    
    // Доски
    this.ctx.fillStyle = '#A06B3A';
    for (let i = 0; i < 7; i++) {
        this.ctx.fillRect(x - bridgeWidth/2 + 5 + i * 10, bridgeY + 4, 6, 12);
    }
}
```

**Проверка:** Мост хорошо виден и не перекрывается рекой

---

### **Задача V2: Правильные дорожки без центрального пути**

**Проблема:** Есть центральный путь от королевской башни

**Файл:** `js/graphics/graphics.js`

**Что нужно сделать:**
- В методе `drawArena()` удалить центральную дорожку
- Оставить только левую и правую дорожки с мостами
- Дорожки должны вести от боковых башен к мостам

```javascript
drawArena() {
    // ... фон и река
    
    // ТОЛЬКО боковые дорожки!
    // Левая дорожка
    this.drawPath(200, 420, 200, 320, 60);  // от башни игрока к мосту
    this.drawPath(200, 220, 200, 180, 60);  // от моста к башне врага
    
    // Правая дорожка  
    this.drawPath(700, 420, 700, 320, 60);
    this.drawPath(700, 220, 700, 180, 60);
    
    // НЕ РИСУЕМ центральную дорожку!
}
```

**Проверка:** Нет дорожки от королевской башни

---

### **Задача V3: Анимация реки**

**Проблема:** Река статичная

**Файл:** `js/graphics/graphics.js`

**Что нужно сделать:**
- Добавить в класс переменную `this.waterOffset = 0`
- В методе `drawRiver()` добавить анимацию

```javascript
drawRiver() {
    const width = window.CONFIG.GAME.width;
    const centerY = window.CONFIG.GAME.height / 2;
    
    this.waterOffset = (this.waterOffset + 0.03) % (Math.PI * 2);
    
    // Волны
    for (let i = 0; i < 20; i++) {
        const waveY = Math.sin(this.waterOffset + i * 0.3) * 3;
        this.ctx.fillStyle = `rgba(255, 255, 255, ${0.2 + Math.sin(this.waterOffset) * 0.1})`;
        this.ctx.fillRect(30 + i * 40, centerY - 3 + waveY, 25, 2);
    }
}
```

**Проверка:** Вода движется и блестит

---

### **Задача V4: Разрушенные башни**

**Проблема:** Нет визуального отличия разрушенных башен

**Файл:** `js/graphics/graphics.js`

**Что нужно сделать:**
- В методе `drawTower()` добавить проверку `hp <= 0`
- Для разрушенной башни рисовать обломки

```javascript
drawTower(tower, isPlayer) {
    if (tower.hp <= 0) {
        // Рисуем обломки
        this.ctx.fillStyle = '#5a4a3a';
        for (let i = 0; i < 15; i++) {
            this.ctx.fillRect(
                tower.x - 25 + Math.random() * 50,
                tower.y - 30 + Math.random() * 60,
                4 + Math.random() * 8,
                4 + Math.random() * 8
            );
        }
        this.ctx.fillStyle = '#ff4444';
        this.ctx.font = 'bold 14px monospace';
        this.ctx.fillText('💀', tower.x - 10, tower.y - 20);
        return;
    }
    // ... обычная отрисовка
}
```

**Проверка:** Разрушенные башни выглядят иначе

---

### **Задача V5: Фоновое изображение вместо зеленого фона**

**Проблема:** За канвасом просто зеленый фон

**Файл:** `index.html`

**Что нужно сделать:**
- Добавить в CSS фоновое изображение
- Можно использовать градиент или картинку

```html
<style>
    body {
        margin: 0;
        min-height: 100vh;
        background: linear-gradient(135deg, #1a472a 0%, #2d5a3b 50%, #1a472a 100%);
        display: flex;
        justify-content: center;
        align-items: center;
        font-family: 'Arial', sans-serif;
    }
    
    /* Или с картинкой: */
    /* background: url('assets/images/arena/background.jpg') center/cover fixed; */
    
    .game-container {
        padding: 20px;
        box-shadow: 0 10px 40px rgba(0,0,0,0.3);
        border-radius: 20px;
        background: rgba(0,0,0,0.2);
    }
</style>
```

**Проверка:** Фон красивый и соответствует теме

---

### **Задача V6: Удаление ненужной кнопки и плашки**

**Проблема:** Плашка под кнопкой "Новая игра" не нужна

**Файл:** `index.html`

**Что нужно сделать:**
- Найти `<div class="ui-bar">` и удалить её
- Или закомментировать
- Кнопку `btnReset` оставить, но можно стилизовать

```html
<!-- Удалить или закомментировать этот блок -->
<!-- <div class="ui-bar" style="...">
    <div id="deck-info">...</div>
</div> -->

<!-- Кнопку оставить, но можно улучшить стиль -->
<button id="btnReset" style="position: fixed; bottom: 20px; left: 20px; 
    padding: 10px 20px; background: #ffd700; border: none; 
    border-radius: 25px; font-weight: bold; cursor: pointer;
    box-shadow: 0 2px 10px rgba(0,0,0,0.2);">
    🔄 Новая битва
</button>
```

**Проверка:** Нет лишних элементов интерфейса

---

### **Задача V7: Подсветка выбранной карты**

**Проблема:** Непонятно, какая карта выбрана

**Файл:** `js/graphics/graphics.js`

**Что нужно сделать:**
- В методе `drawUI()` добавить подсветку выбранной карты

```javascript
// При отрисовке карт
for (let i = 0; i < deck.hand.length; i++) {
    const isSelected = (ui && ui.isPlacingMode && ui.selectedCardIndex === i);
    
    if (isSelected) {
        // Золотая рамка
        this.ctx.shadowBlur = 15;
        this.ctx.shadowColor = '#ffd700';
        this.ctx.strokeStyle = '#ffd700';
        this.ctx.lineWidth = 3;
        this.ctx.strokeRect(x - 3, startY - 3, cardWidth + 6, cardHeight + 6);
        this.ctx.shadowBlur = 0;
    }
    // ... обычная отрисовка
}
```

**Проверка:** Выбранная карта подсвечивается золотом

</details>

---

## 🎼 **Команда Core** (Логика движения, атаки, ИИ, звуки)

**Лид:** распределяет задачи, объясняет где искать код, проверяет результат

<details>
<summary><strong>📁 Задания для команды Core</strong></summary>

### **Задача C1: Пути юнитов только через мосты**

**Проблема:** Юниты могут идти не по дорожкам

**Файл:** `js/classes/unit.js`

**Что нужно сделать:**
- Добавить свойство `hasCrossedBridge = false`
- Юнит может идти только после пересечения моста

```javascript
// В методе update():
const centerY = window.CONFIG.GAME.height / 2;

if (!this.hasCrossedBridge) {
    // Проверяем, достиг ли юнит моста
    if (Math.abs(this.y - centerY) < 20) {
        this.hasCrossedBridge = true;
    }
}

// В moveToTarget() и moveToTower():
if (!this.hasCrossedBridge) {
    // Если не дошел до моста - двигаемся ТОЛЬКО по вертикали
    const targetY = this.isPlayer ? centerY + 50 : centerY - 50;
    const dy = targetY - this.y;
    this.y += Math.sign(dy) * this.speed;
    return;
}
// ... обычное движение
```

**Проверка:** Юниты идут только по своим дорожкам через мосты

---

### **Задача C2: Разделение на ближний и дальний бой**

**Проблема:** Все юниты атакуют одинаково

**Файл:** `js/classes/unit.js`

**Что нужно сделать:**
- Добавить свойство `attackType = 'melee'` или `'ranged'`
- В конфиге карт указать тип атаки

```javascript
// В config.js добавить в каждого юнита:
knight: {
    // ... существующие свойства
    attackType: 'melee',
    attackRange: 30
},
archer: {
    // ...
    attackType: 'ranged',
    attackRange: 150
},
mage: {
    // ...
    attackType: 'ranged', 
    attackRange: 160
}

// В moveToTarget() проверять тип атаки:
const stopDistance = this.attackType === 'ranged' 
    ? this.range * 0.8  // дальний бой - останавливается на расстоянии
    : 15;               // ближний бой - подходит вплотную
```

**Проверка:** Лучники атакуют с расстояния, рыцари - вблизи

---

### **Задача C3: Улучшение ИИ противника**

**Проблема:** ИИ слишком предсказуемый

**Файл:** `js/core/ai.js`

**Что нужно сделать:**
- Добавить вариативность задержки между спавнами
- Иногда спавнить на той же дорожке для давления

```javascript
class AI {
    constructor(gameState, deck) {
        // ...
        this.deployDelay = 2.0;  // базовая задержка
        this.lastLane = 'left';
    }
    
    makeDecision(now) {
        // ... выбор карты
        
        // Выбор дорожки с учетом прошлой
        let lane;
        if (Math.random() < 0.3) {
            lane = this.lastLane;  // давление на ту же дорожку
        } else {
            lane = Math.random() < 0.5 ? 'left' : 'right';
        }
        this.lastLane = lane;
        
        // Разная задержка в зависимости от карты
        this.deployDelay = 1.5 + Math.random() * 2;
        
        // ... спавн юнита
    }
}
```

**Проверка:** ИИ ведет себя менее предсказуемо

---

### **Задача C4: Центрирование королевской башни на дорожке**

**Проблема:** Королевская башня не на дорожке

**Файл:** `js/classes/tower.js` и `config.js`

**Что нужно сделать:**
- Убедиться, что королевская башня находится по центру
- Она должна быть видна и доступна для атаки

```javascript
// В config.js:
playerKing: { x: 450, y: 480, maxHp: 3000, damage: 70, range: 120 },
enemyKing: { x: 450, y: 120, maxHp: 3000, damage: 70, range: 120 }

// Обратите внимание: королевская башня по центру (x=450 при width=900)
// Это позволяет обеим дорожкам дойти до неё
```

**Проверка:** Королевская башня видна и до нее можно дойти

---

### **Задача C5: Исправление зоны атаки башен**

**Проблема:** Башни атакуют слишком далеко или близко

**Файл:** `js/config/config.js`

**Что нужно сделать:**
```javascript
towers: {
    playerLeft: { x: 200, y: 420, maxHp: 1500, damage: 50, range: 110 },
    playerRight: { x: 700, y: 420, maxHp: 1500, damage: 50, range: 110 },
    playerKing: { x: 450, y: 480, maxHp: 3000, damage: 70, range: 130 },
    enemyLeft: { x: 200, y: 180, maxHp: 1500, damage: 50, range: 110 },
    enemyRight: { x: 700, y: 180, maxHp: 1500, damage: 50, range: 110 },
    enemyKing: { x: 450, y: 120, maxHp: 3000, damage: 70, range: 130 }
}
// range увеличен со 100 до 110 для боковых, со 120 до 130 для королевских
```

**Проверка:** Башни атакуют юнитов на дорожках

---

### **Задача C6: Исправление анимации и звуков в классе SoundFX**

**Проблема:** Некоторые звуки не загружаются

**Файл:** `js/audio/sound.js`

**Что нужно сделать:**
```javascript
class SoundFX {
    constructor() {
        this.sounds = {};
        this.enabled = true;
        // Добавить флаг готовности
        this.ready = false;
        this.loadAllSounds();
    }
    
    loadAllSounds() {
        const soundPaths = window.CONFIG?.SOUNDS || {};
        let loadedCount = 0;
        const totalSounds = Object.keys(soundPaths).length;
        
        for (let key in soundPaths) {
            const audio = new Audio();
            audio.src = soundPaths[key];
            audio.preload = 'auto';
            audio.addEventListener('canplaythrough', () => {
                loadedCount++;
                if (loadedCount === totalSounds) {
                    this.ready = true;
                    console.log('✅ Все звуки загружены');
                }
            });
            this.sounds[key] = audio;
        }
    }
    
    play(soundName) {
        if (!this.enabled || !this.ready) return;
        const sound = this.sounds[soundName];
        if (sound) {
            sound.currentTime = 0;
            sound.play().catch(e => console.log(`🔇 Звук ${soundName} заблокирован`));
        }
    }
}
```

**Проверка:** Звуки работают стабильно

---

### **Задача C7: Скорость атаки юнитов**

**Проблема:** Юниты атакуют слишком быстро

**Файл:** `js/config/config.js`

**Что нужно сделать:**
```javascript
CARDS: {
    knight: {
        // ...
        attackSpeed: 0.9,  // атак в секунду (было 0.9)
    },
    archer: {
        // ...
        attackSpeed: 1.0,  // было 1.2 (чуть медленнее)
    },
    mage: {
        // ...
        attackSpeed: 1.2,  // было 1.5 (маг медленнее, но сильнее)
    }
}
```

**Что проверить в unit.js:**
- В методе `attack()` после атаки: `this.attackCooldown = 1 / this.attackSpeed`
- Или использовать `this.attackSpeed` как задержку в секундах

**Проверка:** Скорость атаки сбалансирована

</details>

---

<details><summary><strong>📝 **Инструкция для Лидов команд</strong></summary>

### **Ваша роль:**
1. **Не пишете код** - вы менеджер и наставник
2. **Распределяете задачи** между участниками команды
3. **Объясняете путь решения** - показываете файл, класс, метод
4. **Проверяете результат** - тестируете в браузере
5. **Одобряете PR** или отправляете на доработку

### **Как работать с участником:**

```markdown
1. "Сейчас твоя задача - [описание]"
2. "Нужно изменить файл [путь к файлу]"
3. "Ищи метод [название метода] и в нем добавь [что именно]"
4. "После изменений сохрани файл и обнови страницу"
5. "Проверь: [что должно произойти]"
6. "Если работает - создай PR с названием 'PR #X - Команда/ЗадачаY'"
```

### **Пример диалога:**

> **Лид:** "Вася, твоя задача - исправить мосты. Открой файл js/graphics/graphics.js"
>
> **Лид:** "Найди метод drawBridge(x, y) - он примерно на строке 150"
>
> **Лид:** "Увеличь bridgeWidth с 60 до 80, и bridgeHeight с 25 до 20"
>
> **Лид:** "Добавь тень под мостом для красоты - вот так: this.ctx.fillStyle = 'rgba(0,0,0,0.3)' и рисуй на 2px ниже"
>
> **Вася:** "Сделал, проверяю... работает!"
>
> **Лид:** "Отлично, создавай PR с названием 'PR #V1 - View/Мосты' и я проверю"

### **Чеклист проверки PR:**
- [ ] Изменения только в рамках задачи
- [ ] Код работает без ошибок в консоли
- [ ] Нет лишних console.log
- [ ] Название PR соответствует формату
- [ ] Протестировано в браузере

---

## 📋 **Шаблон для PR**

```markdown
## Задача #[номер]
**Команда:** [State/View/Core]
**Участник:** [Имя]

### Изменения:
- Файл: [путь]
- Что сделано: [описание]

### Проверка:
- [ ] Изменения работают
- [ ] Нет регрессий
- [ ] Консоль чиста

### Тестирование:
- [ ] Ручное тестирование выполнено
```

---

## 🎯 **Приоритеты задач**

| Приоритет | Задачи | Команда |
|-----------|--------|---------|
| 🔴 HIGH | S1 (раздельный эликсир), V1 (мосты), C1 (пути) | Все |
| 🟡 MEDIUM | S2 (поиск цели), V4 (разрушенные башни), C3 (ИИ) | Все |
| 🟢 LOW | S5 (перезарядка руки), V7 (подсветка), C7 (скорость) | Все |

---

> [!TIP]
> **Советы для лидов:**
> 1. Начинайте с HIGH приоритета - это критические баги
> 2. Давайте обратную связь сразу после проверки
> 3. Поощряйте участников задавать вопросы
> 4. Если участник застрял - помогите найти правильный путь, не пишите код за него

---

**GO! 🚀**
</details>
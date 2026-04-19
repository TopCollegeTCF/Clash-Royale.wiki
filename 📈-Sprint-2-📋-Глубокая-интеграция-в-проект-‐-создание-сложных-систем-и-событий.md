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

## 📋 **Итоговое руководство по интеграции**

> [!NOTE]
> **Обновлено 19.04.2026**

### **Пошаговая интеграция:**

1. **Команда State & UI** выполняет свои задачи и создает PR
2. **Команда View** выполняет задачи и создает PR
3. **Команда Core** выполняет задачи и создает PR
4. Все PR сливаются в ветку `feature/gameplay-refactoring`
5. Проводится интеграционное тестирование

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
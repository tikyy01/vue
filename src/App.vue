<script>
export default {
  name: 'App',
  data() {
    return {
      styles: {
        hidden: true
      },
      showStatus: 'скрыта',
      isValid: true,
      isDisabled: true
    }
  },
  methods: {
    toggleItem: function() {
      this.styles.hidden = !this.styles.hidden;
      this.showStatus = this.styles.hidden ? 'скрыта' : 'показана';
    }
  }
}
</script>

<template>
  <div class="birkin-container">
    <h1>Кроссовки Nike в коллаборации с Off White</h1>
    
    <!-- Инлайн объект с CSS классами -->
    <p :class="{luxury: true, basic: false}">
      Nike Air Force 1 Off-White Mid — это роскошный аксессуар, созданный для ценителей изысканного уличного стиля.
    </p>
    
    <!-- Задание: CSS классы через data -->
    <p :class="{valid: isValid, disabled: isDisabled}">
      Кроссовки Nike Air Force 1 Off-White Mid: валидный объект коллекционирования с ограниченной доступностью.
    </p>
    
    <!-- Задание: Стилизация через атрибут style -->
    <p :style="{fontWeight: 'bold', fontStyle: 'italic'}">
      Эксклюзивная коллекция кроссовок Nike Air Force 1 Off-White Mid доступна только избранным клиентам.
    </p>
    
    <!-- Элемент со скрытием -->
    <p :class="styles">
      Эксклюзивная информация о коллекционных кроссовках Nike Air Force 1 Off-White Mid.
    </p>
    
    <!-- Кнопка для тогглинга -->
    <button @click="toggleItem" class="toggle-btn">
      {{ styles.hidden ? 'Показать' : 'Скрыть' }} информацию
    </button>
    
    <p class="status">Статус: {{ showStatus }}</p>
    
    <p>Легендарная модель (в рамках коллаборации) была создана в 2022 году и мгновенно стала иконой моды.</p>
    <p>Каждая пара Nike Air Force 1 Off-White Mid изготавливается вручную одним мастером , что делает ее уникальной..</p>
  </div>
</template>

<style>
.birkin-container {
  max-width: 800px;
  margin: 40px auto;
  padding: 30px;
  background-color: #faf8f5;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(139, 115, 85, 0.1);
}

h1 {
  color: #8b7355;
  text-align: center;
  font-family: 'Georgia', serif;
  margin-bottom: 30px;
  font-size: 32px;
}

p {
  padding: 20px;
  margin: 15px 0;
  border-radius: 8px;
  background-color: white;
  font-family: 'Arial', sans-serif;
  line-height: 1.6;
  color: #5d4037;
  box-shadow: 0 2px 8px rgba(139, 115, 85, 0.08);
  border: 1px solid #e8d4b2;
}

/* Классы из инлайн объекта */
.luxury {
  background-color: #f5f0e6 !important;
  border-left: 4px solid #a0522d !important;
  color: #5d4037 !important;
}

.basic {
  background-color: #e8f4f8 !important;
  border-left: 4px solid #4682b4 !important;
}

/* Классы из задания (через data) */
.valid {
  background-color: #f0f9eb !important;
  border-left: 4px solid #67c23a !important;
  color: #3c763d !important;
}

.disabled {
  background-color: #fef0f0 !important;
  border-left: 4px solid #f56c6c !important;
  color: #a94442 !important;
  opacity: 0.8;
}

/* Класс для скрытия */
.hidden {
  display: none !important;
}

/* Кнопка */
.toggle-btn {
  background-color: #a0522d;
  color: white;
  padding: 12px 25px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin: 15px 0;
  font-size: 16px;
  font-weight: 500;
  transition: background-color 0.3s;
  display: block;
  width: 200px;
  margin: 20px auto;
}

.toggle-btn:hover {
  background-color: #8b4513;
}

.status {
  background-color: #fffaf0 !important;
  text-align: center;
  font-weight: 500;
  color: #8b7355;
  border: 1px solid #e8d4b2 !important;
}
</style>
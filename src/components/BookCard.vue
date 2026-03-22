<template>
  <div class="book-card" :class="{ completed: book.completed }">
    <div class="book-info">
      <h3>{{ book.title }}</h3>
      <p class="author">{{ book.author }}</p>
      <span class="genre">{{ book.genre }}</span>
    </div>
    
    <div class="book-actions">
      <!-- Рейтинг звездочками (только для прочитанных) -->
      <div v-if="book.completed" class="rating">
        <span 
          v-for="star in 5" 
          :key="star"
          @click="rateBook(star)"
          class="star"
        >
          {{ star <= book.rating ? '★' : '☆' }}
        </span>
        <span class="rating-text">{{ book.rating }}/5</span>
      </div>
      
      <!-- Кнопки действий -->
      <button 
        @click="$emit('toggle')" 
        class="btn" 
        :class="book.completed ? 'btn-secondary' : 'btn-primary'"
      >
        {{ book.completed ? 'Не прочитана' : 'Прочитана' }}
      </button>
      
      <button 
        @click="$emit('delete')" 
        class="btn btn-danger"
      >
        Удалить
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps(['book'])
const emit = defineEmits(['toggle', 'delete', 'rate'])

const rateBook = (rating) => {
  emit('rate', rating)
}
</script>

<style scoped>
.book-card {
  background: white;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s;
}

.book-card.completed {
  background: #f0f7f0;
  opacity: 0.9;
}

.book-info {
  flex: 1;
}

.book-info h3 {
  margin-bottom: 4px;
  color: #333;
}

.author {
  color: #666;
  font-size: 0.9em;
  margin-bottom: 4px;
}

.genre {
  background: #e0e0e0;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.8em;
  display: inline-block;
}

.book-actions {
  display: flex;
  gap: 8px;
  align-items: center;
  flex-wrap: wrap;
}

.rating {
  display: flex;
  gap: 2px;
  align-items: center;
}

.rating .star {
  font-size: 20px;
  cursor: pointer;
  color: gold;
  transition: transform 0.2s;
}

.rating .star:hover {
  transform: scale(1.2);
}

.rating-text {
  margin-left: 5px;
  font-size: 0.8em;
  color: #666;
}

.btn {
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9em;
  transition: background 0.3s;
}

.btn-primary {
  background: #4CAF50;
  color: white;
}

.btn-primary:hover {
  background: #45a049;
}

.btn-secondary {
  background: #2196F3;
  color: white;
}

.btn-secondary:hover {
  background: #1e87db;
}

.btn-danger {
  background: #f44336;
  color: white;
}

.btn-danger:hover {
  background: #da190b;
}

@media (max-width: 600px) {
  .book-card {
    flex-direction: column;
    text-align: center;
  }
  
  .book-actions {
    margin-top: 10px;
    justify-content: center;
  }
}
</style>
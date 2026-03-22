<template>
  <div class="col">
    <div class="card h-100 shadow-sm" :class="{ 'border-success': book.completed }">
      <!-- Обложка книги -->
      <div v-if="book.coverUrl" class="card-img-top text-center p-3 bg-light">
        <img 
          :src="book.coverUrl" 
          :alt="book.title"
          class="img-fluid"
          style="max-height: 150px; object-fit: contain"
          @error="handleImageError"
        />
      </div>
      <div v-else class="card-img-top text-center p-5 bg-light">
        <span class="display-1">📚</span>
      </div>

      <div class="card-body">
        <div class="d-flex justify-content-between align-items-start mb-2">
          <h5 class="card-title mb-0" :class="{ 'text-success text-decoration-line-through': book.completed }">
            {{ book.title }}
          </h5>
          <span class="badge bg-secondary">{{ book.genre }}</span>
        </div>
        
        <p class="card-text text-muted small mb-2">
          <i class="bi bi-person"></i> {{ book.author }}
        </p>
        
        <p class="card-text" v-if="book.description">
          {{ book.description.length > 100 ? book.description.slice(0, 100) + '...' : book.description }}
        </p>
        
        <!-- Рейтинг звездочками -->
        <div v-if="book.completed" class="mb-2">
          <span class="text-warning me-2">⭐ Рейтинг:</span>
          <span 
            v-for="star in 5" 
            :key="star"
            @click="$emit('rate', star)"
            class="star"
            :class="{ 'text-warning': star <= book.rating, 'text-secondary': star > book.rating }"
            style="cursor: pointer; font-size: 1.2rem;"
          >
            ★
          </span>
          <span class="ms-2 text-muted small">{{ book.rating || 0 }}/5</span>
        </div>
      </div>

      <div class="card-footer bg-transparent">
        <div class="d-flex gap-2">
          <button 
            @click="$emit('toggle')" 
            class="btn btn-sm flex-grow-1"
            :class="book.completed ? 'btn-outline-secondary' : 'btn-outline-success'"
          >
            <i :class="book.completed ? 'bi bi-x-circle' : 'bi bi-check-circle'"></i>
            {{ book.completed ? 'Не прочитано' : 'Прочитано' }}
          </button>
          
          <button @click="$emit('delete')" class="btn btn-sm btn-outline-danger">
            <i class="bi bi-trash"></i> Удалить
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps(['book'])
defineEmits(['toggle', 'delete', 'rate'])

const handleImageError = (e) => {
  e.target.style.display = 'none'
  e.target.parentElement.innerHTML = '<span class="display-1">📚</span>'
}
</script>

<style scoped>
.star {
  transition: transform 0.2s;
}

.star:hover {
  transform: scale(1.2);
}

.card {
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-5px);
}

.border-success {
  border-width: 2px;
}
</style>
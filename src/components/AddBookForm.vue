<template>
  <form @submit.prevent="handleSubmit" class="card p-4 mb-4 shadow-sm">
    <h2 class="h4 mb-3 text-primary">📚 Добавить новую книгу</h2>

    <div class="mb-3">
      <label class="form-label">Название книги *</label>
      <input 
        v-model="formData.title" 
        type="text" 
        class="form-control"
        placeholder="Введите название"
        required 
      />
    </div>

    <div class="mb-3">
      <label class="form-label">Автор *</label>
      <input 
        v-model="formData.author" 
        type="text" 
        class="form-control"
        placeholder="Введите имя автора"
        required 
      />
    </div>

    <div class="mb-3">
      <label class="form-label">Жанр *</label>
      <select v-model="formData.genre" class="form-select" required>
        <option value="">Выберите жанр</option>
        <option value="Роман">📖 Роман</option>
        <option value="Фантастика">🚀 Фантастика</option>
        <option value="Детектив">🔍 Детектив</option>
        <option value="Научная">🔬 Научная</option>
        <option value="Поэзия">📝 Поэзия</option>
        <option value="Классика">📜 Классика</option>
      </select>
    </div>

    <div class="mb-3">
      <label class="form-label">Описание</label>
      <textarea 
        v-model="formData.description" 
        class="form-control"
        rows="3"
        placeholder="Краткое описание книги..."
      ></textarea>
    </div>

    <div class="mb-3">
      <label class="form-label">URL обложки (необязательно)</label>
      <input 
        v-model="formData.coverUrl" 
        type="url" 
        class="form-control"
        placeholder="https://example.com/cover.jpg"
      />
    </div>

    <button type="submit" class="btn btn-success w-100">
      <i class="bi bi-plus-circle"></i> Добавить книгу
    </button>
  </form>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['add-book'])

const formData = reactive({
  title: '',
  author: '',
  genre: '',
  description: '',
  coverUrl: ''
})

const handleSubmit = () => {
  if (formData.title && formData.author && formData.genre) {
    emit('add-book', { ...formData })
    // Очистка формы
    formData.title = ''
    formData.author = ''
    formData.genre = ''
    formData.description = ''
    formData.coverUrl = ''
  }
}
</script>

<style scoped>
.add-form {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  margin-bottom: 20px;
}

.add-form h2 {
  margin-bottom: 15px;
  color: #333;
  font-size: 1.3em;
}

.form-group {
  margin-bottom: 15px;
}

.form-group input,
.form-group select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1em;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: #4CAF50;
}

.btn-submit {
  width: 100%;
  padding: 12px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1em;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-submit:hover {
  background: #45a049;
}
</style>
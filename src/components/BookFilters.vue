<template>
  <div class="card p-4 mb-4 shadow-sm">
    <div class="row g-3">
      <!-- Поиск -->
      <div class="col-md-6">
        <label class="form-label">🔍 Поиск</label>
        <input 
          :value="searchQuery"
          @input="$emit('update:searchQuery', $event.target.value)"
          type="text" 
          class="form-control"
          placeholder="Поиск по названию или автору..." 
        />
      </div>

      <!-- Сортировка -->
      <div class="col-md-3">
        <label class="form-label">📊 Сортировать по</label>
        <select 
          :value="sortBy"
          @change="$emit('update:sortBy', $event.target.value)"
          class="form-select"
        >
          <option value="title">Названию</option>
          <option value="author">Автору</option>
          <option value="date">Дате добавления</option>
        </select>
      </div>

      <!-- Порядок сортировки -->
      <div class="col-md-3">
        <label class="form-label">🔄 Порядок</label>
        <select 
          :value="sortOrder"
          @change="$emit('update:sortOrder', $event.target.value)"
          class="form-select"
        >
          <option value="asc">По возрастанию</option>
          <option value="desc">По убыванию</option>
        </select>
      </div>
    </div>

    <!-- Фильтры -->
    <div class="mt-3">
      <div class="btn-group w-100" role="group">
        <button 
          v-for="option in filterOptions" 
          :key="option.value"
          @click="$emit('update:filter', option.value)"
          :class="['btn', filter === option.value ? 'btn-primary' : 'btn-outline-primary']"
        >
          {{ option.label }}
        </button>
      </div>
    </div>

    <!-- Статистика -->
    <div class="mt-3 pt-3 border-top">
      <div class="row text-center">
        <div class="col">
          <span class="badge bg-primary fs-6">📚 Всего: {{ total }}</span>
        </div>
        <div class="col">
          <span class="badge bg-success fs-6">✅ Прочитано: {{ completed }}</span>
        </div>
        <div class="col">
          <span class="badge bg-warning fs-6">📖 Осталось: {{ total - completed }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  filter: String,
  books: Array,
  searchQuery: String,
  sortBy: String,
  sortOrder: String
})

defineEmits(['update:filter', 'update:searchQuery', 'update:sortBy', 'update:sortOrder'])

const filterOptions = [
  { value: 'all', label: 'Все' },
  { value: 'unread', label: 'Непрочитанные' },
  { value: 'read', label: 'Прочитанные' }
]

const total = computed(() => props.books?.length || 0)
const completed = computed(() => props.books?.filter(b => b.completed).length || 0)
</script>
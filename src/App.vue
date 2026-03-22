<template>
  <div class="container py-4">
    <!-- Заголовок -->
    <div class="text-center mb-4">
      <h1 class="display-3 text-primary">📚 Менеджер книг</h1>
      <p class="lead">Управляй своей библиотекой с удовольствием</p>
    </div>

    <div class="row">
      <div class="col-lg-4">
        <AddBookForm @add-book="addBook" />
      </div>

      <div class="col-lg-8">
        <BookFilters 
          v-model:filter="currentFilter"
          v-model:searchQuery="searchQuery"
          v-model:sortBy="sortBy"
          v-model:sortOrder="sortOrder"
          :books="books"
        />

        <div v-if="filteredBooks.length === 0" class="text-center py-5">
          <div class="display-1 mb-3">📭</div>
          <h3>Книги не найдены</h3>
          <p class="text-muted">Добавьте первую книгу или измените параметры поиска</p>
        </div>

        <div v-else class="row g-4">
          <BookCard 
            v-for="book in filteredBooks" 
            :key="book.id"
            :book="book"
            @toggle="toggleBook(book.id)"
            @delete="deleteBook(book.id)"
            @rate="rateBook(book.id, $event)"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import AddBookForm from './components/AddBookForm.vue'
import BookFilters from './components/BookFilters.vue'
import BookCard from './components/BookCard.vue'

// Состояние книг с загрузкой из localStorage
const books = ref([])

// Загрузка сохраненных книг
const savedBooks = localStorage.getItem('books')
if (savedBooks) {
  books.value = JSON.parse(savedBooks)
}

// Состояния фильтрации, поиска и сортировки
const currentFilter = ref('all')
const searchQuery = ref('')
const sortBy = ref('date')
const sortOrder = ref('desc')

// Сохранение изменений в localStorage
watch(books, (newBooks) => {
  localStorage.setItem('books', JSON.stringify(newBooks))
}, { deep: true })

// Добавление книги
const addBook = (bookData) => {
  const newBook = {
    id: Date.now(),
    ...bookData,
    completed: false,
    rating: 0,
    createdAt: new Date().toISOString()
  }
  books.value.push(newBook)
}

// Переключение статуса
const toggleBook = (id) => {
  const book = books.value.find(b => b.id === id)
  if (book) {
    book.completed = !book.completed
    if (!book.completed) {
      book.rating = 0
    }
  }
}

// Оценка книги
const rateBook = (id, rating) => {
  const book = books.value.find(b => b.id === id)
  if (book && book.completed) {
    book.rating = rating
  }
}

// Удаление книги
const deleteBook = (id) => {
  if (confirm('Удалить эту книгу?')) {
    books.value = books.value.filter(b => b.id !== id)
  }
}

// Фильтрация, поиск и сортировка книг
const filteredBooks = computed(() => {
  let result = books.value
    
  // Фильтрация по статусу
  result = result.filter(book => {
    if (currentFilter.value === 'unread') return !book.completed
    if (currentFilter.value === 'read') return book.completed
    return true
  })
  
  // Поиск
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    result = result.filter(book => 
      book.title.toLowerCase().includes(query) || 
      book.author.toLowerCase().includes(query)
    )
  }
  
  // Сортировка
  result = [...result].sort((a, b) => {
    let comparison = 0
    switch (sortBy.value) {
      case 'title':
        comparison = a.title.localeCompare(b.title)
        break
      case 'author':
        comparison = a.author.localeCompare(b.author)
        break
      case 'date':
        comparison = new Date(b.createdAt) - new Date(a.createdAt)
        break
      default:
        comparison = 0
    }
    return sortOrder.value === 'asc' ? comparison : -comparison
  })
  
  return result
})
</script>
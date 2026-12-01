<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import apiClient from '../api.js'
import { formatPrice } from '../utils/format.js'
import Pagination from '../components/Pagination.vue'

const route = useRoute()
const router = useRouter()
const products = ref([])
const categories = ref([])
const keyword = ref('')
const minPrice = ref('')
const maxPrice = ref('')
const selectedCategory = ref(route.query.category || '')
const currentPage = ref(0)
const totalPages = ref(0)

const loadProducts = async () => {
  const response = await apiClient.get('/portal/products/search', {
    params: {
      keyword: keyword.value || undefined,
      minPrice: minPrice.value === '' ? undefined : minPrice.value,
      maxPrice: maxPrice.value === '' ? undefined : maxPrice.value,
      categoryId: selectedCategory.value || undefined,
      page: currentPage.value,
      size: 10
    }
  })
  products.value = response.data.content
  totalPages.value = response.data.totalPages
}

const handleSearch = () => {
  currentPage.value = 0
  loadProducts()
}

const handlePageChange = (page) => {
  currentPage.value = page
  loadProducts()
}

onMounted(async () => {
  await loadProducts()
  const categoryResponse = await apiClient.get('/portal/categories')
  categories.value = categoryResponse.data
})
</script>

<template>
  <div>
    <div style="display: flex; gap: 10px; align-items: center; flex-wrap: wrap;">
      <input v-model="keyword" type="text" placeholder="Tìm sản phẩm..." style="padding: 8px; width: 220px;" />
      <input v-model="minPrice" type="number" min="0" placeholder="Giá từ" style="padding: 8px; width: 120px;" />
      <input v-model="maxPrice" type="number" min="0" placeholder="Giá đến" style="padding: 8px; width: 120px;" />
      <select v-model="selectedCategory" style="padding: 8px;">
        <option value="">Tất cả</option>
        <option v-for="category in categories" :key="category.id" :value="category.id">
          {{ category.name }}
        </option>
      </select>
      <button @click="handleSearch" style="padding: 8px 16px; cursor: pointer;">Tìm kiếm</button>
    </div>

    <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 20px; margin-top: 20px;">
      <div
        v-for="product in products"
        :key="product.id"
        @click="router.push(`/products/${product.id}`)"
        style="border: 1px solid #ccc; padding: 12px; cursor: pointer;"
      >
        <img
          v-if="product.imageUrl"
          :src="product.imageUrl"
          style="width: 100%; height: 160px; object-fit: cover;"
        />
        <div v-else style="width: 100%; height: 160px; background-color: #eee;"></div>
        <h3>{{ product.name }}</h3>
        <p>{{ formatPrice(product.price) }}</p>
        <p>{{ product.categoryName }}</p>
      </div>
    </div>

    <Pagination :current-page="currentPage" :total-pages="totalPages" @page-change="handlePageChange" />
  </div>
</template>

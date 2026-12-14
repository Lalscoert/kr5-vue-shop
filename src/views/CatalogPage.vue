<script setup>
import { ref, computed } from 'vue'
import { products } from '../data/products.js'
import CatalogControls from '../components/CatalogControls.vue'
import ProductList from '../components/ProductList.vue'

const emit = defineEmits(['add-to-cart'])

const search = ref('')
const category = ref('all')
const sort = ref('default')

const visibleProducts = computed(() => {
  let result = [...products]
  const query = search.value.trim().toLowerCase()

  result = result.filter(product =>
    product.title.toLowerCase().includes(query)
  )

  if (category.value !== 'all') {
    result = result.filter(product =>
      product.category === category.value
    )
  }

  if (sort.value === 'price-asc') {
    result.sort((a, b) => a.price - b.price)
  } else if (sort.value === 'price-desc') {
    result.sort((a, b) => b.price - a.price)
  } else if (sort.value === 'title-asc') {
    result.sort((a, b) => a.title.localeCompare(b.title, 'ru'))
  }

  return result
})
</script>

<template>
  <section>
    <h2>Каталог товаров</h2>

    <CatalogControls
      v-model:search="search"
      v-model:category="category"
      v-model:sort="sort"
    />

    <p>Найдено товаров: {{ visibleProducts.length }}</p>

    <ProductList
      :products="visibleProducts"
      @add-to-cart="emit('add-to-cart', $event)"
    />
  </section>
</template>
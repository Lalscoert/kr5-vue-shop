<script setup>
import ProductCard from './ProductCard.vue'

defineProps({
  products: Array
})

const emit = defineEmits(['add-to-cart'])
</script>

<template>
  <p v-if="products.length === 0" class="empty">
    Товары не найдены.
  </p>

  <div v-else class="products-grid">
    <ProductCard
      v-for="product in products"
      :key="product.id"
      :product="product"
      @add-to-cart="emit('add-to-cart', $event)"
    />
  </div>
</template>
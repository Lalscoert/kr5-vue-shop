<script setup>
import { ref, computed } from 'vue'
import AppHeader from './components/AppHeader.vue'

const cart = ref([])

const addedCount = computed(() =>
  cart.value.reduce((sum, item) => sum + item.quantity, 0)
)

function handleAddToCart(product) {
  if (!product.isAvailable) return

  const existing = cart.value.find(item => item.id === product.id)

  if (existing) {
    existing.quantity++
  } else {
    cart.value.push({
      ...product,
      quantity: 1
    })
  }
}

function removeFromCart(id) {
  const item = cart.value.find(item => item.id === id)

  if (!item) return

  item.quantity--

  if (item.quantity === 0) {
    cart.value = cart.value.filter(item => item.id !== id)
  }
}
</script>

<template>
  <AppHeader :added-count="addedCount" />

  <main class="container">
    <RouterView v-slot="{ Component }">
      <component
        :is="Component"
        :cart="cart"
        @add-to-cart="handleAddToCart"
        @remove-from-cart="removeFromCart"
      />
    </RouterView>
  </main>
</template>
<script setup>
import { products } from '../data/products.js'
import ProductList from '../components/ProductList.vue'

const emit = defineEmits(['add-to-cart'])

const popularProducts = products.slice(0, 3)
</script>

<template>
  <section class="home-hero">
    <div>
      <h1>Добро пожаловать в Vue Shop!</h1>

      <p>
        Электроника, бытовая техника и товары для дома
        по доступным ценам.
      </p>

      <RouterLink class="button-link" to="/catalog">
        Перейти в каталог
      </RouterLink>
    </div>

    <img src="/images/product-5.png" alt="Кофемашина">
  </section>

  <section class="home-section">
    <h2>Популярные товары</h2>

    <ProductList
      :products="popularProducts"
      @add-to-cart="emit('add-to-cart', $event)"
    />
  </section>
</template>
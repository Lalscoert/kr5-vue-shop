<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { products } from '../data/products.js'

const route = useRoute()

const product = computed(() =>
  products.find(item =>
    item.id === Number(route.params.productId)
  )
)
</script>

<template>
  <section>
    <RouterLink to="/catalog">
      ← Назад в каталог
    </RouterLink>

    <article v-if="product" class="product-details">
      <img :src="product.image" :alt="product.title">

      <div>
        <h1>{{ product.title }}</h1>
        <p>{{ product.description }}</p>
        <p>Рейтинг: {{ product.rating }} / 5</p>

        <h2>{{ product.price.toLocaleString('ru-RU') }} руб.</h2>

        <p v-if="product.isAvailable" class="available">
          В наличии
        </p>

        <p v-else class="unavailable">
          Нет в наличии
        </p>

        <RouterLink
          v-if="product.isAvailable"
          class="button-link"
          to="/order"
        >
          Оформить заявку
        </RouterLink>
      </div>
    </article>

    <p v-else class="empty">
      Товар не найден.
    </p>
  </section>
</template>
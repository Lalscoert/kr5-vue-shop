<script setup>
defineProps({
  product: Object
})

const emit = defineEmits(['add-to-cart'])
</script>

<template>
  <article class="product-card">
    <img :src="product.image" :alt="product.title">

    <h3>{{ product.title }}</h3>
    <p>{{ product.description }}</p>
    <p>Рейтинг: {{ product.rating }} / 5</p>

    <strong class="price">
      {{ product.price.toLocaleString('ru-RU') }} руб.
    </strong>

    <span v-if="product.isAvailable" class="available">
      В наличии
    </span>
    <span v-else class="unavailable">
      Нет в наличии
    </span>

    <RouterLink :to="'/catalog/' + product.id">
      Подробнее
    </RouterLink>

    <button
      :disabled="!product.isAvailable"
      @click="emit('add-to-cart', product)"
    >
      {{ product.isAvailable ? 'В корзину' : 'Недоступно' }}
    </button>
  </article>
</template>
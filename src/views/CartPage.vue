<script setup>
import { computed } from 'vue'

const props = defineProps({
  cart: Array
})

const emit = defineEmits([
  'add-to-cart',
  'remove-from-cart'
])

const totalPrice = computed(() =>
  props.cart.reduce((sum, item) =>
    sum + item.price * item.quantity, 0
  )
)

const totalQuantity = computed(() =>
  props.cart.reduce((sum, item) =>
    sum + item.quantity, 0
  )
)
</script>

<template>
  <section class="cart-page">
    <h2>Корзина</h2>

    <p v-if="cart.length === 0" class="empty">
      Корзина пуста.
    </p>

    <div v-else class="cart-content">

      <div
        v-for="item in cart"
        :key="item.id"
        class="cart-item"
      >
        <img :src="item.image" :alt="item.title">

        <div class="cart-info">
          <h3>{{ item.title }}</h3>
          <p>{{ item.price.toLocaleString('ru-RU') }} руб.</p>
        </div>

        <div class="cart-quantity">
          <button @click="emit('remove-from-cart', item.id)">
            −
          </button>

          <strong>{{ item.quantity }}</strong>

          <button @click="emit('add-to-cart', item)">
            +
          </button>
        </div>

        <strong>
          {{ (item.price * item.quantity).toLocaleString('ru-RU') }} руб.
        </strong>
      </div>

      <div class="cart-total">
        <p>Всего товаров: {{ totalQuantity }}</p>

        <h2>
          Итого: {{ totalPrice.toLocaleString('ru-RU') }} руб.
        </h2>

        <RouterLink class="button-link" to="/order">
          Оформить заявку
        </RouterLink>
      </div>

    </div>

    <RouterLink class="button-link" to="/catalog">
      Продолжить покупки
    </RouterLink>
  </section>
</template>
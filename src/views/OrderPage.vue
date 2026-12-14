<script setup>
import { reactive, computed, ref } from 'vue'

const initialFormData = {
  name: '',
  email: '',
  phone: '',
  comment: ''
}

const formData = reactive({ ...initialFormData })
const submitted = ref(false)
const message = ref('')

const errors = computed(() => {
  const result = {}

  if (formData.name.trim().length < 2) {
    result.name = 'Введите имя'
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email.trim())) {
    result.email = 'Введите корректный email'
  }

  if (!/^[78]\d{10}$/.test(formData.phone.replace(/\D/g, ''))) {
    result.phone = 'Введите корректный номер телефона'
  }

  return result
})

function handleSubmit() {
  submitted.value = true

  if (Object.keys(errors.value).length > 0) {
    message.value = 'Проверьте поля формы'
    return
  }

  console.table({ ...formData })

  Object.assign(formData, initialFormData)
  submitted.value = false
  message.value = 'Заявка успешно прошла проверку'
}

function resetForm() {
  Object.assign(formData, initialFormData)
  submitted.value = false
  message.value = ''
}
</script>

<template>
  <section>
    <h2>Оформление заявки</h2>

    <form class="order-form" @submit.prevent="handleSubmit" novalidate>
      <label>
        Имя
        <input v-model="formData.name" type="text">
      </label>

      <span v-if="submitted && errors.name" class="unavailable">
        {{ errors.name }}
      </span>

      <label>
        Email
        <input v-model="formData.email" type="email">
      </label>

      <span v-if="submitted && errors.email" class="unavailable">
        {{ errors.email }}
      </span>

      <label>
        Телефон
        <input v-model="formData.phone" type="tel">
      </label>

      <span v-if="submitted && errors.phone" class="unavailable">
        {{ errors.phone }}
      </span>

      <label>
        Комментарий
        <textarea v-model="formData.comment" rows="4"></textarea>
      </label>

      <button type="submit">Отправить заявку</button>

      <button type="button" @click="resetForm">
        Очистить
      </button>

      <p v-if="message">{{ message }}</p>
    </form>
  </section>
</template>
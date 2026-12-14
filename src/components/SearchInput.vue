<script setup>
defineProps({
  modelValue: String
})

const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <input
    :value="modelValue"
    placeholder="Поиск товаров"
    @input="emit('update:modelValue', $event.target.value)"
  >
</template>
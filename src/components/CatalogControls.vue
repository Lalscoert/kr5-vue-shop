<script setup>
import SearchInput from './SearchInput.vue'

const search = defineModel('search')
const category = defineModel('category')
const sort = defineModel('sort')
</script>

<template>
  <div class="catalog-controls">
    <SearchInput v-model="search" />

    <select v-model="category">
      <option value="all">Все категории</option>
      <option value="electronics">Электроника</option>
      <option value="home">Дом</option>
      <option value="kitchen">Кухня</option>
    </select>

    <select v-model="sort">
      <option value="default">По умолчанию</option>
      <option value="price-asc">Сначала дешевле</option>
      <option value="price-desc">Сначала дороже</option>
      <option value="title-asc">По алфавиту</option>
    </select>
  </div>
</template>
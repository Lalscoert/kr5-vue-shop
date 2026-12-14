<script setup>
defineProps({
  addedCount: Number
})
</script>

<template>
  <header class="site-header">
    <div class="header-inner">
        <h1>
            <RouterLink to="/" class="brand">
                 Vue Shop
            </RouterLink>
        </h1>

      <nav class="site-nav">
        <RouterLink to="/">Главная</RouterLink>
        <RouterLink to="/catalog">Каталог</RouterLink>
        <RouterLink to="/cart">
          Корзина ({{ addedCount }})
        </RouterLink>
      </nav>
    </div>
  </header>
</template>
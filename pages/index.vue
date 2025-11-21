<script setup>
const localePath = useLocalePath()
useHead({
  title: 'Home'
})
</script>

<template>
  <div class="container">
    <h1 class="text-blue-500 font-bold">{{ $t('welcome') }}</h1>
    <p class="mt-4 text-gray-600">{{ $t('description') }}</p>
    <nav>
      <NuxtLink :to="localePath('index')">{{ $t('home') }}</NuxtLink> |
      <NuxtLink :to="localePath('about')">{{ $t('about') }}</NuxtLink>
    </nav>
  </div>
</template>

<style scoped>
.container {
  text-align: center;
  padding: 20px;
}
nav {
  margin-top: 20px;
}
a {
  margin: 0 10px;
  color: #00dc82;
  text-decoration: none;
}
</style>

<script setup>
const localePath = useLocalePath()
</script>

<template>
  <div class="container">
    <h1>{{ $t('about') }}</h1>
    <p>{{ $t('description') }}</p>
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

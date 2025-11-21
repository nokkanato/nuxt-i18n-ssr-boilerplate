<script setup>
useHead({
  title: 'Admin Dashboard',
  meta: [
    { name: 'robots', content: 'noindex, nofollow' }
  ]
})
</script>

<template>
  <div class="container mx-auto p-8">
    <h1 class="text-3xl font-bold text-red-600 mb-4">Admin Dashboard</h1>
    <div class="bg-yellow-100 border-l-4 border-yellow-500 text-yellow-700 p-4 mb-6" role="alert">
      <p class="font-bold">SEO Warning</p>
      <p>This page is hidden from search engines (noindex, nofollow).</p>
    </div>
    <p class="text-gray-700">Welcome to the secure admin area.</p>
  </div>
</template>

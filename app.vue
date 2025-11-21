<script setup>
const { locales } = useI18n()
const switchLocalePath = useSwitchLocalePath()

useHead({
  link: computed(() => {
    return locales.value.map(l => ({
      rel: 'alternate',
      hreflang: l.iso,
      href: `https://visrec.com${switchLocalePath(l.code)}`
    }))
  })
})
</script>

<template>
  <div>
    <NuxtPage />
  </div>
</template>

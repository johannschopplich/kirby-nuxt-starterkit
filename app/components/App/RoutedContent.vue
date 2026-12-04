<script setup lang="ts">
defineProps<{
  html?: string
}>()

function handleClick(event: MouseEvent) {
  const content = event.currentTarget as Element
  const link = (event.target as Element).closest('a')

  // The clicks `RouterLink` leaves to the browser, plus links around the content and
  // links that leave the site or download a file.
  if (
    !link ||
    !content.contains(link) ||
    link.origin !== window.location.origin ||
    /\b_blank\b/i.test(link.target) ||
    link.relList.contains('external') ||
    link.hasAttribute('download') ||
    event.defaultPrevented ||
    event.button !== 0 ||
    event.metaKey ||
    event.altKey ||
    event.ctrlKey ||
    event.shiftKey
  ) {
    return
  }

  // A file such as `/robots.txt` stays with the browser too, as the catch-all page
  // would claim its path.
  if (/\.\w+$/.test(link.pathname)) return

  event.preventDefault()
  // The router scrolls to an anchor, even one the URL already names.
  navigateTo(link.pathname + link.search + link.hash)
}
</script>

<template>
  <div v-if="html !== undefined" @click="handleClick" v-html="html" />
  <div v-else @click="handleClick">
    <slot />
  </div>
</template>

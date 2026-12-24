<script setup lang="ts">
import type { KirbyBlock } from 'kirby-types'

defineProps<{
  block: KirbyBlock<'quote'>
}>()
</script>

<template>
  <figure>
    <blockquote>
      <p v-html="block.content.text" />
    </blockquote>
    <figcaption v-if="block.content.citation" v-html="block.content.citation" />
  </figure>
</template>

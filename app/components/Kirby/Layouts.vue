<script setup lang="ts">
import type { KirbyLayout, KirbyLayoutColumnWidth } from 'kirby-types'

defineProps<{
  layouts: KirbyLayout[]
}>()

function span(width: KirbyLayoutColumnWidth, columns = 12) {
  const [a = '1', b = '1'] = width.split('/')
  return columns * (Number.parseInt(a) / Number.parseInt(b))
}
</script>

<template>
  <div>
    <section
      v-for="(layout, layoutIndex) in layouts"
      :id="layout.id"
      :key="layout.id"
      class="grid margin-xl"
      style="--gutter: 1.5rem"
    >
      <div
        v-for="(column, index) in layout.columns"
        :key="index"
        class="column"
        :style="`--columns: ${span(column.width)}`"
      >
        <KirbyBlocks
          :blocks="column.blocks"
          :is-above-fold="layoutIndex === 0"
          class="text"
        />
      </div>
    </section>
  </div>
</template>

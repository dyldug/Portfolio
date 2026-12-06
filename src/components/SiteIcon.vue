<script setup>
defineProps({ name: { type: String, default: 'arrow-up-right' } })
const paths = {
  'arrow-up-right': 'M6 18 18 6M6 6h12v12',
  'arrow-down': 'M12 4v16M5 13l7 7 7-7',
  'arrow-up': 'M12 20V4M5 11l7-7 7 7',
  'arrow-right': 'M4 12h16M13 5l7 7-7 7',
  'return': 'M20 5v9H4m6-6-6 6 6 6',
  'search': 'M21 21l-5-5M18 10a8 8 0 1 1-16 0 8 8 0 0 1 16 0',
  'sun': 'M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5M17 12a5 5 0 1 1-10 0 5 5 0 0 1 10 0',
  'moon': 'M21 13a9 9 0 0 1-10-10 9 9 0 1 0 10 10Z',
  'asterisk': 'M12 2v20M2 12h20M5 5l14 14M5 19 19 5',
  'terminal': 'm4 6 6 6-6 6m9 0h7',
  'layers': 'm12 3 9 5-9 5-9-5 9-5Zm-9 9 9 5 9-5M3 16l9 5 9-5',
  'chart': 'M4 3v17h17M8 14l4-5 4 3 5-7',
  'pause': 'M8 5v14M16 5v14',
  'play': 'm8 4 12 8-12 8V4Z',
  'close': 'm6 6 12 12M6 18 18 6',
  'check': 'm5 12 4 4L19 6',
}
</script>

<template>
  <svg class="site-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path :d="paths[name] || paths['arrow-up-right']" /></svg>
</template>

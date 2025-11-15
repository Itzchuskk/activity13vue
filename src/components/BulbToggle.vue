<script setup>
import { ref } from 'vue'

const on = ref(false)
const toggle = () => { on.value = !on.value }
</script>

<template>
  <div style="display:flex; gap:16px; align-items:center;">
    <div style="width:80px; height:80px; display:grid; place-items:center;">
      <svg viewBox="0 0 24 24" width="72" height="72" :style="{ filter: on ? 'drop-shadow(0 0 12px rgba(255, 221, 87, .9))' : 'none' }" aria-label="bulb">
        <path
          :fill="on ? '#FFDD57' : '#cbd5e1'"
          d="M9 21h6v-1H9v1zm.75-3h4.5c.414 0 .75-.336.75-.75V15.9c0-.24.086-.472.243-.653l.67-.772A6.46 6.46 0 0 0 19 9.5 7 7 0 1 0 5 9.5c0 1.57.54 3.015 1.49 4.175l.77.92c.15.18.24.41.24.65v1.005c0 .414.336.75.75.75zM12 3a6.5 6.5 0 0 1 6.5 6.5c0 1.39-.47 2.67-1.26 3.69l-.72.88c-.35.43-.54.97-.54 1.53v1.15h-7v-1.15c0-.56-.19-1.1-.54-1.53l-.72-.88A6.48 6.48 0 0 1 5.5 9.5 6.5 6.5 0 0 1 12 3z"/>
      </svg>
    </div>

    <button @click="toggle"
      style="padding:10px 16px; border-radius:10px; border:1px solid #e5e7eb; background:#111827; color:#fff; cursor:pointer;">
      {{ on ? 'Turn OFF' : 'Turn ON' }}
    </button>
  </div>
</template>

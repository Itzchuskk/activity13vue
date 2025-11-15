<script setup>
import BulbToggle from './components/BulbToggle.vue'
import StudentsTable from './components/StudentsTable.vue'
</script>

<template>
  <main style="max-width: 960px; margin: 40px auto; padding: 16px;">
    <h1 style="margin:0 0 24px;">Activity 13 – Vue</h1>

    <section style="margin-bottom: 40px; padding:16px; border:1px solid #e5e7eb; border-radius:12px;">
      <h2 style="margin:0 0 12px;">Ejercicio 1: Bombilla On/Off</h2>
      <BulbToggle />
    </section>

    <section style="padding:16px; border:1px solid #e5e7eb; border-radius:12px;">
      <h2 style="margin:0 0 12px;">Ejercicio 2: Tabla de estudiantes</h2>
      <StudentsTable />
    </section>
  </main>
</template>

<style>
:root { color-scheme: light dark; }
body { background: #fafafa; }
@media (prefers-color-scheme: dark) {
  body { background: #0b0b0b; color: #e5e7eb; }
  section { border-color:#2a2a2a !important; }
}
</style>

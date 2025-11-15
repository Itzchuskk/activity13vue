<script setup>
import { ref, computed } from 'vue'

const students = [
  { id: 1, firstName: "Lucía", lastName: "García", grade: 92 },
  { id: 2, firstName: "Mateo", lastName: "Hernández", grade: 78 },
  { id: 3, firstName: "Sofía", lastName: "Martínez", grade: 85 },
  { id: 4, firstName: "Diego", lastName: "López", grade: 67 },
  { id: 5, firstName: "Valentina", lastName: "Pérez", grade: 95 },
  { id: 6, firstName: "Daniel", lastName: "Ramírez", grade: 88 },
  { id: 7, firstName: "Camila", lastName: "Torres", grade: 73 },
  { id: 8, firstName: "Alejandro", lastName: "Flores", grade: 100 },
  { id: 9, firstName: "Isabella", lastName: "Ruiz", grade: 81 },
  { id: 10, firstName: "Sebastián", lastName: "Gómez", grade: 60 }
]

const query = ref('')

const filtered = computed(() => {
  const q = query.value.trim().toLowerCase()
  if (!q) return students
  return students.filter(s => s.firstName.toLowerCase().includes(q))
})
</script>

<template>
  <div>
    <input
      v-model="query"
      type="text"
      placeholder="Filtrar por nombre (e.g., Lucía)"
      style="width:100%; max-width:360px; padding:10px 12px; border-radius:10px; border:1px solid #e5e7eb; margin-bottom:12px;"
    />

    <div style="overflow:auto;">
      <table style="width:100%; border-collapse:collapse; min-width:560px;">
        <thead>
          <tr style="text-align:left; background:#f3f4f6;">
            <th style="padding:10px; border-bottom:1px solid #e5e7eb;">ID</th>
            <th style="padding:10px; border-bottom:1px solid #e5e7eb;">First Name</th>
            <th style="padding:10px; border-bottom:1px solid #e5e7eb;">Last Name</th>
            <th style="padding:10px; border-bottom:1px solid #e5e7eb;">Grade</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="s in filtered" :key="s.id"
              :style="{
                background: s.grade < 70 ? '#fee2e2' : 'transparent',
                color: s.grade < 70 ? '#991b1b' : 'inherit'
              }">
            <td style="padding:10px; border-bottom:1px solid #e5e7eb;">{{ s.id }}</td>
            <td style="padding:10px; border-bottom:1px solid #e5e7eb;">{{ s.firstName }}</td>
            <td style="padding:10px; border-bottom:1px solid #e5e7eb;">{{ s.lastName }}</td>
            <td style="padding:10px; border-bottom:1px solid #e5e7eb; font-weight:600;">
              {{ s.grade }}
            </td>
          </tr>
          <tr v-if="filtered.length === 0">
            <td colspan="4" style="padding:14px; text-align:center; color:#6b7280;">
              No hay resultados para “{{ query }}”.
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

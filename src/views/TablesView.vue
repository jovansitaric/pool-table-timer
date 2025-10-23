<template>
  <div class="flex align-middle py-6">
    <h1 class="text-2xl font-bold">Stolovi</h1>
    <template v-if="isAdmin">
      <RouterLink to="/admin"
          class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-4 rounded ml-4"
        >
        Admin
      </RouterLink>
    </template>
  </div>
  <div class="p-4">
    <h1 class="text-2xl font-bold mb-4">Stolovi</h1>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
      <TableCard v-for="table in tables" :key="table.id" :table="table" @update="updateTable" />
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import TableCard from '../components/TableCard.vue'

const tables = ref([])
const router = useRouter()
const isAdmin = localStorage.getItem('isAdmin')

watch(tables, (newTables) => {
  localStorage.setItem('tables', JSON.stringify(newTables))
}, { deep: true })

const updateTable = (updatedTable) => {
  const index = tables.value.findIndex(t => t.id === updatedTable.id)
  if (index !== -1) tables.value[index] = updatedTable
}

// Inicijalno učitavanje tabela iz localStorage
onMounted(() => {
  const saved = localStorage.getItem('tables')

  if (saved) {
    tables.value = JSON.parse(saved).map(table => ({
      id: table.id,
      name: table.name,
      isRunning: table.isRunning || false,
      elapsedTime: table.elapsedTime || 0,
      startTime: table.startTime || null
  }))
  } else {
    tables.value = [
      { id: 1, name: 'Sto 1', elapsedTime: 0, isRunning: false, startTime: null },
      { id: 2, name: 'Sto 2', elapsedTime: 0, isRunning: false, startTime: null },
      { id: 3, name: 'Sto 3', elapsedTime: 0, isRunning: false, startTime: null },
      { id: 4, name: 'Sto 4', elapsedTime: 0, isRunning: false, startTime: null }
    ]
    localStorage.setItem('tables', JSON.stringify(tables.value))
  }
})
</script>

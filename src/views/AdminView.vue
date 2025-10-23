<template>
  <div class="p-4">
    <h1 class="text-2xl font-bold mb-4">Admin Panel</h1>
    
    <div class="mb-4">
      <label class="block mb-1">Cena po minuti (RSD):</label>
      <input v-model.number="pricePerMinute" type="number" class="border p-2 w-full" @change="saveSettings" />
    </div>
    
    <button @click="addTable" class="bg-blue-500 text-white px-4 py-2 rounded">Dodaj Sto</button>
    
    <ul class="mt-4">
      <li v-for="(table, index) in tables" :key="table.id" class="flex justify-between p-2 border-b">
        <span>{{ table.name }}</span>
        <button @click="removeTable(index)" class="text-red-500">Ukloni</button>
      </li>
    </ul>
  </div>
</template>

<script>
import { ref, watch } from 'vue';

export default {
  setup() {
    const tables = ref(JSON.parse(localStorage.getItem('billiardTables')) || []);
    const pricePerMinute = ref(JSON.parse(localStorage.getItem('pricePerMinute')) || 8);
    
    watch(pricePerMinute, (newPrice) => {
      localStorage.setItem('pricePerMinute', JSON.stringify(newPrice));
    });
    
    const saveSettings = () => {
      localStorage.setItem('pricePerMinute', JSON.stringify(pricePerMinute.value));
    };
    
    const addTable = () => {
      const newTable = { id: Date.now(), name: `Sto ${tables.value.length + 1}`, time: 0, running: false };
      tables.value.push(newTable);
      localStorage.setItem('billiardTables', JSON.stringify(tables.value));
    };
    
    const removeTable = (index) => {
      tables.value.splice(index, 1);
      localStorage.setItem('billiardTables', JSON.stringify(tables.value));
    };
    
    return { tables, pricePerMinute, addTable, removeTable, saveSettings };
  }
};
</script>

<template>
  <div :class="cardColor" class="p-4 rounded shadow-md">
    <h2 class="text-xl font-bold">{{ table.name }}</h2>
    <p class="text-lg">Vreme: {{ formattedTime }}</p>
    <p class="text-lg">Cena: {{ price }} RSD</p>
    <div class="flex gap-2 mt-2">
      <button @click="startTimer" class="bg-green-500 text-white px-4 py-2 rounded">Start</button>
      <!-- <button @click="stopTimer" class="bg-yellow-500 text-white px-4 py-2 rounded">Stop</button> -->
      <button @click="chargeTable" class="bg-red-500 text-white px-4 py-2 rounded">Naplati</button>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, onUnmounted } from 'vue';

export default {
  props: ['table'],
  emits: ['update'],
  setup(props, { emit }) {
    const timer = ref(null);
    const elapsedTime = ref(props.table.time != null ? props.table.time : 0);
    const pricePerMinute = JSON.parse(localStorage.getItem('pricePerMinute')) || 8;

    const formattedTime = computed(() => {
      const totalSeconds = elapsedTime.value;
      const hours = String(Math.floor(totalSeconds / 3600)).padStart(2, '0');
      const minutes = String(Math.floor((totalSeconds % 3600) / 60)).padStart(2, '0');
      const seconds = String(totalSeconds % 60).padStart(2, '0');
      return `${hours}:${minutes}:${seconds}`;
    });

    const price = computed(() => {
      const minutes = Math.ceil(elapsedTime.value / 60);
      return minutes * pricePerMinute;
    });
    
    const cardColor = computed(() => {
      return props.table.isRunning ? 'bg-green-200' : (elapsedTime.value > 0 ? 'bg-yellow-200' : 'bg-gray-200');
    });
    
    const startTimer = () => {
      if (!props.table.isRunning) {
        props.table.startTime = Date.now();
        props.table.isRunning = true;
        localStorage.setItem(`table-${props.table.id}`, JSON.stringify(props.table));
        
        timer.value = setInterval(() => {
          elapsedTime.value = Math.floor((Date.now() - props.table.startTime) / 1000);
        }, 1000);
      }
    };
    
    const stopTimer = () => {
      if (props.table.isRunning) {
        clearInterval(timer.value);
        elapsedTime.value = Math.floor((Date.now() - props.table.startTime) / 1000);
        props.table.isRunning = false;
        localStorage.setItem(`table-${props.table.id}`, JSON.stringify(props.table));
      }
    };
    
    const chargeTable = () => {
      const pricePerMinute = JSON.parse(localStorage.getItem('pricePerMinute')) || 8;
      const totalCost = Math.ceil(elapsedTime.value / 60) * pricePerMinute;
      alert(`Cena za ${props.table.name}: ${totalCost} RSD`);
      stopTimer();
      elapsedTime.value = 0;
      props.table.startTime = null;
      localStorage.setItem(`table-${props.table.id}`, JSON.stringify(props.table));
      emit('update', { ...props.table, elapsedTime: 0 });
    };

    const resumeTimerIfRunning = () => {
      const saved = JSON.parse(localStorage.getItem(`table-${props.table.id}`));
      if (saved) {
        props.table.startTime = saved.startTime;
        props.table.isRunning = saved.isRunning;
        if (props.table.isRunning && props.table.startTime) {
          elapsedTime.value = Math.floor((Date.now() - props.table.startTime) / 1000);
          timer.value = setInterval(() => {
            elapsedTime.value = Math.floor((Date.now() - props.table.startTime) / 1000);
          }, 1000);
        } else if (props.table.startTime) {
          // Ako nije running, prikaži koliko je vremena prošlo do trenutka kad je pauziran
          elapsedTime.value = Math.floor((saved.pauseTime || saved.elapsedTime || 0) / 1000);
        }
      }
    };

    onMounted(() => {
      resumeTimerIfRunning();
    });

    onUnmounted(() => clearInterval(timer.value));
    
    return {
      price,
      formattedTime,
      startTimer,
      stopTimer,
      chargeTable,
      cardColor
    };
  }
};
</script>

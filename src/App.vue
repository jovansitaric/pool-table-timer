<template>
  <main class="p-6">
    <router-view />
  </main>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'

const tables = ref([])
const router = useRouter()
const isAdmin = localStorage.getItem('isAdmin')


const goToAdmin = () => {
  router.push('/admin')
}
</script>

<style>
body {
  font-family: sans-serif;
  background: #f8fafc;
  margin: 0;
}
</style>
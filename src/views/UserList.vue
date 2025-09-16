<template>
  <div>
    <div v-for="user in users" :key="user.id" class="interface">
        <div>Id: {{ user.id }}</div> 
        <div>Name: {{ user.name }}</div> 
        <div>Email: {{ user.email }}</div> 
        <div>Age: {{ user.age }}</div>  
    </div>
  </div>
</template>

<script lang="ts" setup>
import { defineProps } from 'vue'

interface User {
  id: number
  name: string
  email: string
  age: number
}

const props = defineProps<{
  users: User[]
}>()
</script>

<style scoped>
.interface{
    padding: 10px;
    border: 3px solid black;
    margin: 30px;
    border-radius: 10px;
    max-width: 300px;
}
</style>
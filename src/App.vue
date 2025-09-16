<template>
  <div>
    <transition-group name="list">
      <UserList :users="users" :key="'user-list'" />
    </transition-group>
  </div>
  <SortedPosts/>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import SortedPosts from './views/SortedPosts.vue'
import UserList from './views/UserList.vue'

const users = ref([
  { id: 1, name: 'John Doe', email: 'john@example.com', age: 28 },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com', age: 32 },
  { id: 3, name: 'Bob Johnson', email: 'bob@example.com', age: 25 },
  { id: 4, name: 'Alice Brown', email: 'alice@example.com', age: 30 }
])
</script>

<style lang="scss" scoped>

</style>
<template>
  <div>
    <SortedPosts @sort="sortUsers" v-model="selectedSort" 
      :options="sortOptions"/>
    <transition-group name="list">
      <UserList :users="users" :key="'user-list'" />
    </transition-group>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import SortedPosts from './views/SortedPosts.vue'
import UserList from './views/UserList.vue'


const selectedSort = ref('')

const sortOptions = [
    {value: 'id', name: 'По id'},
    {value: 'name', name: 'По name'},
    {value: 'email', name: 'По email'},
    {value: 'age', name: 'По age'},
]


const users = ref([
  { id: 1, name: 'John Doe', email: 'john@example.com', age: 28 },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com', age: 32 },
  { id: 3, name: 'Bob Johnson', email: 'bob@example.com', age: 25 },
  { id: 4, name: 'Alice Brown', email: 'alice@example.com', age: 30 }
])

function sortUsers(field: string) {
  users.value.sort((a, b) => {
    const aValue = a[field as keyof typeof a]
    const bValue = b[field as keyof typeof b]
    
    if (typeof aValue === 'string' && typeof bValue === 'string') {
      return aValue.localeCompare(bValue, 'ru')
    }
    
    return Number(aValue) - Number(bValue)
  })
}
</script>

<style lang="scss" scoped>

</style>
<template>
    <div> 
        <h2>Выберите сортировку</h2>
        <select :value="modelValue" @change="changeOption">
            <option v-for="option in options"
                    :key="option.value"
                    :value="option.value">{{ option.name }}</option>
        </select>
    </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

const { options, modelValue } = defineProps({
  options: {
    type: Array,
    default: () => []
  },
  modelValue: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue', 'sort'])

function changeOption(event) {
    emit('update:modelValue', event.target.value)
    emit('sort', event.target.value)
}
</script>

<style scoped>

</style>
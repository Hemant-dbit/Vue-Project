<script setup>
import { ref, onMounted } from 'vue'

const name = ref('Hemant')
const status = ref('active')
const tasks = ref(['Task1', 'Task2', 'Task3'])

const toggleStatus = () => {
  if (status.value === 'active') {
    status.value = 'inactive'
  } else if (status.value === 'pending') {
    status.value = 'inactive'
  } else {
    status.value = 'pending'
  }
}

onMounted(async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/todos')
    const data = await response.json()
    tasks.value = data.map((task) => task.title)
  } catch (error) {
    console.log('Error fetching tasks:', error)
  }
})

const deleteTask = (index) => {
  tasks.value.splice(index, 1)
}
</script>

<template>
  <div>
    <h1>Hello, {{ name }}!</h1>
    <p>Status: {{ status }}</p>
    <button @click="toggleStatus">Toggle Status</button>

    <h2>Tasks:</h2>
    <ul>
      <li v-for="(task, index) in tasks" :key="index">
        {{ task }}<button @click="deleteTask(index)">X</button>
      </li>
    </ul>
  </div>
</template>

<style scoped></style>

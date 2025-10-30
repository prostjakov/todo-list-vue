<!-- src/App.vue -->
<template>
  <div class="app">
    <h1>Список дел</h1>
    <div class="tasks">
      <TaskItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
      />
    </div>
    <p v-if="tasks.length === 0">Нет дел</p>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import TaskItem from './components/TaskItem.vue';

const tasks = ref([
  {
    id: '1',
    title: 'Купить продукты',
    text: 'Молоко, хлеб, яйца, бананы'
  },
  {
    id: '2',
    title: 'Погулять с собакой',
    text: 'Не забыть взять поводок и пакетики'
  },
  {
    id: '3',
    title: 'Сделать домашку по Vue',
    text: 'Создать список дел с компонентами и props'
  }
]);
</script>

<style>
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.tasks {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
</style>
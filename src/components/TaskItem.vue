<!-- src/components/TaskItem.vue -->
<template>
  <div class="task-item">
    <h3>{{ props.task.title }}</h3>
    <p>{{ props.task.text }}</p>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  task: {
    id: string;
    title: string;
    text: string;
  };
}>();
</script>
пше
<style scoped>
.task-item {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  background-color: #f9f9f9;
}
</style>
<template>
  <div class="task-item">
    <div class="task-content">
      <h3 class="task-title">{{ task.title }}</h3>
      <p class="task-text">{{ task.text }}</p>
    </div>
    <div class="task-id">ID: {{ task.id }}</div>
  </div>
</template>

<script>
export default {
  name: "TaskItem",
  props: {
    task: {
      type: Object,
      required: true,
    },
  },
};
</script>

<style scoped>
.task-item {
  background: rgb(188, 174, 174);
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 15px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.task-content {
  flex: 1;
}

.task-title {
  color: #2c3e50;
  margin-bottom: 8px;
  font-size: 1.2rem;
  font-weight: 600;
}

.task-text {
  color: #666;
  line-height: 1.5;
}

.task-id {
  background: #ab0505;
  color: #dde5e5;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: 500;
}
</style>

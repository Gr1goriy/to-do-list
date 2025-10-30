<template>
  <div class="app">
    <header class="app-header">
      <h1>Список дел</h1>
    </header>

    <main class="tasks-container">
      <div class="tasks-list">
        <TaskItem v-for="task in tasks" :key="task.id" :task="task" />
      </div>
    </main>
  </div>
</template>

<script>
import TaskItem from "./components/TaskItem.vue";

export default {
  name: "App",
  components: {
    TaskItem,
  },
  data() {
    return {
      tasks: [
        {
          id: 1,
          title: "Пойти в колледж",
          text: "Не опоздать на первую пару",
        },
        {
          id: 2,
          title: "Убраться дома",
          text: "Помыть посуду, пропылесосить",
        },
        {
          id: 3,
          title: "Сходить погулять",
          text: "Встретиться с другом в парке",
        },
        {
          id: 4,
          title: "Отдохнуть",
          text: "Посидеть в Tik-tok",
        },
      ],
    };
  },
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Arial", sans-serif;
  background-color: #f5f5f5;
  color: #333;
}

.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
}

.app-header h1 {
  color: #2c3e50;
  font-size: 2.5rem;
}

.tasks-container {
  display: flex;
  justify-content: center;
}

.tasks-list {
  width: 100%;
  max-width: 600px;
}
</style>

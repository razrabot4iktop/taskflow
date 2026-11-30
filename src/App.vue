<script setup>
import { computed, ref, watch } from "vue";

const STORAGE_KEY = "taskflow-tasks";

const loadTasks = () => {
  try {
    const savedTasks = localStorage.getItem(STORAGE_KEY);
    return savedTasks ? JSON.parse(savedTasks) : [];
  } catch {
    return [];
  }
};

const tasks = ref(loadTasks());
const taskInput = ref("");
const activeFilter = ref("all");
const editingId = ref(null);
const editingText = ref("");

const filters = [
  { id: "all", label: "Все задачи" },
  { id: "active", label: "Активные" },
  { id: "completed", label: "Выполненные" },
];

const filteredTasks = computed(() => {
  if (activeFilter.value === "active") {
    return tasks.value.filter((task) => !task.completed);
  }

  if (activeFilter.value === "completed") {
    return tasks.value.filter((task) => task.completed);
  }

  return tasks.value;
});

const activeTasksCount = computed(() => {
  return tasks.value.filter((task) => !task.completed).length;
});

const completedTasksCount = computed(() => {
  return tasks.value.filter((task) => task.completed).length;
});

watch(
  tasks,
  (newTasks) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newTasks));
  },
  { deep: true },
);

const addTask = () => {
  const text = taskInput.value.trim();

  if (!text) return;

  tasks.value.unshift({
    id: Date.now(),
    text,
    completed: false,
  });

  taskInput.value = "";
};

const toggleTask = (taskId) => {
  const task = tasks.value.find((item) => item.id === taskId);

  if (task) {
    task.completed = !task.completed;
  }
};

const deleteTask = (taskId) => {
  tasks.value = tasks.value.filter((task) => task.id !== taskId);
};

const startEditing = (task) => {
  editingId.value = task.id;
  editingText.value = task.text;
};

const saveEdit = () => {
  const text = editingText.value.trim();

  if (!text) return;

  const task = tasks.value.find(
    (item) => item.id === editingId.value,
  );

  if (task) {
    task.text = text;
  }

  editingId.value = null;
  editingText.value = "";
};

const cancelEdit = () => {
  editingId.value = null;
  editingText.value = "";
};

const clearCompleted = () => {
  tasks.value = tasks.value.filter((task) => !task.completed);
};
</script>

<template>
  <div class="app">
    <header class="app-header">
      <div class="container app-header__inner">
        <a href="#" class="brand">
          <span class="brand__icon">✓</span>
          <span>TaskFlow</span>
        </a>

        <span class="header-label">Мой список задач</span>
      </div>
    </header>

    <main class="container main-content">
      <section class="welcome">
        <span class="welcome__label">ПЛАНИРОВАНИЕ</span>
        <h1>Твои задачи, <span>твой ритм.</span></h1>
        <p>
          Организуй дела, отслеживай прогресс и освобождай
          время для того, что действительно важно.
        </p>
      </section>

      <section class="stats">
        <article class="stat-card">
          <div class="stat-card__top">
            <span class="stat-card__label">Всего задач</span>
            <span class="stat-card__icon stat-card__icon--purple">▤</span>
          </div>
          <strong class="stat-card__number">{{ tasks.length }}</strong>
          <span class="stat-card__description">В твоём списке</span>
        </article>

        <article class="stat-card">
          <div class="stat-card__top">
            <span class="stat-card__label">В процессе</span>
            <span class="stat-card__icon stat-card__icon--orange">◷</span>
          </div>
          <strong class="stat-card__number">{{ activeTasksCount }}</strong>
          <span class="stat-card__description">Осталось выполнить</span>
        </article>

        <article class="stat-card">
          <div class="stat-card__top">
            <span class="stat-card__label">Выполнено</span>
            <span class="stat-card__icon stat-card__icon--green">✓</span>
          </div>
          <strong class="stat-card__number">{{ completedTasksCount }}</strong>
          <span class="stat-card__description">Отличная работа!</span>
        </article>
      </section>

      <section class="task-panel">
        <div class="task-panel__heading">
          <div>
            <h2>Мои задачи</h2>
            <p>Не забывай о маленьких шагах.</p>
          </div>

          <span class="task-panel__badge">
            {{ activeTasksCount }} активных
          </span>
        </div>

        <form class="task-form" @submit.prevent="addTask">
          <input
            v-model="taskInput"
            type="text"
            class="form-control task-form__input"
            placeholder="Что нужно сделать?"
            maxlength="200"
          />

          <button type="submit" class="btn task-form__button">
            <span>+</span> Добавить
          </button>
        </form>

        <div class="filters">
          <button
            v-for="filter in filters"
            :key="filter.id"
            type="button"
            class="filter-button"
            :class="{ 'filter-button--active': activeFilter === filter.id }"
            @click="activeFilter = filter.id"
          >
            {{ filter.label }}
          </button>
        </div>

        <div v-if="filteredTasks.length" class="task-list">
          <article
            v-for="task in filteredTasks"
            :key="task.id"
            class="task-item"
            :class="{ 'task-item--completed': task.completed }"
          >
            <button
              type="button"
              class="task-checkbox"
              :class="{ 'task-checkbox--checked': task.completed }"
              :aria-label="task.completed ? 'Отменить выполнение' : 'Выполнить задачу'"
              @click="toggleTask(task.id)"
            >
              <span v-if="task.completed">✓</span>
            </button>

            <div class="task-item__content">
              <template v-if="editingId === task.id">
                <input
                  v-model="editingText"
                  class="form-control edit-input"
                  maxlength="200"
                  @keyup.enter="saveEdit"
                  @keyup.esc="cancelEdit"
                />

                <div class="edit-actions">
                  <button
                    type="button"
                    class="task-action task-action--save"
                    @click="saveEdit"
                  >
                    Сохранить
                  </button>

                  <button
                    type="button"
                    class="task-action"
                    @click="cancelEdit"
                  >
                    Отмена
                  </button>
                </div>
              </template>

              <template v-else>
                <span class="task-item__text">{{ task.text }}</span>
                <span class="task-item__status">
                  {{ task.completed ? "Выполнено" : "В процессе" }}
                </span>
              </template>
            </div>

            <div v-if="editingId !== task.id" class="task-item__actions">
              <button
                type="button"
                class="task-action"
                aria-label="Редактировать"
                title="Редактировать"
                @click="startEditing(task)"
              >
                ✎
              </button>

              <button
                type="button"
                class="task-action task-action--delete"
                aria-label="Удалить"
                title="Удалить"
                @click="deleteTask(task.id)"
              >
                ×
              </button>
            </div>
          </article>
        </div>

        <div v-else class="empty-state">
          <div class="empty-state__icon">
            {{ activeFilter === "completed" ? "✓" : "＋" }}
          </div>

          <h3>
            {{
              activeFilter === "completed"
                ? "Пока нет выполненных задач"
                : activeFilter === "active"
                  ? "Все задачи выполнены!"
                  : "Список пока пуст"
            }}
          </h3>

          <p>
            {{
              activeFilter === "completed"
                ? "Выполненные задачи появятся здесь."
                : activeFilter === "active"
                  ? "Молодец! Ты справился со всеми делами."
                  : "Добавь первую задачу и начни планировать свой день."
            }}
          </p>
        </div>

        <div v-if="completedTasksCount > 0" class="task-panel__footer">
          <span>
            Выполнено {{ completedTasksCount }} из {{ tasks.length }}
          </span>

          <button
            type="button"
            class="clear-button"
            @click="clearCompleted"
          >
            Очистить выполненные
          </button>
        </div>
      </section>

      <footer class="app-footer">
        <span>TaskFlow © 2026</span>
        <span>Маленькие шаги — большие результаты.</span>
      </footer>
    </main>
  </div>
</template>

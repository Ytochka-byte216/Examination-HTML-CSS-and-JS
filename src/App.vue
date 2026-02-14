<script>
import { defineComponent, ref } from 'vue';

export default defineComponent({
  props: {
    msg: {
      type: String,
      default: ''
    }
  },
  setup() {
    const addedTaskContent = ref('')

    const tasks = ref([])

    const createTask = () => {
      const min = 1111
      const max = 9999
      const taskObj = {
        isComplete : false,
        content: addedTaskContent.value,
        createdAt: new Date(),
        id: Math.floor(Math.random() * (max - min + 1)) + min
      }
      tasks.value.push(taskObj)
    }

    const editTask = (task) => {
     if (task.inputContent) task.content = task.inputContent
     task.isEdit = false
    }

    const deleteTask = (deletedIndex) => {
      tasks.value = tasks.value.filter((_, index) => index !== deletedIndex)

    }

    return {
      editTask,
      deleteTask,
      createTask,
      addedTaskContent,
      tasks
    }
  }
})
</script>
<template>

  <div class="tasks">
    <h1 class="tasks__title">My Tasks</h1>
    <div class="task__add">
      <input type="text" v-model="addedTaskContent" placeholder="Type your task here...">
      <button @click="createTask">+ Add</button>
    </div>
    <div class="filters">
      <div class="filter-items">
        <span class="active">All</span>
        <span>Active</span>
        <span>Completed</span>
      </div>
  </div>
    <div class="tasks-count">
      {{ tasks.filter(t => !t.isComplete).length }} tasks left
    </div>

    <div v-for="(task, index) in tasks" :key="task.id" class="tasks__item">
      <input 
        type="checkbox" 
        class="tasks__item-change" 
        :checked="task.isComplete"
        v-model="task.isComplete"
      >
      <span :class="`${task.isComplete ? 'tasks__item-content_complete' : ''} tasks__item-content`">{{ task.content }}</span>
      <button class="tasks__item-change" @click="() => {task.inputContent = task.content; task.isEdit = true}">
        Change
      </button>
      <button @click="deleteTask(index)"> Delete</button>
      <div v-if="task.isEdit">
        <div v-if="task.isEdit" class="edit-mode"> 
          <input type="text" v-model="task.inputContent" placeholder="Edit task...">
          <button class="save-btn" @click="editTask(task)"></button>
        </div>
      </div>
    </div>
  </div>
 
</template>

<style lang="scss">
body {
  width: 1920px;
  height: 1080px;
  margin: 0;
  padding: 0;
  background: #F3F4F6;
  opacity: 1;
  overflow: hidden;
}

.tasks {
  width: 1920px;
  height: 1080px;
  margin: 0;
  padding: 20px;
  background: #F3F4F6;
  border-radius: 12px;
  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
  opacity: 1;
  position: relative;
  box-sizing: border-box;
  overflow-y: auto;

  &__title {
    width: 195px;
    height: 58px;
    position: relative;
    top: 81px;
    left: 959px;
    opacity: 1;
    
    font-family: 'Lato', sans-serif;
    font-weight: 700;
    font-size: 48px;
    line-height: 1;
    letter-spacing: 0;
    color: #333333;
    
    margin: 0;
    padding: 0;
    white-space: nowrap;
  }

  .task__add {
    position: relative;
    top: 297px;
    width: 100%;
    height: 59px;

    input {
      position: absolute;
      left: 764px;
      width: 519px;
      height: 59px;
      padding: 0 12px;
      border: 1px solid #e0e0e0;
      border-radius: 12px;
      
      // Новые параметры шрифта
      font-family: 'Lato', sans-serif;
      font-weight: 400;
      font-size: 24px;
      line-height: 1;  // 100%
      letter-spacing: 0;
      
      outline: none;
      opacity: 1;
      box-sizing: border-box;

      &::placeholder {
        color: #999;
        font-family: 'Lato', sans-serif;  // чтобы placeholder тоже был Lato
        font-weight: 400;
        font-size: 24px;
      }

      &:focus {
        border-color:#333333;
      }
    }

    button {
      position: absolute;
      left: 1310px;
      width: 143px;
      height: 59px;
      padding: 0;
      background-color: #000000;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      font-weight: 600;
      color: white;
      cursor: pointer;
      transition: background-color 0.2s;

      &:hover {
        background-color: #333333;
      }
    }
  }

  .filters {
  display: flex;
  gap: 10px;
  position: relative;
  top: 368px;  // уменьшили
  left: 764px;
  width: 519px;
  
  span {
    font-size: 14px;
    color: #6A7282;
    cursor: pointer;
    
    &.active {
      color: #333333;
      font-weight: 500;
    }
    
    &:hover {
      text-decoration: underline;
    }
    
    &:not(:last-child)::after {
      content: " |";
      margin-left: 5px;
      color: #666;
      cursor: default;
      pointer-events: none;
    }
  }
}

.tasks-count {
  font-size: 14px;
  color: #6A7282;
  position: relative;
  top: 345px;  // поднимаем выше (227 - 28)
  left: 1370px;  // сдвигаем вправо
  width: auto;
  white-space: nowrap;
}

  &__item {
    display: flex;
    align-items: center;
    gap: 12px;
    width: 689px;
    height: 84.41px;
    position: relative;
    top: 368px;
    left: 764px;
    opacity: 1;
    padding: 0 16px;
    background: #FFFFFF;
    border-radius: 12px;
    border: 1px solid #e0e0e0;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
    box-sizing: border-box;
    margin-bottom: 10px;
    
    &:last-child {
      margin-bottom: 0;
    }

    input[type="checkbox"] {
      width: 24px;
      height: 24px;
      cursor: pointer;
      accent-color: #000000;  // черный цвет чекбокса, галочка будет белой
    }

    &-content {
    width: 439px;  // 438.9727783203125px
    height: 28px;
    position: relative;
    opacity: 1;
  /*   margin-right: 100px; */

    font-family: 'Lato', sans-serif;
    font-weight: 400;
    font-size: 24px;
    line-height: 1;  // 100%
    letter-spacing: 0;
    color: #333333;
    
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    flex: none;  // отключаем flex:1, так как теперь фиксированная ширина

    &_complete {
      text-decoration: line-through;
      color: #999;
    }

    .tasks__item[edit-mode] & {
      display: none;
    }
  }

    button.tasks__item-change {
      width: 24px;
      height: 24px;
      margin-left: 102px;  // толкает кнопку вправо
      margin-right: 10px;
      padding: 0;
      border: none;
      background: url('/pencil-1.png') no-repeat center;
      background-size: contain;
      cursor: pointer;
      opacity: 1;
      flex-shrink: 0;
      font-size: 0;
      color: transparent;
      
      &:hover {
        opacity: 0.8;
      }
    }

    button:not(.tasks__item-change) {
      width: 24px;
      height: 24px;
      margin-right: 0;
      padding: 0;
      border: none;
      background: url('/trash-1.png') no-repeat center;
      background-size: contain;
      cursor: pointer;
      opacity: 1;
      flex-shrink: 0;
      font-size: 0;
      color: transparent;
      
      &:hover {
        opacity: 0.8;
      }
    }

    .edit-mode {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-left: auto;
      
      input {
        width: 439px;  // такая же ширина как у текста задачи
        height: 84.41px;  // такая же высота как у карточки задачи
        padding: 0 16px;
        border: 1px solid #e0e0e0;
        border-radius: 12px;  // такие же скругления как у карточки
        font-family: 'Lato', sans-serif;
        font-weight: 400;
        font-size: 24px;
        outline: none;
        box-sizing: border-box;
        background: #FFFFFF;
        margin-left: 30px;
        
      }
      
      // Кнопка Save в виде иконки
      .save-btn {
        width: 24px;
        height: 24px;
        margin-left: -50px;
        padding: 0;
        border: none;
        background: url('/save-1.png') no-repeat center;  // замените на путь к вашей иконке
        background-size: contain;
        cursor: pointer;
        opacity: 1;
        flex-shrink: 0;
        font-size: 0;
        color: transparent;
        
        &:hover {
          opacity: 0.8;
        }
      }
    }
  }
}
</style>
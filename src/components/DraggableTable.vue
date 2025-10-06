<template>
  <div class="draggable-table">
    <div class="table-controls">
      <button @click="addRow" class="btn btn-primary">Добавить строку</button>
      <button @click="resetTable" class="btn btn-secondary">Сбросить</button>
      <span class="row-count">Всего строк: {{ tableData.length }}</span>
    </div>

    <div class="table-wrapper">
      <table class="data-table">
        <thead>
        <tr>
          <th style="width: 50px">#</th>
          <th style="width: 50px">Перетащи</th>
          <th>Имя</th>
          <th>Email</th>
          <th>Должность</th>
          <th>Статус</th>
          <th style="width: 100px">Действия</th>
        </tr>
        </thead>
        <draggable
            :list="tableData"
            :animation="2000"
            tag="tbody"
            handle=".drag-handle"
            @start="onDragStart"
            @end="onDragEnd"
        >
          <tr
              v-for="(element, index) in tableData"
              :key="element.id"
              :class="['table-row', { 'dragging': isDragging }]"
          >
            <td class="row-number">{{ index + 1 }}</td>
            <td class="drag-handle-cell">
              <span class="drag-handle">⋮⋮</span>
            </td>
            <td>
              <input
                  v-model="element.name"
                  class="table-input"
                  placeholder="Введите имя"
              >
            </td>
            <td>
              <input
                  v-model="element.email"
                  class="table-input"
                  type="email"
                  placeholder="email@example.com"
              >
            </td>
            <td>
              <select v-model="element.position" class="table-select">
                <option value="developer">Разработчик</option>
                <option value="designer">Дизайнер</option>
                <option value="manager">Менеджер</option>
                <option value="analyst">Аналитик</option>
              </select>
            </td>
            <td>
              <span
                  :class="['status-badge', element.status]"
                  @click="toggleStatus(element)"
              >
                {{ getStatusText(element.status) }}
              </span>
            </td>
            <td>
              <button
                  @click="deleteRow(element.id)"
                  class="btn btn-danger btn-sm"
                  title="Удалить строку"
              >
                ×
              </button>
            </td>
          </tr>
        </draggable>
      </table>
    </div>

    <!-- Для отладки -->
    <div class="debug-info">
      <h4>Отладка (данные):</h4>
      <pre>{{ tableData }}</pre>
    </div>
  </div>
</template>

<script>
import draggable from 'vuedraggable'

export default {
  name: 'DraggableTable',
  components: {
    draggable
  },
  data() {
    return {
      isDragging: false,
      tableData: [
        { id: 1, name: 'Иван Иванов', email: 'ivan@mail.com', position: 'developer', status: 'active' },
        { id: 2, name: 'Петр Петров', email: 'petr@mail.com', position: 'designer', status: 'active' },
        { id: 3, name: 'Мария Сидорова', email: 'maria@mail.com', position: 'manager', status: 'inactive' },
        { id: 4, name: 'Анна Козлова', email: 'anna@mail.com', position: 'analyst', status: 'active' }
      ]
    }
  },
  methods: {
    onDragStart() {
      this.isDragging = true
      console.log('Drag started')
    },
    onDragEnd() {
      this.isDragging = false
      console.log('Drag ended', this.tableData)
    },
    addRow() {
      const newId = this.tableData.length > 0
          ? Math.max(...this.tableData.map(item => item.id)) + 1
          : 1
      this.tableData.push({
        id: newId,
        name: 'Новый сотрудник',
        email: 'new@mail.com',
        position: 'developer',
        status: 'active'
      })
    },
    deleteRow(id) {
      if (confirm('Удалить эту строку?')) {
        this.tableData = this.tableData.filter(item => item.id !== id)
      }
    },
    toggleStatus(item) {
      item.status = item.status === 'active' ? 'inactive' : 'active'
    },
    getStatusText(status) {
      return status === 'active' ? 'Активен' : 'Неактивен'
    },
    resetTable() {
      this.tableData = [
        { id: 1, name: 'Иван Иванов', email: 'ivan@mail.com', position: 'developer', status: 'active' },
        { id: 2, name: 'Петр Петров', email: 'petr@mail.com', position: 'designer', status: 'active' },
        { id: 3, name: 'Мария Сидорова', email: 'maria@mail.com', position: 'manager', status: 'inactive' }
      ]
    }
  }
}
</script>

<style scoped>
.draggable-table {
  padding: 20px;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

.data-table th,
.data-table td {
  border: 1px solid #ddd;
  padding: 12px;
  text-align: left;
}

.data-table th {
  background-color: #f8f9fa;
  font-weight: 600;
  color: #333;
  position: sticky;
  top: 0;
}

.table-row {
  background-color: white;
  transition: all 0.3s ease;
}

.table-row:hover {
  background-color: #f8f9fa;
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.table-row.dragging {
  opacity: 0.7;
  background-color: #e3f2fd;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.drag-handle-cell {
  text-align: center;
  cursor: grab;
  background-color: #f8f9fa;
}

.drag-handle {
  color: #6c757d;
  font-size: 16px;
  font-weight: bold;
  user-select: none;
  display: inline-block;
  transform: rotate(90deg);
}

.drag-handle:hover {
  color: #007bff;
}

.drag-handle:active {
  cursor: grabbing;
}

.table-input, .table-select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.table-input:focus, .table-select:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 2px rgba(0,123,255,0.25);
}

.status-badge {
  padding: 6px 12px;
  border-radius: 15px;
  font-size: 12px;
  font-weight: 500;
  cursor: pointer;
  user-select: none;
  display: inline-block;
  min-width: 80px;
  text-align: center;
  transition: all 0.3s ease;
}

.status-badge.active {
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.status-badge.inactive {
  background-color: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

.status-badge:hover {
  transform: scale(1.05);
}

.row-number {
  text-align: center;
  font-weight: 600;
  color: #6c757d;
  background-color: #f8f9fa;
}

.table-controls {
  margin-bottom: 20px;
  display: flex;
  gap: 12px;
  align-items: center;
  flex-wrap: wrap;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}

.btn-primary:hover {
  background-color: #0056b3;
  transform: translateY(-1px);
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #545b62;
  transform: translateY(-1px);
}

.btn-danger {
  background-color: #dc3545;
  color: white;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
}

.btn-danger:hover {
  background-color: #c82333;
  transform: scale(1.1);
}

.btn-sm {
  padding: 6px 12px;
  font-size: 12px;
}

.row-count {
  margin-left: auto;
  color: #6c757d;
  font-weight: 500;
  background-color: #f8f9fa;
  padding: 8px 16px;
  border-radius: 6px;
  border: 1px solid #dee2e6;
}

.table-wrapper {
  border: 1px solid #dee2e6;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  background: white;
}

.debug-info {
  margin-top: 20px;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 8px;
  border: 1px solid #dee2e6;
}

.debug-info h4 {
  margin: 0 0 10px 0;
  color: #495057;
  font-size: 14px;
}

.debug-info pre {
  background-color: #e9ecef;
  padding: 10px;
  border-radius: 4px;
  font-size: 12px;
  overflow-x: auto;
  margin: 0;
}
</style>
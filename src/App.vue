<template>
  <div id="app">
    <h1>Draggable Table - Vue 2</h1>
    <DraggableTable />
  </div>
</template>

<script>
import DraggableTable from './components/DraggableTable.vue'

export default {
  name: 'App',
  components: {
    DraggableTable
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  margin: 20px;
}
</style>
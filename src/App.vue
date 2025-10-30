<template>
  <div id="app">
    <div class="container-fluid py-4">
      <div class="row">
        <div class="col-12">
          <h1 class="text-center mb-4">Aplicación de Conversión de Temperatura</h1>
        </div>
      </div>
      <Conversor />
      <Respuestas />
    </div>
  </div>
</template>

<script>
import Conversor from './components/Conversor.vue'
import Respuestas from './components/Respuestas.vue'

export default {
  name: 'App',
  components: {
    Conversor,
    Respuestas
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  min-height: 100vh;
  background-color: #f8f9fa;
}
</style>



<template>
  <div class="respuestas-container">
    <hr class="my-4">
    <div class="row">
      <div class="col-12">
        <h3 class="mb-4">Respuestas</h3>
        <div class="card">
          <div class="card-body">
            <p class="respuestas-texto mb-3">
              <strong>Respuestas</strong>
            </p>
            <ul class="list-group">
              <li class="list-group-item">
                <strong>Pregunta 1:</strong>
                <ul class="mt-2 mb-0 list-unstyled">
                  <li v-for="(opcion, index) in pregunta1.opcionesCorrectas" :key="index">
                    {{ opcion }}
                  </li>
                </ul>
              </li>
              <li class="list-group-item">
                <strong>Pregunta 2:</strong>
                <ul class="mt-2 mb-0 list-unstyled">
                  <li v-for="(opcion, index) in pregunta2.opcionesCorrectas" :key="index">
                    {{ opcion }}
                  </li>
                </ul>
              </li>
              <li class="list-group-item">
                <strong>Pregunta 3:</strong>
                <ul class="mt-2 mb-0 list-unstyled">
                  <li v-for="(opcion, index) in pregunta3.opcionesCorrectas" :key="index">
                    {{ opcion }}
                  </li>
                </ul>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Respuestas',
  data() {
    return {
      pregunta1: {
        pregunta: '¿Cómo es la forma reducida de v-on:click?',
        opcionesCorrectas: ['c) @click'],
        respuesta: 'La forma reducida de v-on:click es @click'
      },
      pregunta2: {
        pregunta: 'El modificador trim recorta:',
        opcionesCorrectas: ['c) los espacios adelante y atras en una entrada de texto'],
        respuesta: 'El modificador trim recorta los espacios adelante y atrás en una entrada de texto'
      },
      pregunta3: {
        pregunta: 'La propiedad routes en la definicion del router de vue.js tiene como funcion:',
        opcionesCorrectas: ['a) definir el path y el componente activo para esa ruta'],
        respuesta: 'La propiedad routes define el path y el componente activo para esa ruta'
      }
    }
  }
}
</script>

<style scoped>
.respuestas-container {
  padding: 2rem 0;
}

.respuestas-texto {
  font-size: 1.1rem;
}

.card {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.list-group-item {
  border-left: 4px solid #007bff;
}
</style>


<template>
  <div class="conversor-container">
    <div class="row">
      <div class="col-12">
        <h2 class="mb-4">Conversor de Temperatura</h2>
      </div>
    </div>
    <div class="row">
      <div class="col-12 col-md-6 offset-md-3">
        <div class="card">
          <div class="card-body">
            <div class="mb-3">
              <label for="temperatura-celsius" class="form-label">
                Temperatura en Grados Centígrados (°C)
              </label>
              <input
                id="temperatura-celsius"
                v-model.number="celsius"
                type="number"
                class="form-control"
                placeholder="Ingrese la temperatura"
                step="0.01"
              />
            </div>
            <div class="mb-3">
              <p :class="temperaturaClass" class="temperatura-resultado mb-2">
                <strong>Fahrenheit:</strong> {{ fahrenheit }} °F
              </p>
              <p :class="temperaturaClass" class="temperatura-resultado">
                <strong>Kelvin:</strong> {{ kelvin }} K
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Conversor',
  data() {
    return {
      celsius: null
    }
  },
  computed: {
    fahrenheit() {
      if (this.celsius === null || this.celsius === '') {
        return '---'
      }
      const result = (this.celsius * 9/5) + 32
      return result.toFixed(2)
    },
    kelvin() {
      if (this.celsius === null || this.celsius === '') {
        return '---'
      }
      const result = this.celsius + 273.15
      return result.toFixed(2)
    },
    temperaturaClass() {
      if (this.celsius === null || this.celsius === '') {
        return ''
      }
      if (this.celsius <= 0) {
        return 'text-primary'
      } else if (this.celsius > 0 && this.celsius < 15) {
        return 'text-magenta'
      } else {
        return 'text-danger'
      }
    }
  }
}
</script>

<style scoped>
.conversor-container {
  padding: 2rem 0;
}

.temperatura-resultado {
  font-size: 1.1rem;
  margin: 0.5rem 0;
}

.text-magenta {
  color: #ff00ff !important;
}

.card {
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-control {
  font-size: 1rem;
}
</style>



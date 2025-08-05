<template>
  <div class="sensor-data">
    <header>
      <h1>SensorData</h1>
    </header>

    <section class="card-section">
      <div class="card heart-rate">
        <h2>Ritmo Cardiaco:</h2>
        <div class="value">{{ heartRate }} <span>bpm</span></div>
      </div>

      <div class="card accelerometer">
        <h3>Acelerómetro:</h3>
        <div class="value">{{ accelerometer }} <span>m/s²</span></div>
      </div>

      <div class="card gyroscope">
        <h3>Giroscopio:</h3>
        <div class="value">{{ gyroscope }} <span>°/s</span></div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'SensorData',
  data() {
    return {
      // Datos de los sensores
      heartRate: 72,
      accelerometer: 1.2,
      gyroscope: 45
    }
  },
  methods: {
    navigateTo(page) {
      console.log(`Navegando a ${page}`);
      // Aquí iría la lógica de navegación real
    }
  }
}
</script>

<style scoped>
@import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css');

.sensor-data {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  color: #333;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  border-bottom: 2px solid #eee;
  padding-bottom: 15px;
}

h1 {
  color: #2c3e50;
  margin: 0;
}

.card-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 25px;
}

.card {
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.heart-rate {
  background-color: #ffebee;
  border-left: 5px solid #f44336;
}

.accelerometer {
  background-color: #e8f5e9;
  border-left: 5px solid #4caf50;
}

.gyroscope {
  background-color: #e3f2fd;
  border-left: 5px solid #2196f3;
}

.card h2, .card h3 {
  margin-top: 0;
  color: #2c3e50;
}

.value {
  font-size: 24px;
  font-weight: bold;
  margin: 10px 0;
}

.value span {
  font-size: 14px;
  font-weight: normal;
  color: #666;
}
</style>
<template>
  <section class="google-maps-section">
    <h1>Ubicación en Google Maps</h1>
    <div class="map-container">
      <!-- Aquí irá el mapa de Google Maps -->
      <div class="map-placeholder">
        <i class="fas fa-map-marked-alt"></i>
        <p>Mapa de Google se cargará aquí</p>
      </div>
      <!-- En implementación real usarías la API de Google Maps -->
    </div>
    <div class="map-controls">
      <button @click="centerMap">Centrar Mapa</button>
      <button @click="getCurrentLocation">Mi Ubicación</button>
    </div>
  </section>
</template>

<script>
export default {
  name: 'GoogleMapsSection',
  methods: {
    centerMap() {
      // Lógica para centrar el mapa
      console.log('Centrando mapa...');
    },
    getCurrentLocation() {
      // Lógica para obtener ubicación actual
      console.log('Obteniendo ubicación actual...');
      // Esto usaría la Geolocation API del navegador
      if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(
          position => {
            console.log('Posición obtenida:', position);
            // Aquí actualizarías las coordenadas del mapa
          },
          error => {
            console.error('Error obteniendo ubicación:', error);
          }
        );
      }
    }
  }
}
</script>

<style scoped>
@import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css');

.google-maps-section {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  max-width: 800px;
  margin: 20px auto;
  padding: 20px;
  color: #333;
  border-top: 1px solid #eee;
}
h1 {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  border-bottom: 2px solid #eee;
  padding-bottom: 15px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  color: #333;
}

.map-container {
  height: 300px;
  background-color: #f5f5f5;
  border-radius: 8px;
  margin: 15px 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: #666;
  border: 1px dashed #ccc;
  position: relative;
}

.map-placeholder i {
  font-size: 50px;
  margin-bottom: 15px;
  color: #4285F4; /* Color azul de Google */
}

.map-placeholder p {
  margin: 0;
  font-size: 16px;
}

.map-controls {
  display: flex;
  gap: 10px;
  margin-top: 10px;
}

.map-controls button {
  padding: 8px 15px;
  background-color: #4285F4;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.map-controls button:hover {
  background-color: #3367D6;
}
</style>
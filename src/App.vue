<template>
  <div id="app">
    <SensorData />
    <LocationList />
    <GoogleMapsSection />
  </div>
</template>

<script>
import SensorData from './components/SensorData.vue'
import LocationList from './components/LocationList.vue'
import GoogleMapsSection from './components/GoogleMapsSection.vue'

export default {
  name: 'App',
  components: {
    SensorData,
    LocationList,
    GoogleMapsSection
  }
}
</script>

<style>
/* Estilos globales */
</style>
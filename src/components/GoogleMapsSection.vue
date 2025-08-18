<template>
  <section class="map-section">
    <h1>Ubicación en el Mapa</h1>
    <div ref="mapContainer" class="map-container"></div>
    <div class="map-controls">
      <button @click="centerMap">Centrar Mapa</button>
      <button @click="getCurrentLocation">Mi Ubicación</button>
    </div>
  </section>
</template>

<script>
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'
import { getAuth, onAuthStateChanged } from 'firebase/auth'
import { getFirestore, collection, query, orderBy, limit, onSnapshot } from 'firebase/firestore'

export default {
  name: 'LeafletMap',
  data() {
    return {
      map: null,
      marker: null,
      lastLocation: null,
      userId: null,
      unsub: null,
      lastUpdateTime: null, // momento del último dato recibido
      checkInterval: null   // intervalo para limpiar marcador
    }
  },
  mounted() {
    const auth = getAuth()
    onAuthStateChanged(auth, (user) => {
      if (!user) {
        this.$router.push('/login')
        return
      }
      this.userId = user.uid
      this.initMap()
      this.listenLastGpsLocation()

      // Revisar cada segundo si hay datos recientes
      this.checkInterval = setInterval(() => {
        if (this.lastUpdateTime) {
          const diff = Date.now() - this.lastUpdateTime
          if (diff > 5000) { // 5 segundos sin datos
            console.log("No hay datos recientes, limpiando marcador")
            this.lastLocation = null
            if (this.marker) {
              this.map.removeLayer(this.marker)
              this.marker = null
            }
            this.lastUpdateTime = null
          }
        }
      }, 1000)
    })
  },
  beforeUnmount() {
    if (this.unsub) this.unsub()
    if (this.map) this.map.remove()
    if (this.checkInterval) clearInterval(this.checkInterval)
  },
  methods: {
    initMap() {
      this.map = L.map(this.$refs.mapContainer).setView([19.4326, -99.1332], 13)
      L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '&copy; OpenStreetMap contributors',
      }).addTo(this.map)

      this.marker = L.marker([19.4326, -99.1332])
        .addTo(this.map)
        .bindPopup("Cargando ubicación...")
        .openPopup()
    },

    listenLastGpsLocation() {
      const db = getFirestore()
      const locRef = collection(db, 'SensorUser', this.userId, 'sensor')

      const q = query(
        locRef,
        orderBy('timestamp', 'desc'),
        limit(1)
      )

      this.unsub = onSnapshot(q, (snapshot) => {
        if (!snapshot.empty) {
          const data = snapshot.docs[0].data()
          const coords = {
            lat: data.currentLatitude || data.latitude || 19.4326,
            lng: data.currentLongitude || data.longitude || -99.1332
          }
          console.log("Últimas coordenadas GPS desde Firebase:", coords)

          this.lastLocation = coords
          this.lastUpdateTime = Date.now() // <- actualizamos tiempo
          this.updateMap(coords)
        }
      }, (error) => {
        console.error('Error escuchando ubicación:', error)
      })
    },

    updateMap(coords) {
      if (!this.map) return

      if (!this.marker) {
        this.marker = L.marker([coords.lat, coords.lng])
          .addTo(this.map)
          .bindPopup("Última ubicación")
          .openPopup()
      } else {
        this.marker.setLatLng([coords.lat, coords.lng])
        this.marker.getPopup().setContent("Última ubicación").openOn(this.map)
      }

      this.map.setView([coords.lat, coords.lng], 15)
    },

    centerMap() {
      if (this.lastLocation && this.map) {
        this.map.setView([this.lastLocation.lat, this.lastLocation.lng], 15)
      }
    },

    getCurrentLocation() {
      if (!navigator.geolocation) {
        alert("Geolocalización no soportada por este navegador")
        return
      }

      navigator.geolocation.getCurrentPosition(
        (position) => {
          const coords = {
            lat: position.coords.latitude,
            lng: position.coords.longitude
          }
          this.updateMap(coords)
        },
        (error) => {
          console.error('Error obteniendo ubicación actual:', error)
          alert("No se pudo obtener la ubicación actual.")
        }
      )
    }
  }
}
</script>

<style scoped>
.map-container {
  height: 400px;
  border-radius: 8px;
  border: 1px solid #ccc;
  margin-bottom: 15px;
}
.map-controls {
  display: flex;
  gap: 10px;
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

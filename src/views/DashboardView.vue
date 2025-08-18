<template> 
  <div class="dashboard-container">
    <!-- Mostrar loader mientras validamos la sesión -->
    <div v-if="loadingAuth" class="loading">
      Cargando...
    </div>

    <!-- Contenido del dashboard solo si ya validamos sesión -->
    <template v-else>
      <header class="dashboard-header">
        <div class="user-info">
          <span class="user-icon">👤</span>
          <span class="user-email">{{ userEmail }}</span>
        </div>
        <button class="logout-button" @click="logout">Cerrar sesión</button>
      </header>

      <main class="dashboard-main">
        <section class="card">
          <SensorData />
        </section>
        <section class="card">
          <LocationList />
        </section>
        <section class="card map-card">
          <GoogleMapsSection />
        </section>
      </main>
    </template>
  </div>
</template>

<script>
import { signOut, onAuthStateChanged } from 'firebase/auth'
import { auth } from '../services/firebaseService'
import SensorData from '../components/SensorData.vue'
import LocationList from '../components/LocationList.vue'
import GoogleMapsSection from '../components/GoogleMapsSection.vue'

export default {
  name: 'DashboardView',
  components: {
    SensorData,
    LocationList,
    GoogleMapsSection
  },
  data() {
    return {
      userEmail: '',
      loadingAuth: true
    }
  },
  mounted() {
    onAuthStateChanged(auth, (user) => {
      if (user) {
        this.userEmail = user.email
        this.loadingAuth = false
      } else {
        this.$router.push('/')
      }
    })
  },
  methods: {
    async logout() {
      try {
        await signOut(auth)
        this.$router.push('/')
      } catch (error) {
        console.error('Error al cerrar sesión:', error)
      }
    }
  }
}
</script>

<style scoped>
.dashboard-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f1f5f9;
  font-family: 'Segoe UI', sans-serif;
}

.loading {
  margin: auto;
  font-size: 1.2rem;
  color: #333;
}

.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #0f172a;
  color: white;
  padding: 1rem 1.5rem;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

.user-info {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.user-icon {
  font-size: 1.4rem;
}

.user-email {
  font-weight: 500;
  font-size: 0.95rem;
  word-break: break-all;
}

.logout-button {
  background-color: #ef4444;
  border: none;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.3s;
}
.logout-button:hover {
  background-color: #dc2626;
}

.dashboard-main {
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

.card {
  background-color: white;
  border-radius: 12px;
  padding: 1rem;
  box-shadow: 0 4px 10px rgba(0,0,0,0.06);
}

.map-card {
  padding: 0;
  overflow: hidden;
}

@media (min-width: 768px) {
  .dashboard-main {
    padding: 2rem;
    gap: 2rem;
  }
}
</style>

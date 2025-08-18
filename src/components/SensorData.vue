<template>
  <div class="sensor-data">
    <header>
      <h1>SensorData</h1>
    </header>

    <section class="card-section">
      <div class="card heart-rate">
        <h2>Ritmo Cardíaco:</h2>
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
import { getAuth } from 'firebase/auth'
import { getFirestore, collection, query, where, orderBy, limit, onSnapshot } from 'firebase/firestore'

export default {
  name: 'SensorData',
  data() {
    return {
      heartRate: '--',
      accelerometer: '--',
      gyroscope: '--',
      unsubscribers: [],
      timers: {} // para limpiar sensores si no hay cambios
    }
  },
  mounted() {
    const auth = getAuth()
    const db = getFirestore()
    const user = auth.currentUser

    if (!user) {
      this.$router.push('/login')
      return
    }

    const uid = user.uid
    const sensoresRef = collection(db, 'SensorUser', uid, 'sensor')

    const listenToSensor = (sensorName, stateKey, timeout = 2000) => { // timeout en ms
      const q = query(
        sensoresRef,
        where('sensorName', '==', sensorName),
        orderBy('timestamp', 'desc'),
        limit(1)
      )
      
      const unsubscribe = onSnapshot(q, (snapshot) => {
        if (!snapshot.empty) {
          const data = snapshot.docs[0].data()
          this[stateKey] = data.value
          console.log(`[${sensorName}] Último valor:`, data.value, 'Timestamp:', data.timestamp)

          // Reiniciar timer cada vez que llega un nuevo dato
          if (this.timers[stateKey]) clearTimeout(this.timers[stateKey])
          this.timers[stateKey] = setTimeout(() => {
            this[stateKey] = '--'
            console.log(`[${sensorName}] No hubo cambios recientes, valor limpiado`)
          }, timeout)
          
        } else {
          this[stateKey] = '--'
          console.log(`[${sensorName}] Sin datos`)
        }
      }, (error) => {
        console.error(`Error escuchando ${sensorName}:`, error)
      })

      this.unsubscribers.push(unsubscribe)
    }

    // Escuchar cada sensor
    listenToSensor('Ritmo Cardíaco', 'heartRate')
    listenToSensor('Acelerómetro', 'accelerometer')
    listenToSensor('Giroscopio', 'gyroscope')
  },
  beforeUnmount() {
    // Limpiar listeners y timers
    this.unsubscribers.forEach(unsub => unsub())
    Object.values(this.timers).forEach(timer => clearTimeout(timer))
  }
}
</script>

<style scoped>
@import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css');

.sensor-data {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  width: 100%;
  padding: 20px 10px;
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

.card h2,
.card h3 {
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

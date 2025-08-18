<template>
  <h1>Dashboard</h1>
  <div class="sensor-dashboard">
    <div class="sensor-card heart-rate">
      <div class="chart-container"><canvas ref="heartRateChart"></canvas></div>
      <div class="sensor-label">Ritmo Cardíaco</div>
    </div>
    <div class="sensor-card accelerometer">
      <div class="chart-container"><canvas ref="accelerometerChart"></canvas></div>
      <div class="sensor-label">Acelerómetro</div>
    </div>
    <div class="sensor-card gyroscope">
      <div class="chart-container"><canvas ref="gyroscopeChart"></canvas></div>
      <div class="sensor-label">Giroscopio</div>
    </div>
  </div>
</template>

<script>
import { Chart, registerables } from 'chart.js'
import { getAuth } from 'firebase/auth'
import { getFirestore, collection, query, where, orderBy, limit, onSnapshot } from 'firebase/firestore'

Chart.register(...registerables);

export default {
  name: 'SensorDashboard',
  data() {
    return {
      charts: { heartRate: null, accelerometer: null, gyroscope: null },
      unsubscribers: [],
      timers: {},
      maxTimeout: 5000,
      maxPoints: 10,
      accelData: { X: [], Y: [], Z: [] },
      gyroData: { X: [], Y: [], Z: [] }
    }
  },
  mounted() {
    this.initCharts()
    const auth = getAuth()
    const db = getFirestore()
    const user = auth.currentUser
    if (!user) { this.$router.push('/login'); return }

    const uid = user.uid
    const sensoresRef = collection(db, 'SensorUser', uid, 'sensor')

    const listenToSensor = (sensorName, chartKey) => {
      const q = query(sensoresRef, where('sensorName','==',sensorName), orderBy('timestamp','desc'), limit(1))
      const unsubscribe = onSnapshot(q, snapshot=>{
        if(!snapshot.empty){
          const data = snapshot.docs[0].data()
          if(chartKey==='heartRate'){
            const value = parseInt(data.value)||0
            this.charts.heartRate.data.datasets[0].data=[value, 200-value]
            this.charts.heartRate.update()
          }
          else if(chartKey==='accelerometer'){
            const vals = data.value.split(',').map(v=>parseFloat(v.trim()))
            console.log('Accelerometer Raw Data:', data.value)
            console.log('Accelerometer Parsed:', vals)
            ['X','Y','Z'].forEach((axis,i)=>{
              this.accelData[axis].push(vals[i])
              if(this.accelData[axis].length>this.maxPoints) this.accelData[axis].shift()
              this.charts.accelerometer.data.datasets[i].data = this.accelData[axis]
            })
            this.charts.accelerometer.update()
          }
          else if(chartKey==='gyroscope'){
            const vals = data.value.split(',').map(v=>parseFloat(v.trim()))
            console.log('Gyroscope Raw Data:', data.value)
            console.log('Gyroscope Parsed:', vals)
            ['X','Y','Z'].forEach((axis,i)=>{
              this.gyroData[axis].push(vals[i])
              if(this.gyroData[axis].length>this.maxPoints) this.gyroData[axis].shift()
              this.charts.gyroscope.data.datasets[i].data = this.gyroData[axis]
            })
            this.charts.gyroscope.update()
          }

          if(this.timers[chartKey]) clearTimeout(this.timers[chartKey])
          this.timers[chartKey] = setTimeout(()=>{
            if(chartKey==='heartRate') this.charts.heartRate.data.datasets[0].data=[0,100]
            if(chartKey==='accelerometer') this.charts.accelerometer.data.datasets.forEach(ds=>ds.data=[])
            if(chartKey==='gyroscope') this.charts.gyroscope.data.datasets.forEach(ds=>ds.data=[])
            Object.values(this.charts).forEach(c=>c.update())
          }, this.maxTimeout)
        } else {
          if(chartKey==='heartRate') this.charts.heartRate.data.datasets[0].data=[0,100]
          if(chartKey==='accelerometer') this.charts.accelerometer.data.datasets.forEach(ds=>ds.data=[])
          if(chartKey==='gyroscope') this.charts.gyroscope.data.datasets.forEach(ds=>ds.data=[])
          Object.values(this.charts).forEach(c=>c.update())
        }
      }, error=>console.error(error))
      this.unsubscribers.push(unsubscribe)
    }

    listenToSensor('Ritmo Cardíaco','heartRate')
    listenToSensor('Acelerómetro','accelerometer')
    listenToSensor('Giroscopio','gyroscope')
  },
  beforeUnmount(){
    this.unsubscribers.forEach(u=>u())
    Object.values(this.timers).forEach(t=>clearTimeout(t))
    Object.values(this.charts).forEach(c=>c.destroy())
  },
  methods:{
    initCharts(){
      // Doughnut → Ritmo Cardíaco
      this.charts.heartRate = new Chart(this.$refs.heartRateChart,{
        type:'doughnut',
        data:{ labels:['BPM','Restante'], datasets:[{data:[0,100], backgroundColor:['#e74c3c','#ecf0f1']}] },
        options:{ responsive:true }
      })
      // Barras → Acelerómetro
      this.charts.accelerometer = new Chart(this.$refs.accelerometerChart,{
        type:'bar',
        data:{ labels:['X','Y','Z'], datasets:[
          {label:'X', data:[], backgroundColor:'#3498db'},
          {label:'Y', data:[], backgroundColor:'#2ecc71'},
          {label:'Z', data:[], backgroundColor:'#f1c40f'}
        ]},
        options:{ responsive:true, scales:{y:{beginAtZero:false, min:-30, max:30}} }
      })
      // Radar → Giroscopio
      this.charts.gyroscope = new Chart(this.$refs.gyroscopeChart,{
        type:'radar',
        data:{ labels:['X','Y','Z'], datasets:[
          {label:'X', data:[], backgroundColor:'rgba(155,89,182,0.2)', borderColor:'#9b59b6'},
          {label:'Y', data:[], backgroundColor:'rgba(26,188,156,0.2)', borderColor:'#1abc9c'},
          {label:'Z', data:[], backgroundColor:'rgba(243,156,18,0.2)', borderColor:'#f39c12'}
        ]},
        options:{ responsive:true, scales:{r:{min:-15,max:15}} }
      })
    }
  }
}
</script>

<style scoped>
.sensor-dashboard{ display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:20px; padding:20px; }
.sensor-card{ background:white; border-radius:12px; padding:20px; box-shadow:0 4px 12px rgba(0,0,0,0.1); }
.chart-container{ height:200px; }
.sensor-label{ text-align:center; font-weight:600; margin-top:10px; }
</style>

<template>
      <h1>Dashboard</h1>
  <div class="sensor-dashboard">
    <!-- Gráfico de Ritmo Cardíaco -->
    <div class="sensor-card heart-rate">
      <div class="chart-container">
        <canvas ref="heartRateChart"></canvas>
      </div>
      <div class="sensor-label">Ritmo Cardíaco</div>
      <div class="sensor-icon">
        <i class="fas fa-heartbeat"></i>
      </div>
    </div>

    <!-- Gráfico de Acelerómetro -->
    <div class="sensor-card accelerometer">
      <div class="chart-container">
        <canvas ref="accelerometerChart"></canvas>
      </div>
      <div class="sensor-label">Acelerómetro</div>
      <div class="sensor-icon">
        <i class="fas fa-arrows-alt"></i>
      </div>
    </div>

    <!-- Gráfico de Giroscopio -->
    <div class="sensor-card gyroscope">
      <div class="chart-container">
        <canvas ref="gyroscopeChart"></canvas>
      </div>
      <div class="sensor-label">Giroscopio</div>
      <div class="sensor-icon">
        <i class="fas fa-compass"></i>
      </div>
    </div>
  </div>
</template>

<script>
import { Chart, registerables } from 'chart.js';
Chart.register(...registerables);

export default {
  name: 'SensorDashboard',
  data() {
    return {
      heartRateData: [72, 75, 78, 80, 83, 82, 81, 79, 77, 76],
      accelerometerData: {
        x: [0.9, 1.0, 1.1, 1.05, 1.07, 1.1, 1.08, 1.06, 1.04, 1.07],
        y: [3.5, 3.6, 3.7, 3.8, 3.85, 3.9, 3.87, 3.83, 3.81, 3.85],
        z: [8.5, 8.6, 8.7, 8.8, 8.89, 8.9, 8.88, 8.86, 8.84, 8.89]
      },
      gyroscopeData: {
        x: [-0.5, -0.6, -0.65, -0.7, -0.74, -0.73, -0.72, -0.71, -0.7, -0.74],
        y: [0.8, 0.85, 0.9, 0.95, 1.0, 0.99, 0.98, 0.97, 0.96, 1.0],
        z: [0.4, 0.45, 0.5, 0.52, 0.54, 0.53, 0.52, 0.51, 0.5, 0.54]
      },
      timeLabels: Array.from({length: 10}, (_, i) => `${i*2}s`),
      charts: {
        heartRate: null,
        accelerometer: null,
        gyroscope: null
      }
    }
  },
  mounted() {
    this.initCharts();
    
    // Simular actualización de datos en tiempo real
    setInterval(() => {
      this.updateChartData();
    }, 2000);
  },
  methods: {
    initCharts() {
      // Gráfico de Ritmo Cardíaco (Línea)
      this.charts.heartRate = new Chart(this.$refs.heartRateChart, {
        type: 'line',
        data: {
          labels: this.timeLabels,
          datasets: [{
            label: 'BPM',
            data: this.heartRateData,
            borderColor: '#e74c3c',
            backgroundColor: 'rgba(231, 76, 60, 0.1)',
            borderWidth: 2,
            tension: 0.4,
            fill: true
          }]
        },
        options: this.getChartOptions('bpm')
      });

      // Gráfico de Acelerómetro (Barras)
      this.charts.accelerometer = new Chart(this.$refs.accelerometerChart, {
        type: 'bar',
        data: {
          labels: ['X', 'Y', 'Z'],
          datasets: [{
            label: 'Última lectura',
            data: [
              this.accelerometerData.x.slice(-1)[0],
              this.accelerometerData.y.slice(-1)[0],
              this.accelerometerData.z.slice(-1)[0]
            ],
            backgroundColor: [
              'rgba(52, 152, 219, 0.7)',
              'rgba(52, 152, 219, 0.5)',
              'rgba(52, 152, 219, 0.3)'
            ],
            borderColor: [
              'rgba(52, 152, 219, 1)',
              'rgba(52, 152, 219, 1)',
              'rgba(52, 152, 219, 1)'
            ],
            borderWidth: 1
          }]
        },
        options: this.getChartOptions('m/s²')
      });

      // Gráfico de Giroscopio (Radar)
      this.charts.gyroscope = new Chart(this.$refs.gyroscopeChart, {
        type: 'radar',
        data: {
          labels: ['Eje X', 'Eje Y', 'Eje Z'],
          datasets: [{
            label: 'Giroscopio',
            data: [
              this.gyroscopeData.x.slice(-1)[0],
              this.gyroscopeData.y.slice(-1)[0],
              this.gyroscopeData.z.slice(-1)[0]
            ],
            backgroundColor: 'rgba(46, 204, 113, 0.2)',
            borderColor: 'rgba(46, 204, 113, 1)',
            pointBackgroundColor: 'rgba(46, 204, 113, 1)',
            pointBorderColor: '#fff',
            pointHoverBackgroundColor: '#fff',
            pointHoverBorderColor: 'rgba(46, 204, 113, 1)'
          }]
        },
        options: this.getChartOptions('rad/s')
      });
    },
    
    getChartOptions(unit) {
      return {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
          legend: {
            display: false
          },
          tooltip: {
            callbacks: {
              label: function(context) {
                return `${context.dataset.label}: ${context.raw} ${unit}`;
              }
            }
          }
        },
        scales: {
          r: {
            // Solo para gráfico radar
            angleLines: {
              display: true
            },
            suggestedMin: -2,
            suggestedMax: 2
          }
        }
      };
    },
    
    updateChartData() {
      // Simular nuevos datos
      const lastHeartRate = this.heartRateData.slice(-1)[0];
      const newHeartRate = lastHeartRate + (Math.random() * 4 - 2);
      this.heartRateData = [...this.heartRateData.slice(1), newHeartRate];
      
      // Actualizar gráfico de ritmo cardíaco
      this.charts.heartRate.data.datasets[0].data = this.heartRateData;
      this.charts.heartRate.update();
      
      // Actualizar datos del acelerómetro
      const updateAxis = (axis) => axis.slice(-1)[0] + (Math.random() * 0.2 - 0.1);
      this.accelerometerData.x = [...this.accelerometerData.x.slice(1), updateAxis(this.accelerometerData.x)];
      this.accelerometerData.y = [...this.accelerometerData.y.slice(1), updateAxis(this.accelerometerData.y)];
      this.accelerometerData.z = [...this.accelerometerData.z.slice(1), updateAxis(this.accelerometerData.z)];
      
      this.charts.accelerometer.data.datasets[0].data = [
        this.accelerometerData.x.slice(-1)[0],
        this.accelerometerData.y.slice(-1)[0],
        this.accelerometerData.z.slice(-1)[0]
      ];
      this.charts.accelerometer.update();
      
      // Actualizar datos del giroscopio
      this.gyroscopeData.x = [...this.gyroscopeData.x.slice(1), updateAxis(this.gyroscopeData.x)];
      this.gyroscopeData.y = [...this.gyroscopeData.y.slice(1), updateAxis(this.gyroscopeData.y)];
      this.gyroscopeData.z = [...this.gyroscopeData.z.slice(1), updateAxis(this.gyroscopeData.z)];
      
      this.charts.gyroscope.data.datasets[0].data = [
        this.gyroscopeData.x.slice(-1)[0],
        this.gyroscopeData.y.slice(-1)[0],
        this.gyroscopeData.z.slice(-1)[0]
      ];
      this.charts.gyroscope.update();
    }
  },
  beforeUnmount() {
    // Destruir los gráficos al desmontar el componente
    Object.values(this.charts).forEach(chart => chart.destroy());
  }
}
</script>

<style scoped>
@import url('https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css');

.sensor-dashboard {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
  padding: 20px;
  max-width: 1000px;
  margin: 0 auto;
}

.sensor-card {
  position: relative;
  background: white;
  border-radius: 12px;
  padding: 25px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
  min-height: 300px;
}

.sensor-card:hover {
  transform: translateY(-5px);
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
.heart-rate {
  border-top: 4px solid #e74c3c;
}

.accelerometer {
  border-top: 4px solid #3498db;
}

.gyroscope {
  border-top: 4px solid #2ecc71;
}

.chart-container {
  position: relative;
  height: 200px;
  width: 100%;
  margin-bottom: 15px;
}

.sensor-label {
  font-size: 18px;
  font-weight: 600;
  color: #34495e;
  margin-bottom: 10px;
  text-align: center;
}

.sensor-icon {
  position: absolute;
  top: 20px;
  right: 20px;
  font-size: 24px;
  color: rgba(0, 0, 0, 0.1);
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .sensor-dashboard {
    grid-template-columns: 1fr;
  }
  
  .sensor-card {
    min-height: 250px;
  }
}
</style>
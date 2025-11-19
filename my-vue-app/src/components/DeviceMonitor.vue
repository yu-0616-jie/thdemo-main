<template>
  <div class="monitor-container">
    <!-- 实时监控面板 -->
    <div class="monitor-panel">
      <div class="panel-header">
        <h3>实时监控</h3>
        <div class="connection-status" :class="{ connected: isConnected }">
          <span class="status-dot"></span>
          {{ isConnected ? '连接正常' : '连接断开' }}
        </div>
      </div>

      <!-- 监控数据展示 -->
      <div class="monitor-data">
        <div class="data-item" v-for="device in monitoredDevices" :key="device.id">
          <div class="device-header">
            <h4>{{ device.name }}</h4>
            <span class="status-badge" :class="getStatusClass(device.status)">
              {{ statusText(device.status) }}
            </span>
          </div>
          
          <div class="sensor-data">
            <div class="data-row">
              <span class="label">温度:</span>
              <span class="value" :class="getTemperatureClass(device.temp)">
                {{ device.temp || '--' }}°C
              </span>
            </div>
            <div class="data-row">
              <span class="label">湿度:</span>
              <span class="value" :class="getHumidityClass(device.humidity)">
                {{ device.humidity || '--' }}%
              </span>
            </div>
            <div class="data-row">
              <span class="label">最后更新:</span>
              <span class="value">{{ formatTime(device.updated_at) }}</span>
            </div>
          </div>

          <!-- 报警状态 -->
          <div class="alert-status" v-if="device.alerts && device.alerts.length > 0">
            <div class="alert-item" v-for="alert in device.alerts" :key="alert.id">
              <span class="alert-icon">{{ getAlertIcon(alert.level) }}</span>
              <span class="alert-text">{{ alert.message }}</span>
              <span class="alert-time">{{ formatTime(alert.created_at) }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 图表展示区域 -->
    <div class="charts-section" v-if="selectedDevice">
      <h3>传感器数据趋势</h3>
      <div class="chart-tabs">
        <button 
          v-for="chartType in chartTypes" 
          :key="chartType.key"
          :class="{ active: activeChart === chartType.key }"
          @click="activeChart = chartType.key"
        >
          {{ chartType.name }}
        </button>
      </div>
      
      <div class="chart-container">
        <!-- 这里可以集成图表库，如 ECharts 或 Chart.js -->
        <div class="chart-placeholder">
          <p>{{ getChartTitle() }}</p>
          <div class="chart-visual">
            <div class="data-line" v-for="(point, index) in chartData" :key="index"
                 :style="{ left: (index * 10) + '%', height: point + '%' }"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue';
import { showNotify } from '@nutui/nutui';

// 响应式数据
const isConnected = ref(false);
const monitoredDevices = ref([]);
const selectedDevice = ref(null);
const activeChart = ref('temperature');
const chartData = ref([20, 35, 45, 30, 50, 25, 40]);

const chartTypes = [
  { key: 'temperature', name: '温度趋势' },
  { key: 'humidity', name: '湿度趋势' },
  { key: 'pressure', name: '气压趋势' }
];

// WebSocket连接管理
let ws = null;
let reconnectTimer = null;

// 初始化监控
const initMonitor = async () => {
  try {
    // 模拟获取监控设备列表
    monitoredDevices.value = [
      {
        id: 1,
        name: '土壤传感器-01',
        status: 0,
        temp: 25.6,
        humidity: 65.2,
        updated_at: new Date().toISOString(),
        alerts: []
      },
      {
        id: 2,
        name: '空气传感器-02', 
        status: 1,
        temp: null,
        humidity: null,
        updated_at: new Date(Date.now() - 300000).toISOString(),
        alerts: [
          {
            id: 1,
            level: 'warning',
            message: '设备离线超过5分钟',
            created_at: new Date(Date.now() - 300000).toISOString()
          }
        ]
      },
      {
        id: 3,
        name: '光照传感器-03',
        status: 0,
        temp: 28.1,
        humidity: 58.7,
        updated_at: new Date().toISOString(),
        alerts: [
          {
            id: 2,
            level: 'info',
            message: '光照强度正常',
            created_at: new Date().toISOString()
          }
        ]
      }
    ];
    
    connectWebSocket();
  } catch (error) {
    console.error('初始化监控失败:', error);
    showNotify.danger('监控初始化失败');
  }
};

// WebSocket连接
const connectWebSocket = () => {
  try {
    // 模拟WebSocket连接
    ws = {
      send: (data) => console.log('发送数据:', data),
      close: () => console.log('WebSocket关闭')
    };
    
    isConnected.value = true;
    console.log('监控连接已建立');
    
    // 模拟实时数据更新
    startDataSimulation();
  } catch (error) {
    console.error('WebSocket连接失败:', error);
    isConnected.value = false;
    scheduleReconnect();
  }
};

// 重新连接
const scheduleReconnect = () => {
  if (reconnectTimer) clearTimeout(reconnectTimer);
  reconnectTimer = setTimeout(() => {
    console.log('尝试重新连接...');
    connectWebSocket();
  }, 5000);
};

// 模拟数据更新
const startDataSimulation = () => {
  setInterval(() => {
    if (!isConnected.value) return;
    
    // 随机更新部分设备数据
    const deviceIndex = Math.floor(Math.random() * monitoredDevices.value.length);
    const device = monitoredDevices.value[deviceIndex];
    
    if (device.status === 0) { // 只有在线设备才更新数据
      device.temp = +(20 + Math.random() * 15).toFixed(1);
      device.humidity = +(50 + Math.random() * 30).toFixed(1);
      device.updated_at = new Date().toISOString();
    }
    
    // 更新图表数据
    updateChartData();
  }, 3000);
};

// 更新图表数据
const updateChartData = () => {
  chartData.value = chartData.value.slice(1).concat([
    Math.floor(Math.random() * 80) + 10
  ]);
};

// 工具函数
const getStatusClass = (status) => {
  const classes = {
    0: 'status-healthy',
    1: 'status-offline', 
    2: 'status-warning'
  };
  return classes[status] || 'status-unknown';
};

const getTemperatureClass = (temp) => {
  if (!temp) return '';
  if (temp > 35) return 'temp-high';
  if (temp < 15) return 'temp-low';
  return 'temp-normal';
};

const getHumidityClass = (humidity) => {
  if (!humidity) return '';
  if (humidity > 80) return 'humidity-high';
  if (humidity < 30) return 'humidity-low';
  return 'humidity-normal';
};

const getAlertIcon = (level) => {
  const icons = {
    info: 'ℹ️',
    warning: '⚠️',
    error: '🚨',
    critical: '🔴'
  };
  return icons[level] || '📊';
};

const formatTime = (timeStr) => {
  if (!timeStr) return '--';
  const time = new Date(timeStr);
  return time.toLocaleTimeString('zh-CN', { 
    hour: '2-digit', 
    minute: '2-digit' 
  });
};

const getChartTitle = () => {
  const titles = {
    temperature: '温度变化趋势 (°C)',
    humidity: '湿度变化趋势 (%)',
    pressure: '气压变化趋势 (hPa)'
  };
  return titles[activeChart.value] || '数据趋势';
};

// 生命周期
onMounted(() => {
  initMonitor();
});

onUnmounted(() => {
  if (ws) {
    ws.close();
  }
  if (reconnectTimer) {
    clearTimeout(reconnectTimer);
  }
});
</script>

<style scoped>
.monitor-container {
  padding: 16px;
  background-color: var(--background-color);
}

.monitor-panel {
  background-color: var(--surface-color);
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 8px var(--shadow-color);
  border: 1px solid var(--border-color);
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--border-color);
}

.panel-header h3 {
  margin: 0;
  color: var(--text-primary);
  font-size: 18px;
  font-weight: bold;
}

.connection-status {
  display: flex;
  align-items: center;
  font-size: 14px;
  color: var(--text-secondary);
}

.connection-status.connected {
  color: var(--primary-color);
}

.connection-status .status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  margin-right: 6px;
  background-color: var(--text-secondary);
}

.connection-status.connected .status-dot {
  background-color: var(--primary-color);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { opacity: 1; }
  50% { opacity: 0.5; }
  100% { opacity: 1; }
}

.monitor-data {
  display: grid;
  gap: 16px;
}

.data-item {
  background-color: var(--background-color);
  border-radius: 8px;
  padding: 16px;
  border: 1px solid var(--border-color);
}

.device-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.device-header h4 {
  margin: 0;
  color: var(--text-primary);
  font-size: 16px;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: bold;
}

.status-healthy {
  background-color: rgba(34, 197, 94, 0.1);
  color: #22c55e;
}

.status-offline {
  background-color: rgba(107, 114, 128, 0.1);
  color: #6b7280;
}

.status-warning {
  background-color: rgba(245, 158, 11, 0.1);
  color: #f59e0b;
}

.sensor-data {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 8px;
  margin-bottom: 12px;
}

.data-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 14px;
}

.data-row .label {
  color: var(--text-secondary);
}

.data-row .value {
  color: var(--text-primary);
  font-weight: 500;
}

.temp-high, .humidity-high {
  color: #dc2626;
}

.temp-low, .humidity-low {
  color: #2563eb;
}

.temp-normal, .humidity-normal {
  color: #16a34a;
}

.alert-status {
  border-top: 1px solid var(--border-color);
  padding-top: 12px;
  margin-top: 12px;
}

.alert-item {
  display: flex;
  align-items: center;
  padding: 6px 0;
  font-size: 13px;
}

.alert-icon {
  margin-right: 8px;
}

.alert-text {
  flex: 1;
  color: var(--text-primary);
}

.alert-time {
  color: var(--text-secondary);
  font-size: 12px;
}

.charts-section {
  background-color: var(--surface-color);
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 8px var(--shadow-color);
  border: 1px solid var(--border-color);
}

.charts-section h3 {
  margin: 0 0 16px 0;
  color: var(--text-primary);
  font-size: 18px;
  font-weight: bold;
}

.chart-tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.chart-tabs button {
  padding: 8px 16px;
  border: 1px solid var(--border-color);
  background-color: var(--background-color);
  color: var(--text-secondary);
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.chart-tabs button.active {
  background-color: var(--primary-color);
  color: white;
  border-color: var(--primary-color);
}

.chart-container {
  height: 200px;
  background-color: var(--background-color);
  border-radius: 8px;
  padding: 16px;
  border: 1px solid var(--border-color);
}

.chart-placeholder {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.chart-placeholder p {
  margin: 0 0 20px 0;
  color: var(--text-primary);
  font-size: 14px;
}

.chart-visual {
  width: 100%;
  height: 100px;
  position: relative;
  background: linear-gradient(to top, var(--primary-color) 1px, transparent 1px);
  background-size: 100% 20%;
}

.data-line {
  position: absolute;
  bottom: 0;
  width: 8px;
  background: linear-gradient(to top, var(--primary-color), var(--primary-light));
  border-radius: 4px 4px 0 0;
  transition: height 0.3s ease;
}
</style>
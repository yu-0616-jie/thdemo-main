<template>
  <div class="alerts-page">
    <nut-navbar title="报警记录" left-show @click-back="onClick">
      <template #right>
        <span class="filter-btn" @click="showFilter = !showFilter">
          筛选
        </span>
      </template>
    </nut-navbar>

    <!-- 筛选面板 -->
    <div class="filter-panel" v-if="showFilter">
      <div class="filter-section">
        <h4>报警级别</h4>
        <div class="filter-options">
          <label v-for="level in alertLevels" :key="level.key" class="filter-option">
            <input 
              type="checkbox" 
              v-model="filters.levels" 
              :value="level.key"
            />
            <span class="level-badge" :class="level.key">{{ level.name }}</span>
          </label>
        </div>
      </div>

      <div class="filter-section">
        <h4>设备类型</h4>
        <div class="filter-options">
          <label v-for="type in deviceTypes" :key="type.key" class="filter-option">
            <input 
              type="checkbox" 
              v-model="filters.types" 
              :value="type.key"
            />
            {{ type.name }}
          </label>
        </div>
      </div>

      <div class="filter-actions">
        <nut-button size="small" @click="applyFilters">应用筛选</nut-button>
        <nut-button size="small" type="default" @click="resetFilters">重置</nut-button>
      </div>
    </div>

    <!-- 报警统计 -->
    <div class="alert-stats">
      <div class="stat-item" :class="{ active: selectedTab === 'all' }" @click="selectTab('all')">
        <span class="stat-number">{{ alertStats.all }}</span>
        <span class="stat-label">全部</span>
      </div>
      <div class="stat-item" :class="{ active: selectedTab === 'critical' }" @click="selectTab('critical')">
        <span class="stat-number">{{ alertStats.critical }}</span>
        <span class="stat-label">严重</span>
      </div>
      <div class="stat-item" :class="{ active: selectedTab === 'warning' }" @click="selectTab('warning')">
        <span class="stat-number">{{ alertStats.warning }}</span>
        <span class="stat-label">警告</span>
      </div>
      <div class="stat-item" :class="{ active: selectedTab === 'info' }" @click="selectTab('info')">
        <span class="stat-number">{{ alertStats.info }}</span>
        <span class="stat-label">信息</span>
      </div>
    </div>

    <!-- 报警列表 -->
    <div class="alerts-list">
      <div 
        v-for="alert in filteredAlerts" 
        :key="alert.id"
        class="alert-item"
        :class="alert.level"
        @click="viewAlertDetail(alert)"
      >
        <div class="alert-header">
          <div class="alert-icon">
            {{ getAlertIcon(alert.level) }}
          </div>
          <div class="alert-info">
            <h4>{{ alert.deviceName }}</h4>
            <p class="alert-message">{{ alert.message }}</p>
            <div class="alert-meta">
              <span class="device-type">{{ alert.deviceType }}</span>
              <span class="alert-time">{{ formatTime(alert.created_at) }}</span>
            </div>
          </div>
          <div class="alert-status">
            <span class="status-badge" :class="getStatusClass(alert.status)">
              {{ getStatusText(alert.status) }}
            </span>
          </div>
        </div>

        <!-- 报警详情 -->
        <div class="alert-details" v-if="alert.expanded">
          <div class="detail-section">
            <h5>报警详情</h5>
            <p>{{ alert.description || '暂无详细描述' }}</p>
          </div>
          
          <div class="detail-section" v-if="alert.value">
            <h5>当前值</h5>
            <p>{{ alert.value }}</p>
          </div>

          <div class="detail-section">
            <h5>建议操作</h5>
            <p>{{ alert.suggestion || '请检查设备状态' }}</p>
          </div>

          <div class="detail-actions">
            <nut-button 
              v-if="alert.status === 'active'" 
              size="small" 
              type="primary"
              @click.stop="acknowledgeAlert(alert.id)"
            >
              确认报警
            </nut-button>
            <nut-button 
              v-if="alert.status === 'active'" 
              size="small" 
              type="danger"
              @click.stop="resolveAlert(alert.id)"
            >
              标记解决
            </nut-button>
          </div>
        </div>
      </div>

      <!-- 空状态 -->
      <div v-if="filteredAlerts.length === 0" class="empty-state">
        <div class="empty-icon">📋</div>
        <p>暂无报警记录</p>
        <p class="empty-desc">设备运行正常</p>
      </div>
    </div>

    <HyTabBar />
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from "vue";
import { useRouter } from "vue-router";
import { showNotify } from "@nutui/nutui";
import HyTabBar from "@/components/Hytabbar.vue";

const router = useRouter();

// 响应式数据
const showFilter = ref(false);
const selectedTab = ref('all');
const alerts = ref([]);

// 筛选条件
const filters = reactive({
  levels: [],
  types: []
});

// 报警级别选项
const alertLevels = [
  { key: 'critical', name: '严重' },
  { key: 'warning', name: '警告' },
  { key: 'info', name: '信息' }
];

// 设备类型选项
const deviceTypes = [
  { key: 'soil', name: '土壤传感器' },
  { key: 'air', name: '空气传感器' },
  { key: 'light', name: '光照传感器' }
];

// 报警统计数据
const alertStats = computed(() => {
  const stats = {
    all: alerts.value.length,
    critical: 0,
    warning: 0,
    info: 0
  };

  alerts.value.forEach(alert => {
    stats[alert.level] = (stats[alert.level] || 0) + 1;
  });

  return stats;
});

// 筛选后的报警列表
const filteredAlerts = computed(() => {
  let filtered = alerts.value;

  // 按标签页筛选
  if (selectedTab.value !== 'all') {
    filtered = filtered.filter(alert => alert.level === selectedTab.value);
  }

  // 按级别筛选
  if (filters.levels.length > 0) {
    filtered = filtered.filter(alert => filters.levels.includes(alert.level));
  }

  // 按类型筛选
  if (filters.types.length > 0) {
    filtered = filtered.filter(alert => filters.types.includes(alert.deviceType));
  }

  return filtered.sort((a, b) => new Date(b.created_at) - new Date(a.created_at));
});

// 模拟报警数据
const loadAlerts = async () => {
  // 模拟API调用
  alerts.value = [
    {
      id: 1,
      deviceName: '土壤传感器-01',
      deviceType: 'soil',
      level: 'warning',
      status: 'active',
      message: '土壤湿度过低',
      description: '检测到土壤湿度低于正常阈值，可能影响作物生长',
      value: '湿度: 25%',
      suggestion: '建议检查灌溉系统，适当增加浇水频率',
      created_at: new Date(Date.now() - 1800000).toISOString(),
      expanded: false
    },
    {
      id: 2,
      deviceName: '空气传感器-02',
      deviceType: 'air',
      level: 'critical',
      status: 'active',
      message: '设备离线',
      description: '设备已离线超过10分钟，可能存在故障',
      value: '连接状态: 断开',
      suggestion: '请检查设备电源和网络连接',
      created_at: new Date(Date.now() - 3600000).toISOString(),
      expanded: false
    },
    {
      id: 3,
      deviceName: '光照传感器-03',
      deviceType: 'light',
      level: 'info',
      status: 'resolved',
      message: '光照强度正常',
      description: '当前光照强度符合植物生长需求',
      value: '光照: 45000 lux',
      suggestion: '设备运行正常，无需操作',
      created_at: new Date(Date.now() - 7200000).toISOString(),
      expanded: false
    },
    {
      id: 4,
      deviceName: '土壤传感器-04',
      deviceType: 'soil',
      level: 'warning',
      status: 'acknowledged',
      message: '土壤温度异常',
      description: '土壤温度超过安全范围',
      value: '温度: 38°C',
      suggestion: '检查是否有热源靠近，检查传感器位置',
      created_at: new Date(Date.now() - 10800000).toISOString(),
      expanded: false
    }
  ];
};

// 工具函数
const getAlertIcon = (level) => {
  const icons = {
    critical: '🔴',
    warning: '⚠️',
    info: 'ℹ️'
  };
  return icons[level] || '📊';
};

const getStatusClass = (status) => {
  const classes = {
    active: 'status-active',
    acknowledged: 'status-acknowledged',
    resolved: 'status-resolved'
  };
  return classes[status] || 'status-unknown';
};

const getStatusText = (status) => {
  const texts = {
    active: '活跃',
    acknowledged: '已确认',
    resolved: '已解决'
  };
  return texts[status] || '未知';
};

const formatTime = (timeStr) => {
  if (!timeStr) return '--';
  const time = new Date(timeStr);
  const now = new Date();
  const diff = now - time;
  
  if (diff < 3600000) { // 1小时内
    return Math.floor(diff / 60000) + '分钟前';
  } else if (diff < 86400000) { // 24小时内
    return Math.floor(diff / 3600000) + '小时前';
  } else {
    return time.toLocaleDateString('zh-CN');
  }
};

// 事件处理
const selectTab = (tab) => {
  selectedTab.value = tab;
};

const viewAlertDetail = (alert) => {
  alert.expanded = !alert.expanded;
};

const acknowledgeAlert = async (alertId) => {
  try {
    // 模拟API调用
    const alert = alerts.value.find(a => a.id === alertId);
    if (alert) {
      alert.status = 'acknowledged';
      showNotify.success('报警已确认');
    }
  } catch (error) {
    showNotify.danger('确认报警失败');
  }
};

const resolveAlert = async (alertId) => {
  try {
    // 模拟API调用
    const alert = alerts.value.find(a => a.id === alertId);
    if (alert) {
      alert.status = 'resolved';
      showNotify.success('报警已标记为已解决');
    }
  } catch (error) {
    showNotify.danger('标记解决失败');
  }
};

const applyFilters = () => {
  showFilter.value = false;
  showNotify.success('筛选条件已应用');
};

const resetFilters = () => {
  filters.levels = [];
  filters.types = [];
  selectedTab.value = 'all';
  showNotify.info('筛选条件已重置');
};

const onClick = () => {
  router.push("/");
};

// 生命周期
onMounted(() => {
  loadAlerts();
});
</script>

<style scoped>
.alerts-page {
  min-height: 100vh;
  background-color: var(--background-color);
}

.filter-btn {
  color: var(--primary-color);
  cursor: pointer;
  font-size: 14px;
}

.filter-panel {
  background-color: var(--surface-color);
  padding: 16px;
  border-bottom: 1px solid var(--border-color);
}

.filter-section {
  margin-bottom: 16px;
}

.filter-section h4 {
  margin: 0 0 8px 0;
  color: var(--text-primary);
  font-size: 14px;
  font-weight: 600;
}

.filter-options {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.filter-option {
  display: flex;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  font-size: 13px;
}

.level-badge {
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: bold;
}

.level-badge.critical {
  background-color: rgba(220, 38, 38, 0.1);
  color: #dc2626;
}

.level-badge.warning {
  background-color: rgba(245, 158, 11, 0.1);
  color: #f59e0b;
}

.level-badge.info {
  background-color: rgba(59, 130, 246, 0.1);
  color: #3b82f6;
}

.filter-actions {
  display: flex;
  gap: 8px;
  margin-top: 16px;
}

.alert-stats {
  display: flex;
  background-color: var(--surface-color);
  padding: 16px;
  border-bottom: 1px solid var(--border-color);
}

.stat-item {
  flex: 1;
  text-align: center;
  cursor: pointer;
  padding: 8px;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.stat-item.active {
  background-color: var(--primary-color);
  color: white;
}

.stat-item:not(.active) {
  color: var(--text-secondary);
}

.stat-item:hover:not(.active) {
  background-color: var(--background-color);
}

.stat-number {
  display: block;
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 12px;
}

.alerts-list {
  padding: 16px;
}

.alert-item {
  background-color: var(--surface-color);
  border-radius: 12px;
  padding: 16px;
  margin-bottom: 12px;
  border-left: 4px solid;
  cursor: pointer;
  transition: all 0.3s ease;
}

.alert-item.critical {
  border-left-color: #dc2626;
  background-color: rgba(220, 38, 38, 0.05);
}

.alert-item.warning {
  border-left-color: #f59e0b;
  background-color: rgba(245, 158, 11, 0.05);
}

.alert-item.info {
  border-left-color: #3b82f6;
  background-color: rgba(59, 130, 246, 0.05);
}

.alert-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px var(--shadow-color);
}

.alert-header {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.alert-icon {
  font-size: 20px;
  margin-top: 2px;
}

.alert-info {
  flex: 1;
}

.alert-info h4 {
  margin: 0 0 4px 0;
  color: var(--text-primary);
  font-size: 16px;
  font-weight: 600;
}

.alert-message {
  margin: 0 0 8px 0;
  color: var(--text-primary);
  font-size: 14px;
}

.alert-meta {
  display: flex;
  gap: 12px;
  font-size: 12px;
  color: var(--text-secondary);
}

.device-type {
  background-color: var(--background-color);
  padding: 2px 6px;
  border-radius: 4px;
}

.alert-status {
  margin-left: auto;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 11px;
  font-weight: bold;
}

.status-active {
  background-color: rgba(220, 38, 38, 0.1);
  color: #dc2626;
}

.status-acknowledged {
  background-color: rgba(245, 158, 11, 0.1);
  color: #f59e0b;
}

.status-resolved {
  background-color: rgba(34, 197, 94, 0.1);
  color: #22c55e;
}

.alert-details {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid var(--border-color);
}

.detail-section {
  margin-bottom: 12px;
}

.detail-section h5 {
  margin: 0 0 4px 0;
  color: var(--text-primary);
  font-size: 13px;
  font-weight: 600;
}

.detail-section p {
  margin: 0;
  color: var(--text-secondary);
  font-size: 13px;
  line-height: 1.4;
}

.detail-actions {
  display: flex;
  gap: 8px;
  margin-top: 16px;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: var(--text-secondary);
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 16px;
}

.empty-state p {
  margin: 0 0 8px 0;
  font-size: 16px;
}

.empty-desc {
  font-size: 14px;
  color: var(--text-secondary);
}
</style>
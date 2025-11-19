<template>
  <div class="container">
    <!-- 顶部固定导航栏 -->
    <div class="header">
      <p class="title">农业传感器</p>
      <span class="refresh-icon" @click="refreshFun">&#x21BB;</span>
    </div>

    <nut-infinite-loading
      v-model="infinityValue"
      :has-more="hasMore"
      @load-more="loadMore"
    >
      <nut-pull-refresh
        v-model="refresh"
        @refresh="refreshFun"
        loosing-txt="松开刷新"
        loading-txt="刷新中..."
        :complete-duration="1000"
      >
        <!-- 设备列表 -->
        <div class="device-list">
          <div
            v-for="item in devices"
            :key="item.id"
            class="device-item"
            :class="{
              'status-healthy': item.status === 0,
              'status-offline': item.status === 1,
              'status-warning': item.status === 2
            }"
            @click="goToDetail(item.id)"
          >
            <div class="device-info">
              <p>{{ item.name }}</p>
              <p>产品 {{ item.product }}</p>
            </div>

            <div class="device-actions">
              <div class="device-status">
                <span class="status-dot"></span>
                <span class="status-text">{{ statusText(item.status) }}</span>
              </div>

              <label class="toggle-switch">
                <input type="checkbox" v-model="item.switch" @change="toggleSwitch(item)" />
                <span class="slider"></span>
              </label>
            </div>
          </div>

          <!-- 空列表提示 -->
          <div v-if="devices.length === 0" class="empty-list-message">
            <p>暂无设备数据</p>
            <p>请点击刷新按钮或联系管理员添加设备</p>
          </div>
        </div>
      </nut-pull-refresh>
    </nut-infinite-loading>

    <HyTabBar />
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import HyTabBar from "./../components/Hytabbar.vue";
import { getDeviceList } from "@/api/device";

const router = useRouter();
const devices = ref([]);
const page = ref(1);
const limit = ref(10);
const total = ref(0);
const hasMore = ref(true);
const infinityValue = ref(false);
const refresh = ref(false);

const fetchDevices = async (reset = false) => {
  try {
    const res = await getDeviceList(page.value, limit.value);

    if (res.data.code !== 0) return;

    const list = res.data.data.list || [];
    total.value = res.data.data.total;

    if (reset) {
      devices.value = list;
    } else {
      devices.value = [...devices.value, ...list];
    }

    hasMore.value = devices.value.length < total.value;
  } catch (err) {
    console.error("获取设备列表失败", err);
    hasMore.value = false;
  } finally {
    infinityValue.value = false;
    refresh.value = false;
  }
};


const refreshFun = () => {
  page.value = 1;
  fetchDevices(true);
};

const loadMore = () => {
  page.value++;
  fetchDevices();
};

const goToDetail = (id) => {
  router.push("/detail/" + id);
};

const statusText = (status) => {
  switch (status) {
    case 0: return "健康";
    case 1: return "离线";
    case 2: return "预警";
    default: return "未知";
  }
};

const toggleSwitch = (item) => {
  item.switch = !item.switch;
  console.log("设备开关状态:", item.name, item.switch);
  // TODO: 调用后端接口更新开关状态
};

onMounted(() => {
  fetchDevices(true);
});

</script>

<style scoped>
/* 农业监控主题样式 */
.container {
  background-color: var(--background-color);
  min-height: 100vh;
}

.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 50px;
  background: linear-gradient(135deg, var(--primary-dark), var(--primary-color));
  border-bottom: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  font-weight: bold;
  font-size: 18px;
  color: var(--text-primary);
  box-shadow: 0 2px 8px var(--shadow-color);
}

.header .title {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
}

.header .refresh-icon {
  position: absolute;
  right: 15px;
  font-size: 22px;
  cursor: pointer;
  color: var(--text-primary);
  transition: all 0.3s ease;
}

.header .refresh-icon:hover {
  color: var(--accent-color);
  transform: rotate(180deg);
}

.device-list {
  padding: 60px 10px 80px 10px;
  background-color: var(--background-color);
}

.device-item {
  background-color: var(--surface-color);
  border-radius: 12px;
  padding: 16px;
  margin-bottom: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 8px var(--shadow-color);
  border: 1px solid var(--border-color);
  transition: all 0.3s ease;
}

.device-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px var(--shadow-color);
}

.device-info {
  flex-grow: 1;
  margin-right: 16px;
}

.device-info p:first-child {
  font-size: 16px;
  font-weight: bold;
  margin-bottom: 6px;
  color: var(--text-primary);
}

.device-info p:last-child {
  font-size: 14px;
  color: var(--text-secondary);
}

.device-actions {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  min-width: 90px;
}

.device-status {
  display: flex;
  align-items: center;
  margin-bottom: 8px;
  height: 24px;
}

.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  margin-right: 8px;
  box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.1);
}

.status-healthy .status-dot {
  background: linear-gradient(135deg, #22c55e, #4ade80);
  box-shadow: 0 0 10px rgba(34, 197, 94, 0.3);
}

.status-offline .status-dot {
  background: linear-gradient(135deg, #6b7280, #9ca3af);
  box-shadow: 0 0 10px rgba(107, 114, 128, 0.3);
}

.status-warning .status-dot {
  background: linear-gradient(135deg, #f59e0b, #fbbf24);
  box-shadow: 0 0 10px rgba(245, 158, 11, 0.3);
}

.status-fault .status-dot {
  background: linear-gradient(135deg, #ef4444, #f87171);
  box-shadow: 0 0 10px rgba(239, 68, 68, 0.3);
}

.status-critical .status-dot {
  background: linear-gradient(135deg, #dc2626, #ef4444);
  box-shadow: 0 0 10px rgba(220, 38, 38, 0.3);
}

.status-text {
  font-size: 14px;
  min-width: 35px;
  text-align: right;
  font-weight: 600;
}

.status-healthy .status-text {
  color: #22c55e;
}

.status-offline .status-text {
  color: #9ca3af;
}

.status-warning .status-text {
  color: #f59e0b;
}

.status-fault .status-text {
  color: #ef4444;
}

.status-critical .status-text {
  color: #dc2626;
}

.toggle-switch {
  position: relative;
  display: inline-block;
  width: 48px;
  height: 26px;
}

.toggle-switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, var(--border-color), var(--surface-color));
  transition: 0.3s;
  border-radius: 26px;
  border: 2px solid var(--border-color);
}

.slider:before {
  position: absolute;
  content: "";
  height: 20px;
  width: 20px;
  left: 3px;
  bottom: 3px;
  background: linear-gradient(135deg, #ffffff, #f8fafc);
  transition: 0.3s;
  border-radius: 50%;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

input:checked + .slider {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
  border-color: var(--primary-color);
  box-shadow: 0 0 10px var(--shadow-color);
}

input:checked + .slider:before {
  transform: translateX(20px);
}

.empty-list-message {
  text-align: center;
  padding: 60px 20px;
  background-color: var(--surface-color);
  border-radius: 16px;
  margin: 20px;
  border: 1px solid var(--border-color);
}

.empty-list-message p:first-child {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 12px;
  color: var(--text-primary);
}

.empty-list-message p:last-child {
  color: var(--text-secondary);
  font-size: 14px;
  line-height: 1.6;
}

.empty-list-message::before {
  content: "📱";
  display: block;
  font-size: 48px;
  margin-bottom: 16px;
}

/* 加载和刷新状态 */
.nut-infinite-loading,
.nut-pull-refresh {
  background-color: var(--background-color) !important;
}

/* 设备点击效果 */
.device-item:active {
  transform: scale(0.98);
}

/* 响应式设计 */
@media (max-width: 768px) {
  .device-list {
    padding: 60px 8px 70px 8px;
  }
  
  .device-item {
    padding: 14px;
    margin-bottom: 10px;
  }
  
  .header {
    font-size: 16px;
  }
  
  .device-info p:first-child {
    font-size: 15px;
  }
  
  .device-info p:last-child {
    font-size: 13px;
  }
}
</style>

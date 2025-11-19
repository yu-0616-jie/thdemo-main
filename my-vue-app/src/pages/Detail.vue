<template>
  <div class="container">
    <nut-navbar title="传感器详情" left-show @click-back="onClick"></nut-navbar>

    <div v-if="device" class="device-detail">
      <h2>传感器：{{ device.name }}</h2>
      <p>类型：{{ device.product }}</p>
      <p>状态：{{ statusText(device.status) }}</p>
      <p>采集状态：{{ device.switch ? "运行中" : "停止" }}</p>
      <p>继电器：{{ device.relay ? "开启" : "关闭" }}</p>
      <p>数据输出：{{ device.out_j9 ? "正常" : "异常" }}</p>
      <p>安装时间：{{ device.created_at }}</p>
      <p>最后更新：{{ device.updated_at }}</p>
    </div>

    <div v-else class="loading">
      加载中...
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRouter, useRoute } from "vue-router";
import { getDeviceById } from "@/api/device";

const router = useRouter();
const route = useRoute();
const device = ref(null);

const onClick = () => {
  router.push("/");
};

const statusText = (status) => {
  switch (status) {
    case 0: return "健康";
    case 1: return "离线";
    case 2: return "预警";
    default: return "未知";
  }
};

const fetchDevice = async () => {
  const id = route.params.id;
  try {
    const res = await getDeviceById(id);
    if (res.data.code === 0) {
      device.value = res.data.data;
    } else {
      console.error("获取设备详情失败:", res.data.msg);
    }
  } catch (err) {
    console.error("请求设备详情出错:", err);
  }
};

onMounted(() => {
  fetchDevice();
});
</script>

<style scoped>
.container {
  padding: 60px 15px 15px 15px; /* 顶部导航高度留白 */
  background-color: var(--background-color);
  min-height: 100vh;
}

.device-detail {
  background-color: var(--surface-color);
  border-radius: 12px;
  padding: 20px;
  margin-top: 16px;
  box-shadow: 0 4px 6px var(--shadow-color);
  border: 1px solid var(--border-color);
}

.device-detail h2 {
  margin-bottom: 16px;
  font-size: 22px;
  font-weight: bold;
  color: var(--text-primary);
  text-align: center;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.device-detail p {
  margin-bottom: 12px;
  font-size: 16px;
  color: var(--text-primary);
  padding: 8px 0;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
}

.device-detail p:last-child {
  border-bottom: none;
}

.device-detail p::before {
  content: attr(data-label);
  font-weight: 600;
  color: var(--primary-light);
}

.device-detail p:nth-child(1)::before { content: "传感器名称"; }
.device-detail p:nth-child(2)::before { content: "传感器类型"; }
.device-detail p:nth-child(3)::before { content: "运行状态"; }
.device-detail p:nth-child(4)::before { content: "采集状态"; }
.device-detail p:nth-child(5)::before { content: "继电器控制"; }
.device-detail p:nth-child(6)::before { content: "数据输出"; }
.device-detail p:nth-child(7)::before { content: "安装时间"; }
.device-detail p:nth-child(8)::before { content: "最后更新"; }

.loading {
  text-align: center;
  margin-top: 50px;
  color: var(--text-secondary);
  font-size: 16px;
}

.loading::before {
  content: "⏳";
  display: block;
  font-size: 32px;
  margin-bottom: 12px;
}
</style>

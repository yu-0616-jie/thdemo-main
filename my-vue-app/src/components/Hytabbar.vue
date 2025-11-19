<template>
  <nut-tabbar
    v-model="active"
    @tab-switch="tabSwitch"
    bottom
    safe-area-inset-bottom
    placeholder
  >
    <nut-tabbar-item
      v-for="(item, index) in List"
      :key="index"
      :tab-title="item.title"
    >
      <template #icon>
        <component :is="item.icon" />
      </template>
    </nut-tabbar-item>
  </nut-tabbar>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { Home, My } from "@nutui/icons-vue";

const router = useRouter();
const active = ref(0);

// console.log("this.$router:", this.$router);

const List = [
  { title: "监控中心", icon: Home },
  { title: "农场管理", icon: My },
];

const tabSwitch = (item, index) => {
  console.log("item", item);
  console.log("切换到：", item.title, "索引：", index);
  if (index === 0) {
    router.push("/");
  } else if (index === 1) {
    router.push("/my");
  }
};
</script>

<style scoped>
/* 深蓝色主题的 TabBar 样式 */
.nut-tabbar {
  background: linear-gradient(135deg, var(--surface-color), var(--background-color)) !important;
  border-top: 1px solid var(--border-color) !important;
  box-shadow: 0 -4px 8px var(--shadow-color) !important;
  backdrop-filter: blur(10px);
}

.nut-tabbar-item {
  color: var(--text-secondary) !important;
  transition: all 0.3s ease;
  border-radius: 8px;
  margin: 4px;
  padding: 8px;
}

.nut-tabbar-item:hover {
  background-color: rgba(30, 64, 175, 0.1) !important;
  transform: translateY(-2px);
}

.nut-tabbar-item.nut-tabbar-item--active {
  color: var(--primary-light) !important;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light)) !important;
  border-radius: 12px !important;
  box-shadow: 0 4px 12px var(--shadow-color) !important;
  transform: translateY(-2px);
}

.nut-tabbar-item.nut-tabbar-item--active * {
  color: var(--text-primary) !important;
}

/* 图标样式 */
.nut-tabbar-item svg {
  transition: all 0.3s ease;
}

.nut-tabbar-item:hover svg {
  transform: scale(1.1);
}

.nut-tabbar-item.nut-tabbar-item--active svg {
  transform: scale(1.1);
}

/* 标题文字样式 */
.nut-tabbar-item .tab-title {
  font-weight: 600;
  font-size: 12px;
  margin-top: 4px;
}

/* 底部安全区域 */
.nut-tabbar[bottom] {
  padding-bottom: env(safe-area-inset-bottom);
}

/* 自定义图标容器 */
.nut-tabbar-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 24px;
  height: 24px;
  background: linear-gradient(135deg, var(--primary-light), var(--accent-color));
  border-radius: 6px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.nut-tabbar-item.nut-tabbar-item--active::before {
  opacity: 0.1;
}

/* 激活状态指示器 */
.nut-tabbar-item.nut-tabbar-item--active::after {
  content: '';
  position: absolute;
  top: -2px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: 4px;
  background: var(--accent-color);
  border-radius: 50%;
  box-shadow: 0 0 6px var(--accent-color);
}

/* 响应式设计 */
@media (max-width: 768px) {
  .nut-tabbar-item {
    padding: 6px;
    margin: 2px;
  }
  
  .nut-tabbar-item .tab-title {
    font-size: 11px;
  }
}
</style>

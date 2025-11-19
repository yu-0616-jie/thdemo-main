<template>
  <nut-config-provider :theme-vars="themeVars">
    <div :class="themeClass">
      <RouterView />
    </div>
  </nut-config-provider>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";

const theme = ref("dark");
const themeClass = computed(() =>
  theme.value === "dark" ? "dark-theme" : "light-theme"
);

// 农业生态主题变量配置
const themeVars = computed(() => ({
  // 主色调
  primaryColor: '#22c55e',
  primaryColorEnd: '#4ade80',
  primaryColorStart: '#16a34a',
  
  // 文本颜色
  titleColor: '#1e293b',
  textColor: '#1e293b',
  textColor2: '#64748b',
  textColor3: '#94a3b8',
  
  // 背景色
  background: '#ffffff',
  background2: '#f8fafc',
  background3: '#e2e8f0',
  
  // 边框色
  borderColor: '#e2e8f0',
  dividerColor: '#e2e8f0',
  
  // 阴影色
  boxShadow: '0 4px 6px rgba(22, 163, 74, 0.1)',
  
  // 按钮颜色
  buttonPrimaryBackgroundColor: '#22c55e',
  buttonPrimaryBorderColor: '#22c55e',
  buttonPrimaryTextColor: '#ffffff',
  buttonPrimaryBackgroundColorEnd: '#4ade80',
  buttonPrimaryBackgroundColorStart: '#16a34a',
  
  // 输入框颜色
  inputBackgroundColor: '#ffffff',
  inputTextColor: '#1e293b',
  inputPlaceholderColor: '#94a3b8',
  inputBorderColor: '#e2e8f0',
  
  // TabBar颜色
  tabbarActiveColor: '#22c55e',
  tabbarInactiveColor: '#94a3b8',
  tabbarBackgroundColor: '#ffffff',
  
  // 导航栏颜色
  navbarBackgroundColor: 'linear-gradient(135deg, #16a34a, #22c55e)',
  navbarTitleColor: '#ffffff',
  
  // 加载指示器
  loadingIconColor: '#22c55e',
  
  // 消息提示
  primaryColor6: '#4ade80',
  primaryColor8: '#22c55e',
  primaryColor9: '#16a34a',
}));

// 页面加载时自动应用农业生态主题
onMounted(() => {
  // 确保农业生态主题被应用
  console.log('农业生态主题已应用');
});
</script>

<style scoped>
/* 绿色农业生态主题类 */
.dark-theme {
  --primary-color: #22c55e;
  --primary-light: #4ade80;
  --primary-dark: #16a34a;
  --secondary-color: #166534;
  --accent-color: #f59e0b;
  --background-color: #ffffff;
  --surface-color: #f8fafc;
  --text-primary: #1e293b;
  --text-secondary: #64748b;
  --border-color: #e2e8f0;
  --shadow-color: rgba(34, 197, 94, 0.1);
  --hover-color: #22c55e;
  
  background: var(--background-color);
  color: var(--text-primary);
  min-height: 100vh;
}

.light-theme {
  --primary-color: #22c55e;
  --primary-light: #4ade80;
  --primary-dark: #16a34a;
  --secondary-color: #166534;
  --accent-color: #f59e0b;
  --background-color: #ffffff;
  --surface-color: #f8fafc;
  --text-primary: #1e293b;
  --text-secondary: #64748b;
  --border-color: #e2e8f0;
  --shadow-color: rgba(34, 197, 94, 0.1);
  --hover-color: #22c55e;
  
  background: var(--background-color);
  color: var(--text-primary);
  min-height: 100vh;
}

/* 确保全局样式生效 */
:global(body) {
  background-color: var(--background-color) !important;
  color: var(--text-primary) !important;
}

/* NutUI 组件深蓝色主题覆盖 */
:global(.nut-cell) {
  background-color: var(--surface-color) !important;
  color: var(--text-primary) !important;
  border: 1px solid var(--border-color) !important;
}

:global(.nut-button) {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light)) !important;
  border-color: var(--primary-color) !important;
  color: var(--text-primary) !important;
}

:global(.nut-button:hover) {
  background: linear-gradient(135deg, var(--primary-dark), var(--primary-color)) !important;
}

:global(.nut-input),
:global(.nut-textarea) {
  background-color: var(--surface-color) !important;
  color: var(--text-primary) !important;
  border: 1px solid var(--border-color) !important;
}

:global(.nut-input input),
:global(.nut-textarea textarea) {
  color: var(--text-primary) !important;
}

:global(.nut-input input::placeholder),
:global(.nut-textarea textarea::placeholder) {
  color: var(--text-secondary) !important;
}
</style>

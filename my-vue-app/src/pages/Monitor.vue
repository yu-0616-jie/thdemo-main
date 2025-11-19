<template>
  <div class="monitor-page">
    <nut-navbar title="设备监控" left-show @click-back="onClick"></nut-navbar>
    
    <DeviceMonitor />

    <HyTabBar />
  </div>
</template>

<script setup>
import { useRouter } from "vue-router";
import DeviceMonitor from "@/components/DeviceMonitor.vue";
import HyTabBar from "@/components/Hytabbar.vue";

const router = useRouter();

const onClick = () => {
  router.push("/");
};
</script>

<style scoped>
.monitor-page {
  min-height: 100vh;
  background-color: var(--background-color);
}
</style>
<template>
  <div class="container">
    <div class="top-container">
      <nut-space direction="vertical" fill align="center">
        <nut-avatar size="large"> 欢迎 </nut-avatar>
        <p>请登录</p>
      </nut-space>
    </div>
    <nut-row>
      <!-- 用户名 -->
      <nut-col :span="24">
        <nut-input v-model="username" placeholder="请输入您的用户名" />
      </nut-col>

      <!-- 密码 -->
      <nut-col :span="24">
        <nut-input
          v-model="password"
          placeholder="请输入您的密码"
          type="password"
          clearable
        />
      </nut-col>

      <!-- 操作按钮 -->
      <nut-col :span="24">
        <nut-space direction="vertical" fill>
          <nut-button type="primary" @click="doLogin" class="btn">
            登录
          </nut-button>
          <nut-button type="default" @click="goRegister" class="btn">
            注册
          </nut-button>
        </nut-space>
      </nut-col>
    </nut-row>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { showNotify } from "@nutui/nutui";
import { login as apiLogin } from "@/api/auth";

const router = useRouter();
const username = ref("");
const password = ref("");

// 登录逻辑
const doLogin = async () => {
  if (!username.value || !password.value) {
    return showNotify.warn("用户名或密码不能为空");
  }

  try {
    const res = await apiLogin({
      username: username.value,
      password: password.value,
    });
    console.log("res:", res);
    if (res.data.code === 0 && res.data.data) {
      // 登录成功，保存 token
      const { access_token, refresh_token } = res.data.data;
      localStorage.setItem("token", access_token);
      localStorage.setItem("refreshToken", refresh_token);
      showNotify.success("登录成功");
      router.push("/"); // 跳转首页
    } else {
      showNotify.error("登录失败");
    }
  } catch (err) {
    console.error(err);
    showNotify.error("登录异常，请稍后重试");
  }
};

// 跳转注册页
const goRegister = () => router.push("/register");
</script>

<style scoped>
.container {
  padding: 16px;
  background-color: var(--background-color);
  min-height: 100vh;
}

.top-container {
  padding: 24px 16px;
  margin: 20px 0 40px 0;
  display: flex;
  align-items: center;
  flex-direction: column;
  background: linear-gradient(135deg, var(--primary-dark), var(--primary-color));
  border-radius: 16px;
  box-shadow: 0 6px 20px var(--shadow-color);
}

.top-container p {
  font-size: 18px;
  color: var(--text-primary);
  margin: 12px 0 0 0;
  font-weight: 500;
}

.btn {
  width: 100% !important;
  margin-top: 16px;
  border-radius: 12px;
  font-weight: 600;
  transition: all 0.3s ease;
  border: 2px solid var(--primary-color);
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
  color: var(--text-primary);
  box-shadow: 0 4px 8px var(--shadow-color);
}

.btn:hover {
  background: linear-gradient(135deg, var(--primary-dark), var(--primary-color));
  transform: translateY(-2px);
  box-shadow: 0 6px 12px var(--shadow-color);
}

/* 输入框样式增强 */
.nut-input {
  border-radius: 12px;
  overflow: hidden;
  background-color: var(--surface-color);
  border: 2px solid var(--border-color);
  transition: all 0.3s ease;
  margin-bottom: 16px;
}

.nut-input:hover {
  border-color: var(--primary-light);
  box-shadow: 0 0 0 3px rgba(30, 64, 175, 0.1);
}

.nut-input:focus-within {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(30, 64, 175, 0.2);
}

/* 头像样式 */
.nut-avatar {
  background: linear-gradient(135deg, var(--primary-light), var(--accent-color));
  box-shadow: 0 4px 12px var(--shadow-color);
  border: 3px solid var(--text-primary);
}

/* 空状态和加载状态 */
.empty-state,
.loading-state {
  text-align: center;
  padding: 40px 20px;
  color: var(--text-secondary);
}

.empty-state::before {
  content: "📱";
  display: block;
  font-size: 48px;
  margin-bottom: 16px;
}
</style>

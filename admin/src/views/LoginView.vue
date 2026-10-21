<template>
  <div class="login-page">
    <div class="bg-aurora" aria-hidden="true" />
    <div class="bg-grid" aria-hidden="true" />
    <div class="login-card">
      <div class="brand">
        <div class="brand-logo-wrap">
          <img class="brand-logo" src="/fox-logo.png" alt="狐灵商学" width="72" height="72" />
        </div>
        <h1>狐灵商学</h1>
        <p class="sub">管理后台</p>
      </div>
      <el-form class="form" @submit.prevent="onSubmit">
        <el-form-item>
          <el-input
            v-model="username"
            size="large"
            placeholder="账号"
            :prefix-icon="User"
            clearable
          />
        </el-form-item>
        <el-form-item>
          <el-input
            v-model="password"
            type="password"
            size="large"
            placeholder="密码"
            show-password
            :prefix-icon="Lock"
            @keyup.enter="onSubmit"
          />
        </el-form-item>
        <el-button
          type="primary"
          size="large"
          class="submit"
          :loading="loading"
          native-type="submit"
        >
          登 录
        </el-button>
      </el-form>
      <p class="hint">默认账号 <code>admin</code> · 密码 <code>admin123</code></p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { User, Lock } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import { useAuthStore } from '@/stores/auth'
import { adminLogin } from '@/api/http'

const router = useRouter()
const route = useRoute()
const auth = useAuthStore()

const username = ref('admin')
const password = ref('admin123')
const loading = ref(false)

async function onSubmit() {
  if (!username.value.trim() || !password.value) {
    ElMessage.warning('请输入账号和密码')
    return
  }
  loading.value = true
  try {
    const { token } = await adminLogin(username.value.trim(), password.value)
    auth.setToken(token)
    ElMessage.success('登录成功')
    const redir = route.query.redirect
    if (typeof redir === 'string' && redir.startsWith('/')) {
      await router.replace(redir)
    } else {
      await router.replace({ name: 'dashboard' })
    }
  } catch (e: unknown) {
    const msg =
      e && typeof e === 'object' && 'message' in e
        ? String((e as { message: string }).message)
        : '登录失败'
    ElMessage.error(msg)
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  padding: 2rem clamp(1rem, 7vw, 6rem);
  background:
    radial-gradient(circle at 16% 18%, rgba(37, 99, 235, 0.15), transparent 24rem),
    radial-gradient(circle at 82% 22%, rgba(20, 184, 166, 0.12), transparent 22rem),
    radial-gradient(circle at 50% 92%, rgba(251, 191, 36, 0.1), transparent 28rem),
    linear-gradient(145deg, #f8fafc 0%, #eef6ff 48%, #f7fbf7 100%);
}

.bg-aurora {
  position: absolute;
  inset: -12%;
  background:
    radial-gradient(ellipse 18% 20% at 24% 28%, rgba(37, 99, 235, 0.13), transparent 68%),
    radial-gradient(ellipse 16% 18% at 74% 30%, rgba(14, 165, 233, 0.1), transparent 70%),
    radial-gradient(ellipse 20% 16% at 66% 76%, rgba(34, 197, 94, 0.09), transparent 72%);
  filter: blur(2px);
  pointer-events: none;
}

.bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(circle, rgba(37, 99, 235, 0.13) 1px, transparent 1.5px),
    linear-gradient(rgba(148, 163, 184, 0.11) 1px, transparent 1px),
    linear-gradient(90deg, rgba(148, 163, 184, 0.11) 1px, transparent 1px);
  background-position:
    18px 18px,
    0 0,
    0 0;
  background-size:
    42px 42px,
    84px 84px,
    84px 84px;
  mask-image: radial-gradient(ellipse 76% 70% at 50% 48%, black 20%, transparent 78%);
  opacity: 0.65;
  pointer-events: none;
}

@keyframes drift {
  0% {
    transform: translate(0, 0) rotate(0deg);
  }
  100% {
    transform: translate(3%, 2%) rotate(2deg);
  }
}

.login-card {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 430px;
  padding: 2.5rem 2.25rem 1.75rem;
  border-radius: 28px;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.94), rgba(255, 255, 255, 0.86));
  backdrop-filter: blur(22px) saturate(1.06);
  border: 1px solid rgba(255, 255, 255, 0.9);
  box-shadow:
    0 26px 80px rgba(15, 23, 42, 0.13),
    0 1px 0 rgba(255, 255, 255, 0.9) inset;
}

.brand {
  text-align: center;
  margin-bottom: 2rem;
}

.brand-logo-wrap {
  width: 72px;
  height: 72px;
  margin: 0 auto 1rem;
  border-radius: 50%;
  padding: 3px;
  background: linear-gradient(135deg, #dbeafe, #dcfce7);
  box-shadow: 0 14px 32px rgba(15, 23, 42, 0.12);
}

@keyframes pulse {
  0%,
  100% {
    box-shadow: 0 0 0 0 rgba(37, 99, 235, 0.18);
  }
  50% {
    box-shadow: 0 0 0 8px rgba(37, 99, 235, 0.04);
  }
}

.brand-logo {
  display: block;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  background: #fff;
}

.brand h1 {
  margin: 0;
  font-size: 1.625rem;
  font-weight: 700;
  color: var(--admin-text);
  letter-spacing: 0.08em;
}

.sub {
  margin: 0.35rem 0 0;
  font-size: 0.875rem;
  color: var(--admin-text-muted);
}

.form :deep(.el-input__wrapper) {
  background: #f8fafc;
  box-shadow: 0 0 0 1px var(--admin-border) inset;
  min-height: 46px;
}

.form :deep(.el-input__inner) {
  color: var(--admin-text);
}

.submit {
  width: 100%;
  margin-top: 0.5rem;
  font-weight: 600;
  letter-spacing: 0.2em;
  border: none;
  background: linear-gradient(90deg, #2563eb, #1d4ed8);
  box-shadow: 0 14px 26px rgba(37, 99, 235, 0.18);
}

.hint {
  margin: 1.35rem 0 0;
  text-align: center;
  font-size: 13px;
  color: var(--admin-text-muted);
}

.hint code {
  color: var(--admin-primary-deep);
  background: var(--admin-primary-soft);
  padding: 2px 6px;
  border-radius: 6px;
}

@media (max-width: 720px) {
  .login-page {
    justify-content: center;
    padding: 1.25rem;
  }

  .login-card {
    max-width: 100%;
    padding: 2rem 1.5rem 1.5rem;
  }
}
</style>

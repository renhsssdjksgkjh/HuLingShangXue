<template>
  <div class="layout-root">
  <el-container class="layout">
    <el-aside
      :width="asideCollapsed ? '0px' : '220px'"
      :class="['aside', { 'aside--no-transition': asideNoTransition }]"
    >
      <div class="aside-inner">
        <div class="aside-head">
          <img class="aside-logo" src="/fox-logo.png" alt="狐灵商学" width="36" height="36" />
          <div class="aside-brand-text">
            <span class="aside-title">狐灵商学</span>
            <span class="aside-badge">Admin</span>
          </div>
        </div>
        <el-menu
          :default-active="active"
          router
          background-color="transparent"
          text-color="#475569"
          active-text-color="#1d4ed8"
        >
          <el-menu-item index="/dashboard">
            <el-icon><DataAnalysis /></el-icon>
            <span>概览</span>
          </el-menu-item>
          <el-menu-item index="/users">
            <el-icon><User /></el-icon>
            <span>用户信息</span>
          </el-menu-item>
          <el-menu-item index="/videos">
            <el-icon><VideoPlay /></el-icon>
            <span>视频列表</span>
          </el-menu-item>
          <el-menu-item index="/notices">
            <el-icon><Bell /></el-icon>
            <span>群公告管理</span>
          </el-menu-item>
          <el-menu-item index="/password">
            <el-icon><Key /></el-icon>
            <span>修改密码</span>
          </el-menu-item>
        </el-menu>
        <div class="aside-foot">
          <el-button type="danger" plain size="small" @click="logout">退出登录</el-button>
        </div>
      </div>
    </el-aside>
    <el-main class="main">
      <div class="tags-bar" role="tablist" aria-label="页面标签">
        <button
          v-for="tab in tabsStore.tabs"
          :key="tab.fullPath"
          type="button"
          class="tag-item"
          :class="{ active: isTabActive(tab.fullPath) }"
          role="tab"
          :aria-selected="isTabActive(tab.fullPath)"
          @click="goTab(tab.fullPath)"
        >
          <span class="tag-text">{{ tab.title }}</span>
          <span
            v-if="tab.closable"
            class="tag-close"
            aria-label="关闭"
            @click.stop="tabsStore.removeTab(tab.fullPath)"
          >
            <el-icon :size="14"><Close /></el-icon>
          </span>
        </button>
      </div>
      <router-view v-slot="{ Component }">
        <transition name="fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </el-main>
  </el-container>
  <button
    type="button"
    class="aside-toggle"
    :class="{ 'aside-toggle--no-transition': asideNoTransition }"
    :style="toggleStyle"
    :aria-expanded="!asideCollapsed"
    :aria-label="asideCollapsed ? '展开侧栏' : '收起侧栏'"
    @click="toggleAside"
  >
    <el-icon :size="18">
      <Expand v-if="asideCollapsed" />
      <Fold v-else />
    </el-icon>
  </button>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { DataAnalysis, User, VideoPlay, Bell, Key, Close, Fold, Expand } from '@element-plus/icons-vue'
import { ElMessageBox } from 'element-plus'
import { useAuthStore } from '@/stores/auth'
import { useTabsStore } from '@/stores/tabs'

const route = useRoute()
const router = useRouter()
const auth = useAuthStore()
const tabsStore = useTabsStore()

const active = computed(() => route.path)

const asideCollapsed = ref(false)
/** 为 true 时侧栏宽度变化无过渡（用于展开时立刻弹出） */
const asideNoTransition = ref(false)

/** 与侧栏右缘对齐；收起后固定在视口左缘，避免被 width:0 裁切 */
const toggleStyle = computed(() => {
  if (asideCollapsed.value) {
    return { left: '0px', transform: 'translateY(-50%)' }
  }
  return { left: '220px', transform: 'translate(-100%, -50%)' }
})

function toggleAside() {
  if (asideCollapsed.value) {
    asideNoTransition.value = true
    asideCollapsed.value = false
    void nextTick(() => {
      requestAnimationFrame(() => {
        asideNoTransition.value = false
      })
    })
  } else {
    asideCollapsed.value = true
  }
}

function isTabActive(fullPath: string) {
  return route.fullPath === fullPath || route.path === fullPath
}

function goTab(fullPath: string) {
  if (route.fullPath !== fullPath) router.push(fullPath)
}

async function logout() {
  try {
    await ElMessageBox.confirm('确定退出登录？', '提示', {
      type: 'warning',
      confirmButtonText: '退出',
      cancelButtonText: '取消',
    })
    auth.clear()
    router.replace({ name: 'login' })
  } catch {
    /* cancel */
  }
}
</script>

<style scoped>
.layout-root {
  position: relative;
  height: 100vh;
  width: 100%;
}

.layout {
  height: 100vh;
  background:
    radial-gradient(circle at 18% 8%, rgba(37, 99, 235, 0.08), transparent 24rem),
    linear-gradient(145deg, var(--admin-bg) 0%, var(--admin-bg-soft) 100%);
}

.aside {
  position: relative;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  flex-shrink: 0;
  background: rgba(255, 255, 255, 0.92);
  border-right: 1px solid var(--admin-border);
  box-shadow: 10px 0 34px rgba(15, 23, 42, 0.06);
  backdrop-filter: blur(18px);
  transition: width 1.5s ease;
}

.aside--no-transition {
  transition: none !important;
}

/** 固定 220px 排版，父级变窄时裁切，文字不因父宽换行 */
.aside-inner {
  box-sizing: border-box;
  width: 220px;
  min-width: 220px;
  flex: 1;
  min-height: 0;
  align-self: stretch;
  display: flex;
  flex-direction: column;
}

.aside-toggle {
  position: fixed;
  top: 50%;
  z-index: 2000;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 48px;
  padding: 0;
  border: 1px solid var(--admin-border);
  border-left: none;
  border-radius: 0 10px 10px 0;
  background: rgba(255, 255, 255, 0.96);
  color: var(--admin-primary);
  cursor: pointer;
  box-shadow: 8px 8px 24px rgba(15, 23, 42, 0.08);
  transition:
    left 1.5s ease,
    transform 1.5s ease,
    background-color 0.2s ease,
    color 0.2s ease,
    box-shadow 0.2s ease;
}

.aside-toggle:hover {
  color: var(--admin-primary-deep);
  background: var(--admin-primary-soft);
  box-shadow: 10px 10px 28px rgba(15, 23, 42, 0.1);
}

.aside-toggle:focus-visible {
  outline: 2px solid rgba(37, 99, 235, 0.45);
  outline-offset: 2px;
}

.aside-toggle:active {
  background: #dbeafe;
}

.aside-toggle--no-transition {
  transition: none !important;
}

.aside-toggle .el-icon {
  transition: transform 0.2s ease;
}

.aside-head {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding: 1.25rem 1rem;
  border-bottom: 1px solid var(--admin-border-soft);
}

.aside-logo {
  flex-shrink: 0;
  width: 36px;
  height: 36px;
  border-radius: 10px;
  object-fit: cover;
  background: #fff;
  box-shadow: 0 8px 20px rgba(15, 23, 42, 0.08);
}

.aside-brand-text {
  min-width: 0;
}

.aside-title {
  display: block;
  font-weight: 700;
  font-size: 0.925rem;
  color: var(--admin-text);
  letter-spacing: 0.06em;
  white-space: nowrap;
}

.aside-badge {
  display: inline-block;
  margin-top: 0.35rem;
  font-size: 9px;
  padding: 2px 8px;
  border-radius: 999px;
  background: var(--admin-primary-soft);
  color: var(--admin-primary-deep);
  white-space: nowrap;
}

.aside-inner :deep(.el-menu) {
  border: none;
  flex: 1;
  padding-top: 0.75rem;
}

.aside-inner :deep(.el-menu-item) {
  height: 44px;
  margin: 4px 10px;
  border-radius: 12px;
  white-space: nowrap;
  transition:
    background-color 0.2s ease,
    color 0.2s ease;
}

.aside-inner :deep(.el-menu-item:hover) {
  background: #f8fafc !important;
  color: var(--admin-text) !important;
}

.aside-inner :deep(.el-menu-item.is-active) {
  background: var(--admin-primary-soft) !important;
  font-weight: 600;
  box-shadow: inset 3px 0 0 var(--admin-primary);
}

.aside-foot {
  padding: 1rem;
  border-top: 1px solid var(--admin-border-soft);
}

.aside-foot :deep(.el-button) {
  white-space: nowrap;
}

.main {
  padding: 0 1.75rem 1.75rem;
  overflow: auto;
}

.tags-bar {
  display: flex;
  flex-wrap: nowrap;
  gap: 8px;
  margin-left: -1.75rem;
  margin-right: -1.75rem;
  margin-bottom: 4px;
  padding: 14px 1.75rem 12px;
  overflow-x: auto;
  background: rgba(255, 255, 255, 0.78);
  border-bottom: 1px solid var(--admin-border-soft);
  backdrop-filter: blur(16px);
}

.tag-item {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  max-width: 200px;
  padding: 7px 12px;
  border: 1px solid var(--admin-border-soft);
  border-radius: 999px;
  background: #fff;
  color: var(--admin-text-muted);
  font-size: 13px;
  cursor: pointer;
  font-family: inherit;
  line-height: 1.2;
  box-shadow: var(--admin-shadow-sm);
  transition:
    background-color 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease,
    box-shadow 0.2s ease;
}

.tag-item:hover {
  background: #f8fafc;
  color: var(--admin-text);
  border-color: #cbd5e1;
}

.tag-item.active {
  background: var(--admin-primary-soft);
  color: var(--admin-primary-deep);
  border-color: #bfdbfe;
  font-weight: 600;
  box-shadow: 0 8px 18px rgba(37, 99, 235, 0.08);
}

.tag-text {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.tag-close {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin-left: 2px;
  padding: 2px;
  border-radius: 999px;
  color: #94a3b8;
}

.tag-close:hover {
  color: var(--admin-text);
  background: rgba(37, 99, 235, 0.1);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.15s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>

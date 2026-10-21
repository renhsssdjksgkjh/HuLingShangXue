<template>
  <router-view />
</template>

<script setup lang="ts"></script>

<style>
:root {
  color-scheme: light;
  font-family:
    Inter, "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;
  color: #0f172a;
  background: #f8fafc;
  --admin-bg: #f8fafc;
  --admin-bg-soft: #f1f5f9;
  --admin-surface: #ffffff;
  --admin-surface-muted: #f8fafc;
  --admin-border: #e2e8f0;
  --admin-border-soft: #eef2f7;
  --admin-text: #0f172a;
  --admin-text-muted: #64748b;
  --admin-primary: #2563eb;
  --admin-primary-deep: #1d4ed8;
  --admin-primary-soft: #eff6ff;
  --admin-success-soft: #ecfdf5;
  --admin-danger-soft: #fef2f2;
  --admin-radius: 14px;
  --admin-shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.04);
  --admin-shadow-md: 0 14px 34px rgba(15, 23, 42, 0.08);
  --el-font-size-extra-large: 22px;
  --el-font-size-large: 18px;
  --el-font-size-medium: 16px;
  --el-font-size-base: 15px;
  --el-font-size-small: 14px;
  --el-font-size-extra-small: 13px;
  --el-color-primary: #2563eb;
  --el-color-primary-light-3: #60a5fa;
  --el-color-primary-light-5: #93c5fd;
  --el-color-primary-light-7: #bfdbfe;
  --el-color-primary-light-8: #dbeafe;
  --el-color-primary-light-9: #eff6ff;
  --el-color-primary-dark-2: #1d4ed8;
  --el-border-radius-base: 10px;
  --el-border-radius-small: 8px;
  --el-border-color: #e2e8f0;
  --el-border-color-light: #e5edf6;
  --el-border-color-lighter: #eef2f7;
  --el-fill-color-blank: #ffffff;
  --el-fill-color-light: #f8fafc;
  --el-fill-color-lighter: #f8fafc;
  --el-text-color-primary: #0f172a;
  --el-text-color-regular: #334155;
  --el-text-color-secondary: #64748b;
}

html,
body,
#app {
  margin: 0;
  height: 100%;
}

html {
  font-size: 16px;
}

body {
  min-width: 320px;
  background:
    radial-gradient(circle at top left, rgba(37, 99, 235, 0.08), transparent 34rem),
    linear-gradient(180deg, #f8fafc 0%, #f1f5f9 100%);
  color: var(--admin-text);
  font-size: 15px;
  line-height: 1.6;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

* {
  box-sizing: border-box;
}

button,
input,
textarea,
select {
  font: inherit;
}

a {
  color: var(--admin-primary);
}

.el-card {
  border: 1px solid var(--admin-border-soft);
  border-radius: var(--admin-radius);
  box-shadow: var(--admin-shadow-sm);
}

.el-card.is-hover-shadow:hover {
  box-shadow: var(--admin-shadow-md);
}

.el-card__header {
  padding: 18px 20px;
  border-bottom: 1px solid var(--admin-border-soft);
}

.el-card__body {
  padding: 20px;
}

.el-table {
  overflow: hidden;
  border-radius: var(--admin-radius);
  color: var(--admin-text);
  font-size: 14px;
  --el-table-header-bg-color: #f8fafc;
  --el-table-header-text-color: #334155;
  --el-table-row-hover-bg-color: #f8fafc;
  --el-table-border-color: #e5edf6;
}

.el-table th.el-table__cell {
  font-weight: 600;
}

.el-table .el-table__cell {
  padding: 16px 0;
}

.el-input__wrapper,
.el-textarea__inner,
.el-select__wrapper {
  border-radius: 10px;
  box-shadow: 0 0 0 1px var(--admin-border) inset;
  transition:
    box-shadow 0.2s ease,
    background-color 0.2s ease;
}

.el-input__wrapper:hover,
.el-textarea__inner:hover,
.el-select__wrapper:hover {
  box-shadow: 0 0 0 1px #cbd5e1 inset;
}

.el-input__wrapper.is-focus,
.el-textarea__inner:focus,
.el-select__wrapper.is-focused {
  box-shadow: 0 0 0 1px var(--admin-primary) inset, 0 0 0 3px rgba(37, 99, 235, 0.12);
}

.el-button {
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  transition:
    background-color 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease,
    box-shadow 0.2s ease;
}

.el-button--primary {
  box-shadow: 0 8px 18px rgba(37, 99, 235, 0.16);
}

.el-input__inner,
.el-textarea__inner,
.el-select__placeholder,
.el-select__selected-item {
  font-size: 14px;
}

.el-form-item__label,
.el-form-item__content {
  font-size: 14px;
}

.el-tag {
  font-size: 14px;
}

.el-button--primary.is-link,
.el-button--success.is-link,
.el-button--danger.is-link {
  box-shadow: none;
}

.el-dialog,
.el-drawer {
  border-radius: 18px;
}

.el-dialog {
  overflow: hidden;
  box-shadow: 0 24px 60px rgba(15, 23, 42, 0.18);
}

.el-dialog__header,
.el-drawer__header {
  margin: 0;
  padding: 18px 20px;
  border-bottom: 1px solid var(--admin-border-soft);
  color: var(--admin-text);
}

.el-dialog__body,
.el-drawer__body {
  padding: 20px;
}

.el-dialog__footer {
  padding: 14px 20px 18px;
  border-top: 1px solid var(--admin-border-soft);
}

.el-pagination.is-background .el-pager li,
.el-pagination.is-background .btn-prev,
.el-pagination.is-background .btn-next {
  border-radius: 9px;
  background: #fff;
  border: 1px solid var(--admin-border);
}

.el-pagination.is-background .el-pager li.is-active {
  border-color: var(--admin-primary);
  background: var(--admin-primary);
}
</style>

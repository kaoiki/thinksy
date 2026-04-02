<script setup lang="ts">
import { ref } from 'vue'

const mobileOpen = ref(false)
const activeKey = ref('home')

const navItems = [
  { key: 'home', label: 'Home', icon: 'i-heroicons-home' },
  { key: 'thinkers', label: 'Thinkers', icon: 'i-heroicons-user-group' },
  { key: 'library', label: 'Library', icon: 'i-heroicons-book-open' },
  { key: 'reflections', label: 'Reflections', icon: 'i-heroicons-light-bulb' },
  { key: 'growth', label: 'Growth', icon: 'i-heroicons-chart-bar' }
]

function onSelect(key: string) {
  activeKey.value = key
  mobileOpen.value = false
}

function toggleMobileMenu() {
  mobileOpen.value = !mobileOpen.value
}
</script>

<template>
  <header class="fixed top-0 w-full z-50 glass-nav">
    <div class="max-w-7xl mx-auto px-4 md:px-8 py-4 flex items-center justify-between">
      <!-- 左侧 -->
      <div class="flex items-center gap-3">
        <!-- 手机端按钮 -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center rounded-lg p-1"
          @click="toggleMobileMenu"
        >
          <UIcon
            :name="mobileOpen ? 'i-heroicons-x-mark' : 'i-heroicons-bars-3'"
            class="text-[24px] text-primary"
          />
        </button>

        <!-- Logo -->
        <div class="text-xl font-bold text-primary tracking-tight">
          Thinksy
        </div>
      </div>

      <!-- 桌面端导航 -->
      <nav class="hidden md:flex items-center gap-10 text-sm font-semibold">
        <button
          v-for="item in navItems"
          :key="item.key"
          type="button"
          class="flex items-center gap-2 pb-1 transition-all duration-200"
          :class="
            activeKey === item.key
              ? 'text-primary border-b-2 border-primary'
              : 'text-slate-500 hover:text-primary'
          "
          @click="onSelect(item.key)"
        >
          <UIcon :name="item.icon" class="text-[18px]" />
          <span>{{ item.label }}</span>
        </button>
      </nav>

      <!-- 右侧用户 -->
      <div class="flex items-center">
        <UIcon
          name="i-heroicons-user-circle"
          class="text-primary text-[28px]"
        />
      </div>
    </div>
  </header>

  <!-- 手机端遮罩 -->
  <transition
    enter-active-class="transition-opacity duration-300"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition-opacity duration-300"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <div
      v-if="mobileOpen"
      class="fixed inset-0 z-40 bg-black/20 md:hidden"
      @click="mobileOpen = false"
    />
  </transition>

  <!-- 手机端侧边菜单 -->
  <transition
    enter-active-class="transition-transform duration-300 ease-out"
    enter-from-class="-translate-x-full"
    enter-to-class="translate-x-0"
    leave-active-class="transition-transform duration-300 ease-in"
    leave-from-class="translate-x-0"
    leave-to-class="-translate-x-full"
  >
    <aside
      v-if="mobileOpen"
      class="fixed top-0 left-0 z-50 h-screen w-[82vw] max-w-[320px] bg-surface shadow-2xl md:hidden"
    >
      <div class="h-full px-5 py-5 flex flex-col">
        <!-- 顶部 -->
        <div class="flex items-center justify-between mb-6">
          <div class="text-lg font-bold text-primary tracking-tight">
            Thinksy
          </div>

          <button
            type="button"
            class="inline-flex items-center justify-center rounded-lg p-1"
            @click="mobileOpen = false"
          >
            <UIcon
              name="i-heroicons-x-mark"
              class="text-[24px] text-primary"
            />
          </button>
        </div>

        <!-- 当前页 -->
        <div class="mb-5 rounded-2xl bg-surface-container-low px-4 py-3">
          <p class="text-[11px] uppercase tracking-[0.18em] text-on-surface-variant mb-1">
            Current
          </p>
          <div class="flex items-center gap-2 text-primary font-semibold">
            <UIcon
              :name="navItems.find(item => item.key === activeKey)?.icon || 'i-heroicons-home'"
              class="text-[18px]"
            />
            <span>{{ navItems.find(item => item.key === activeKey)?.label || 'Home' }}</span>
          </div>
        </div>

        <!-- 菜单 -->
        <div class="flex flex-col gap-2">
          <button
            v-for="item in navItems"
            :key="item.key"
            type="button"
            class="w-full flex items-center gap-3 rounded-2xl px-4 py-3 text-left transition-all duration-200"
            :class="
              activeKey === item.key
                ? 'bg-primary-container text-primary'
                : 'text-on-surface hover:bg-surface-container-low'
            "
            @click="onSelect(item.key)"
          >
            <UIcon :name="item.icon" class="text-[20px]" />
            <span class="font-medium">{{ item.label }}</span>
          </button>
        </div>

        <!-- 底部 -->
        <div class="mt-auto pt-6">
          <div class="rounded-2xl bg-surface-container-low px-4 py-4 flex items-center gap-3">
            <UIcon
              name="i-heroicons-user-circle"
              class="text-primary text-[26px]"
            />
            <div>
              <p class="text-sm font-semibold text-on-background">Account</p>
              <p class="text-xs text-on-surface-variant">Profile & preferences</p>
            </div>
          </div>
        </div>
      </div>
    </aside>
  </transition>
</template>
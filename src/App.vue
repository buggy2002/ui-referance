<script setup>
import { computed, onMounted, ref, watch } from 'vue'

import ButtonSt1 from './components/ButtonSt1.vue'
import ButtonSt2 from './components/ButtonSt2.vue'
import Toggle from './components/Toggle.vue'

const menuGroups = [
  {
    title: 'Button',
    items: [
      { id: 'button-st1', label: 'button st1' },
      { id: 'button-st2', label: 'button st2' },
    ],
  },
]

const activeItem = ref('button-st1')
const isDarkTheme = ref(false)

const activeConfig = computed(() => {
  if (activeItem.value === 'button-st2') {
    return {
      eyebrow: 'Button',
      title: 'button st2',
      component: ButtonSt2,
    }
  }

  return {
    eyebrow: 'Button',
    title: 'button st1',
    component: ButtonSt1,
  }
})

const applyTheme = (isDark) => {
  document.documentElement.dataset.theme = isDark ? 'dark' : 'light'
  localStorage.setItem('theme-preference', isDark ? 'dark' : 'light')
}

onMounted(() => {
  const savedTheme = localStorage.getItem('theme-preference')

  if (savedTheme === 'dark' || savedTheme === 'light') {
    isDarkTheme.value = savedTheme === 'dark'
    applyTheme(isDarkTheme.value)
    return
  }

  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
  isDarkTheme.value = prefersDark
  applyTheme(prefersDark)
})

watch(isDarkTheme, (value) => {
  applyTheme(value)
})
</script>

<template>
  <main class="app-layout">
    <aside class="sidebar">
      <div class="sidebar-header">
        <div>
          <p class="eyebrow">UI Library</p>
          <h1>Components</h1>
        </div>

        <Toggle
          v-model="isDarkTheme"
          class="theme-toggle"
          on-label="D"
          off-label="L"
          aria-label="Toggle theme"
        />
      </div>

      <nav class="menu">
        <div v-for="group in menuGroups" :key="group.title" class="menu-group">
          <p class="menu-title">{{ group.title }}</p>
          <button
            v-for="item in group.items"
            :key="item.id"
            type="button"
            class="menu-item"
            :class="{ 'is-active': item.id === activeItem }"
            @click="activeItem = item.id"
          >
            {{ item.label }}
          </button>
        </div>
      </nav>
    </aside>

    <section class="component-section">
      <header class="section-header">
        <p class="eyebrow">{{ activeConfig.eyebrow }}</p>
        <h1>{{ activeConfig.title }}</h1>
      </header>

      <component :is="activeConfig.component" />
    </section>
  </main>
</template>

<style scoped>
.app-layout {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 260px minmax(0, 1fr);
  gap: 24px;
  padding: 24px;
}

.sidebar {
  padding: 24px 18px;
  border-radius: 28px;
  background: var(--sidebar-bg);
  box-shadow: var(--panel-shadow);
}

.sidebar-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 24px;
}

.sidebar-header h1 {
  margin: 0;
  font-size: 28px;
  color: var(--app-text);
}

.theme-toggle {
  flex-shrink: 0;
  margin-left: auto;
}

.menu {
  display: grid;
  gap: 20px;
}

.menu-group {
  display: grid;
  gap: 10px;
}

.menu-title {
  margin: 0;
  font-size: 16px;
  font-weight: 700;
  color: var(--app-text-soft);
}

.menu-item {
  text-align: left;
  border: 0;
  padding: 12px 14px;
  border-radius: 16px;
  color: var(--app-text);
  background: var(--menu-bg);
  cursor: pointer;
  box-shadow: var(--menu-shadow);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.menu-item:hover {
  transform: translateY(-1px);
}

.menu-item.is-active {
  box-shadow: var(--menu-shadow-active);
}

.component-section {
  padding: 28px;
  border-radius: 28px;
  background: var(--panel-bg);
  box-shadow: var(--panel-shadow);
}

.section-header {
  margin-bottom: 24px;
}

.eyebrow {
  margin: 0 0 8px;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--app-text-muted);
}

.section-header h1 {
  margin: 0;
  font-size: 30px;
  color: var(--app-text);
}

@media (max-width: 820px) {
  .app-layout {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .component-section {
    padding: 22px 18px;
  }
}
</style>

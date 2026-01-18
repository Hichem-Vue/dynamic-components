<script setup>
import { computed, ref } from 'vue'
import Home from './components/HomeTab.vue'
import About from './components/AboutTab.vue'
import Contact from './components/ContactTab.vue'

const tabs = [
  { id: 'home', label: 'Home', component: Home },
  { id: 'about', label: 'About', component: About },
  { id: 'contact', label: 'Contact', component: Contact },
]

const activeTab = ref('home')

const currentComponent = computed(() => {
  const tab = tabs.find((t) => t.id === activeTab.value)
  return tab.component
})

const selectTab = (tab) => {
  activeTab.value = tab.id
}

function backHome() {
  activeTab.value = 'home'
}
</script>

<template>
  <div class="app-container">
    <h1>Dynamic Components</h1>

    <div class="tabs-wrapper">
      <div class="tabs-header">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          @click="selectTab(tab)"
          :class="['tab-button', { active: activeTab === tab.id }]"
        >
          {{ tab.label }}
        </button>
      </div>

      <div class="tabs-content">
        <KeepAlive>
          <component :is="currentComponent" @backHome="backHome" />
        </KeepAlive>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 2rem;
  font-size: 2rem;
}

.tabs-wrapper {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.tabs-header {
  display: flex;
  background: #f5f5f5;
  border-bottom: 2px solid #e0e0e0;
  gap: 0;
}

.tab-button {
  flex: 1;
  padding: 1rem 1.5rem;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 500;
  color: #666;
  transition: all 0.3s ease;
  border-bottom: 3px solid transparent;
}

.tab-button:hover {
  background: #e8e8e8;
  color: #2c3e50;
}

.tab-button.active {
  color: #42b983;
  border-bottom-color: #42b983;
  background: #fff;
}

.tabs-content {
  padding: 2rem;
  min-height: 200px;
  background: #fff;
}
</style>

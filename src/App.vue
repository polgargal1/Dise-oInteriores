<script setup>
import TopBar from './components/TopBar.vue'
import Sidebar from './components/Sidebar.vue'
import Scene3D from './components/Scene3D.vue'
import { ref } from 'vue'

const sceneRef = ref(null)

const handleClearAll = () => {
  if (sceneRef.value) {
    sceneRef.value.clearAll()
  }
}

const handleResetCamera = () => {
  if (sceneRef.value) {
    sceneRef.value.resetCamera()
  }
}
</script>

<template>
  <div class="app-container">
    <TopBar 
      @clear="handleClearAll" 
      @reset="handleResetCamera"
    />
    <div class="main-content">
      <Sidebar />
      <div class="scene-wrapper">
        <Scene3D ref="sceneRef" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  width: 100vw;
}

.main-content {
  display: flex;
  flex: 1;
  overflow: hidden;
}

.scene-wrapper {
  flex: 1;
  position: relative;
  background: radial-gradient(circle at center, #1e293b 0%, #0f172a 100%);
}
</style>

<script setup>
import { Trash2, RotateCcw, Layout } from 'lucide-vue-next'

defineEmits(['clear', 'reset'])
</script>

<template>
  <header class="top-bar glass-panel">
    <div class="logo">
      <Layout class="icon-accent" :size="24" />
      <div class="title-group">
        <h1>Diseñador de Interiores 3D</h1>
        <p>Crea y personaliza tu espacio ideal</p>
      </div>
    </div>
    
    <div class="actions">
      <button class="btn-reset" @click="$emit('reset')">
        <RotateCcw :size="18" />
        Reiniciar Cámara
      </button>
      <button class="btn-danger" @click="$emit('clear')">
        <Trash2 :size="18" />
        Limpiar Todo
      </button>
    </div>
  </header>
</template>

<style scoped>
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 24px;
  z-index: 100;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon-accent {
  color: var(--accent);
}

.title-group h1 {
  font-size: 18px;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.title-group p {
  font-size: 12px;
  color: var(--text-secondary);
}

.actions {
  display: flex;
  gap: 12px;
}

.btn-reset {
  background: transparent;
  color: var(--text-secondary);
  border: 1px solid var(--glass-border);
}

.btn-reset:hover {
  background: var(--glass);
  color: var(--text-primary);
}
</style>

<script setup>
import { 
  Sofa, 
  Lamp, 
  Table as TableIcon, 
  Bed, 
  Archive,
  Monitor,
  MousePointer2,
  Info
} from 'lucide-vue-next'

const furnitureItems = [
  { id: 'rata/street_rat_4k.gltf', name: 'Rata de Calle', icon: MousePointer2, color: '#FFFFF' },
  { id: 'gnomo/garden_gnome_4k.gltf', name: 'Gnomo de Jardin', icon: MousePointer2, color: '#FFFFF' },
  { id: 'sillaruedas/wheelchair_01_4k.gltf', name: 'Silla de Ruedas', icon: MousePointer2, color: '#FFFFF' },
]

const onDragStart = (event, item) => {
  event.dataTransfer.setData('furniture-type', item.id)
  event.dataTransfer.effectAllowed = 'move'
  
}
</script>

<template>
  <aside class="sidebar glass-panel">
    <div class="sidebar-header">
      <h2>Muebles</h2>
      <p>Arrastra los elementos a la habitación</p>
    </div>

    <div class="furniture-list">
      <div 
        v-for="item in furnitureItems" 
        :key="item.id"
        class="furniture-item"
        draggable="true"
        @dragstart="onDragStart($event, item)"
      >
        <div class="item-icon" :style="{ backgroundColor: item.color + '20', color: item.color }">
          <component :is="item.icon" :size="24" />
        </div>
        <div class="item-info">
          <span class="item-name">{{ item.name }}</span>
          <span class="item-hint">Arrastrar para añadir</span>
        </div>
      </div>
    </div>

    <div class="controls-info">
      <h3>
        <Info :size="16" />
        Controles
      </h3>
      <ul>
        <li><MousePointer2 :size="14" /> <strong>Click + Arrastrar:</strong> Mover muebles</li>
        <li><strong>R:</strong> Rotar mueble seleccionado (90°)</li>
        <li><strong>Supr:</strong> Eliminar mueble</li>
        <li><strong>Doble Click:</strong> Seleccionar</li>
      </ul>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 280px;
  display: flex;
  flex-direction: column;
  padding: 24px;
  gap: 24px;
  z-index: 90;
}

.sidebar-header h2 {
  font-size: 20px;
  margin-bottom: 4px;
}

.sidebar-header p {
  font-size: 13px;
  color: var(--text-secondary);
}

.furniture-list {
  display: grid;
  gap: 12px;
}

.furniture-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 12px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--glass-border);
  cursor: grab;
  transition: all 0.2s ease;
}

.furniture-item:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: var(--accent);
  transform: translateX(4px);
}

.furniture-item:active {
  cursor: grabbing;
}

.item-icon {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.item-info {
  display: flex;
  flex-direction: column;
}

.item-name {
  font-weight: 600;
  font-size: 14px;
}

.item-hint {
  font-size: 11px;
  color: var(--text-secondary);
}

.controls-info {
  margin-top: auto;
  padding-top: 24px;
  border-top: 1px solid var(--glass-border);
}

.controls-info h3 {
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  color: var(--accent);
}

.controls-info ul {
  list-style: none;
  display: grid;
  gap: 8px;
}

.controls-info li {
  font-size: 12px;
  color: var(--text-secondary);
  display: flex;
  align-items: center;
  gap: 6px;
}

.controls-info li strong {
  color: var(--text-primary);
}
</style>

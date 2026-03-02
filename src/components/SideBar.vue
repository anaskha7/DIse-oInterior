<script setup>
import { Armchair, BedDouble, Lamp, FolderOpen, Sofa } from 'lucide-vue-next';


const catalog = [
  { id: 'chair', name: 'Silla', type: 'chair', color: '#eab308', icon: Armchair, model: '/models/mid_century_lounge_chair_4k.gltf/mid_century_lounge_chair_4k.gltf', scale: 2 },
  { id: 'table', name: 'Mesa', type: 'table', color: '#94a3b8', icon: FolderOpen, model: '/models/round_wooden_table_01_4k.gltf/round_wooden_table_01_4k.gltf', scale: 2 },
  { id: 'sofa', name: 'Sofá', type: 'sofa', color: '#3b82f6', icon: Sofa, model: '/models/sofa_03_4k.gltf/sofa_03_4k.gltf', scale: 2 },
  { id: 'lamp', name: 'Lámpara', type: 'lamp', color: '#ef4444', icon: Lamp, model: '/models/street_lamp_01_4k.gltf/street_lamp_01_4k.gltf', scale: 2 },
  { id: 'bed', name: 'Cama', type: 'bed', color: '#10b981', icon: BedDouble, model: '/models/GothicBed_01_4k.gltf/GothicBed_01_4k.gltf', scale: 4 },
];

const onDragStart = (event, item) => {
  event.dataTransfer.effectAllowed = 'copy';
  event.dataTransfer.setData('application/json', JSON.stringify(item));
  event.target.style.opacity = '0.5';
};

const onDragEnd = (event) => {
  event.target.style.opacity = '1';
};
</script>

<template>
  <aside class="sidebar">
    <div class="sidebar-header">
      <h2>Catálogo</h2>
      <p>Arrastra los muebles</p>
    </div>

    <div class="catalog-grid">
      <div
        v-for="item in catalog"
        :key="item.id"
        class="catalog-item"
        draggable="true"
        @dragstart="(e) => onDragStart(e, item)"
        @dragend="onDragEnd"
      >
        <div class="item-preview" :style="{ backgroundColor: item.color + '20' }">
          <component :is="item.icon" :style="{ color: item.color }" class="item-icon" />
        </div>
        <span class="item-name">{{ item.name }}</span>
      </div>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 280px;
  background-color: var(--color-bg-sidebar);
  border-right: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  z-index: 40;
  height: 100%;
}

.sidebar-header {
  padding: 1.5rem;
  border-bottom: 1px solid var(--color-border);
}

.sidebar-header h2 {
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--color-text-main);
  margin-bottom: 0.25rem;
}

.sidebar-header p {
  font-size: 0.875rem;
  color: var(--color-text-muted);
}

.catalog-grid {
  padding: 1.5rem;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  overflow-y: auto;
}

.catalog-item {
  background-color: white;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 0.75rem;
  cursor: grab;
  transition: var(--transition);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
}

.catalog-item:hover {
  border-color: var(--color-primary);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.catalog-item:active {
  cursor: grabbing;
}

.item-preview {
  width: 100%;
  aspect-ratio: 1;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
}

.item-icon {
  width: 2rem;
  height: 2rem;
}

.item-name {
  font-size: 0.75rem;
  font-weight: 500;
  color: var(--color-text-main);
  text-align: center;
}
</style>

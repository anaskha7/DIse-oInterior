<script setup>
import { Trash2, Box } from 'lucide-vue-next';

defineEmits(['clear', 'wallColor', 'floorColor']);
</script>

<template>
  <header class="bar">
    <div class="logo">
      <Box class="icon" />
      <h1>Interior<span>Design</span></h1>
    </div>
    
    <div class="actions">
      <label>
        Paredes:
        <input type="color" value="#ffffff" @input="$emit('wallColor', $event)" class="picker" />
      </label>
      
      <label>
        Suelo:
        <input type="color" value="#d4c5a9" @input="$emit('floorColor', $event)" class="picker" />
      </label>
      
      <button @click="$emit('clear')">
        <Trash2 />
        Limpiar
      </button>
    </div>
  </header>
</template>

<style scoped>
.bar {
  height: 64px;
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 1.5rem;
  z-index: 50;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.icon {
  width: 1.5rem;
  height: 1.5rem;
  background: var(--color-text-main);
  padding: 0.4rem;
  border-radius: 8px;
  color: white;
}

h1 {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0;
}

h1 span {
  font-weight: 300;
  opacity: 0.8;
}

.actions {
  display: flex;
  gap: 1rem;
  align-items: center;
}

label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.875rem;
  background: white;
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
}

.picker {
  width: 24px;
  height: 24px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  background: white;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  cursor: pointer;
  font-size: 0.875rem;
  transition: 0.2s;
}

button:hover {
  background: #f1f5f9;
}
</style>

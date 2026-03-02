<script setup>
import { ref } from 'vue';
import TopBar from './components/TopBar.vue';
import SideBar from './components/SideBar.vue';
import ThreeScene from './components/ThreeScene.vue';
import { RotateCw } from 'lucide-vue-next';

const escena = ref(null);
const haySeleccion = ref(false);

const llamar = (metodo, ...args) => escena.value?.[metodo]?.(...args);
const confirmarLimpiar = () => confirm('¿Borrar todo?') && llamar('limpiarTodo');
</script>

<template>
  <div class="app">
    <TopBar 
      @clear="confirmarLimpiar" 
      @wallColor="e => llamar('cambiarColorParedes', e)" 
      @floorColor="e => llamar('cambiarColorSuelo', e)" 
    />
    <div class="body">
      <SideBar />
      <main class="scene">
        <ThreeScene ref="escena" @selection="haySeleccion = !!$event" />
        
        <div v-if="haySeleccion" class="controls">
          <button @click="llamar('rotarSeleccionado')">
            <RotateCw class="w-4 h-4" />
            <span>Rotar</span>
          </button>
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: var(--color-bg-main);
}

.body {
  display: flex;
  flex: 1;
  overflow: hidden;
}

.scene {
  flex: 1;
  position: relative;
  background: radial-gradient(circle, #f1f5f9, #cbd5e1);
}

.controls {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 1rem;
  background: white;
  padding: 1rem;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-lg);
  border: 1px solid var(--color-border);
  animation: slideUp 0.3s ease-out;
}

.controls button {
  display: flex;
  gap: 0.25rem;
  align-items: center;
  padding: 0.5rem;
  border-radius: var(--radius-md);
  border: none;
  cursor: pointer;
  font-size: 0.75rem;
  transition: 0.2s;
}

.controls button:hover {
  background: #f1f5f9;
  transform: translateY(-2px);
}





@keyframes slideUp {
  from {
    opacity: 0;
    transform: translate(-50%, 20px);
  }
  to {
    opacity: 1;
    transform: translate(-50%, 0);
  }
}
</style>

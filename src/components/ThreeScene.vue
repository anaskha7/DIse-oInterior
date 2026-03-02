<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const emit = defineEmits(['selection']);
const contenedor = ref(null);

let escena, camara, renderizador, controles;
let raycaster = new THREE.Raycaster();
let raton = new THREE.Vector2();
let desplazamiento = new THREE.Vector3();
let suelo = null;
let materialParedes = null;
let cargador = new GLTFLoader();
let objetos = [];
let seleccionado = null;
let arrastrando = false;

function iniciar() {
  const ancho = contenedor.value.clientWidth;
  const alto = contenedor.value.clientHeight;

  escena = new THREE.Scene();
  escena.background = new THREE.Color('#eef2f6');
  camara = new THREE.PerspectiveCamera(50, ancho / alto, 0.1, 1000);
  camara.position.set(6, 6, 6);
  renderizador = new THREE.WebGLRenderer({ antialias: true });
  renderizador.setSize(ancho, alto);
  renderizador.shadowMap.enabled = true;
  contenedor.value.appendChild(renderizador.domElement);
  controles = new OrbitControls(camara, renderizador.domElement);
  controles.enableDamping = true;

  // Luces
  escena.add(new THREE.AmbientLight(0xffffff, 0.9));
  const luzDireccional = new THREE.DirectionalLight(0xffffff, 0.6);
  luzDireccional.position.set(5, 10, 5);
  luzDireccional.castShadow = true;
  escena.add(luzDireccional);

  // Suelo
  suelo = new THREE.Mesh(
    new THREE.PlaneGeometry(20, 20),
    new THREE.MeshStandardMaterial({ color: '#d4c5a9' })
  );
  suelo.rotation.x = -Math.PI / 2;
  suelo.receiveShadow = true;
  escena.add(suelo);

  // Paredes (cubo visto desde dentro, sin techo ni suelo)
  materialParedes = new THREE.MeshStandardMaterial({ color: '#ffffff', side: THREE.BackSide });
  const materialOculto = new THREE.MeshBasicMaterial({ visible: false });
  const paredes = new THREE.Mesh(
    new THREE.BoxGeometry(20, 10, 20),
    [materialParedes, materialParedes, materialOculto, materialOculto, materialParedes, materialParedes]
  );
  paredes.position.y = 5;
  escena.add(paredes);

  // Rejilla
  const rejilla = new THREE.GridHelper(20, 20, 0xcccccc, 0xeeeeee);
  rejilla.position.y = 0.01;
  escena.add(rejilla);

  window.addEventListener('resize', alRedimensionar);
  animar();
}

function animar() {
  requestAnimationFrame(animar);
  controles.update();
  renderizador.render(escena, camara);
}

function alRedimensionar() {
  if (!contenedor.value) return;
  camara.aspect = contenedor.value.clientWidth / contenedor.value.clientHeight;
  camara.updateProjectionMatrix();
  renderizador.setSize(contenedor.value.clientWidth, contenedor.value.clientHeight);
}

function actualizarRaton(evento) {
  const rect = renderizador.domElement.getBoundingClientRect();
  raton.x = ((evento.clientX - rect.left) / rect.width) * 2 - 1;
  raton.y = -((evento.clientY - rect.top) / rect.height) * 2 + 1;
}

function obtenerRaiz(obj) {
  while (obj?.parent) {
    if (obj.userData?.isDraggable) return obj;
    obj = obj.parent;
  }
  return null;
}

function seleccionar(obj) {
  if (seleccionado?.userData?.helper) {
    escena.remove(seleccionado.userData.helper);
    seleccionado.userData.helper = null;
  }
  seleccionado = obj;
  emit('selection', seleccionado);
  if (!seleccionado) return;
  const contorno = new THREE.BoxHelper(seleccionado, 0xffff00);
  escena.add(contorno);
  seleccionado.userData.helper = contorno;
}

function alSoltar(evento) {
  evento.preventDefault();
  const datos = evento.dataTransfer.getData('application/json');
  const elemento = datos ? JSON.parse(datos) : {};
  if (!elemento.model) return;

  actualizarRaton(evento);
  raycaster.setFromCamera(raton, camara);
  const impactos = raycaster.intersectObject(suelo);
  if (!impactos.length) return;

  cargador.load(elemento.model, (gltf) => {
    const modelo = gltf.scene;
    const escala = elemento.scale || 1;
    modelo.scale.set(escala, escala, escala);
    modelo.position.copy(impactos[0].point);
    modelo.userData = { isDraggable: true, type: elemento.type };
    modelo.traverse((hijo) => {
      if (!hijo.isMesh) return;
      hijo.castShadow = true;
      hijo.receiveShadow = true;
    });
    escena.add(modelo);
    objetos.push(modelo);
    seleccionar(modelo);
  });
}

function alPulsarRaton(evento) {
  actualizarRaton(evento);
  raycaster.setFromCamera(raton, camara);
  const impactos = raycaster.intersectObjects(objetos, true);
  if (!impactos.length) return seleccionar(null);

  const raiz = obtenerRaiz(impactos[0].object);
  if (!raiz) return;

  seleccionar(raiz);
  arrastrando = true;
  controles.enabled = false;
  const impactosSuelo = raycaster.intersectObject(suelo);
  if (impactosSuelo.length) desplazamiento.subVectors(raiz.position, impactosSuelo[0].point);
}

function alMoverRaton(evento) {
  if (!arrastrando || !seleccionado) return;
  actualizarRaton(evento);
  raycaster.setFromCamera(raton, camara);
  const impactos = raycaster.intersectObject(suelo);
  if (!impactos.length) return;
  seleccionado.position.x = impactos[0].point.x + desplazamiento.x;
  seleccionado.position.z = impactos[0].point.z + desplazamiento.z;
  seleccionado.userData.helper?.update();
}

function alSoltarRaton() {
  arrastrando = false;
  controles.enabled = true;
}

function rotarSeleccionado() {
  if (!seleccionado) return;
  seleccionado.rotation.y += Math.PI / 2;
  seleccionado.userData.helper?.update();
}

function limpiarTodo() {
  objetos.forEach((obj) => escena.remove(obj));
  objetos = [];
  seleccionado = null;
  emit('selection', null);
}

function cambiarColorParedes(valor) {
  const color = valor?.target?.value ?? valor;
  materialParedes?.color.set(color);
}

function cambiarColorSuelo(valor) {
  const color = valor?.target?.value ?? valor;
  suelo.material.color.set(color);
}

defineExpose({ rotarSeleccionado, limpiarTodo, cambiarColorParedes, cambiarColorSuelo });

onMounted(iniciar);
onUnmounted(() => {
  window.removeEventListener('resize', alRedimensionar);
  renderizador.dispose();
});
</script>

<template>
  <div
    ref="contenedor"
    class="three-scene"
    @dragover.prevent
    @drop.prevent="alSoltar"
    @mousedown="alPulsarRaton"
    @mousemove="alMoverRaton"
    @mouseup="alSoltarRaton"
  ></div>
</template>

<style scoped>
.three-scene {
  width: 100%;
  height: 100%;
  cursor: crosshair;
}

.three-scene:active {
  cursor: grabbing;
}
</style>

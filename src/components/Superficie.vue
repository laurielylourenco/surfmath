<template>
  <div class="wrapper">
    <div ref="container" class="scene"></div>

    <div class="hud">
      <button @click="prev">◀︎</button>
      <span>{{ currentLabel }}</span>
      <button @click="next">▶︎</button>
      <button @click="toggleAuto">{{ auto ? 'Pausar stories' : 'Auto (stories)' }}</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const container = ref(null)
const current = ref(0)
const auto = ref(false)
let intervalId = null

let renderer, scene, camera, controls
let currentMesh = null

const labels = ['Paraboloide z = a·r²', 'Cilindro', 'Esfera']
const currentLabel = computed(() => labels[current.value])




function createParaboloidGeometry(R = 2.2, segR = 120, segH = 120, a = 0.45) {
  const positions = []
  const indices = []

  for (let i = 0; i <= segH; i++) {
    const r = (i / segH) * R
    for (let j = 0; j <= segR; j++) {
      const theta = (j / segR) * Math.PI * 2
      const x = r * Math.cos(theta)
      const z = r * Math.sin(theta)
      const y = a * r * r
      positions.push(x, y, z)
    }
  }

  for (let i = 0; i < segH; i++) {
    for (let j = 0; j < segR; j++) {
      const aIdx = i * (segR + 1) + j
      const bIdx = aIdx + segR + 1
      const cIdx = aIdx + 1
      const dIdx = bIdx + 1
      indices.push(aIdx, bIdx, cIdx)
      indices.push(cIdx, bIdx, dIdx)
    }
  }

  const geometry = new THREE.BufferGeometry()
  geometry.setIndex(indices)
  geometry.setAttribute(
    'position',
    new THREE.Float32BufferAttribute(new Float32Array(positions), 3)
  )
  geometry.computeVertexNormals()
  return geometry
}

function makeWireMesh(geometry) {
  const mat = new THREE.MeshStandardMaterial({
    wireframe: true,
    side: THREE.DoubleSide,
    roughness: 1,
  })
  return new THREE.Mesh(geometry, mat)
}

function buildMesh(idx) {
  if (idx === 0) return makeWireMesh(createParaboloidGeometry())
  if (idx === 1) return makeWireMesh(new THREE.CylinderGeometry(1.2, 1.2, 3.0, 64, 1, true))
  return makeWireMesh(new THREE.SphereGeometry(1.6, 64, 64))
}

function show(index) {
  if (currentMesh) {
    scene.remove(currentMesh)
    currentMesh.geometry.dispose()
    currentMesh.material.dispose()
    currentMesh = null
  }
  currentMesh = buildMesh(index)
  scene.add(currentMesh)
}

function next() {
  current.value = (current.value + 1) % labels.length
  show(current.value)
}
function prev() {
  current.value = (current.value - 1 + labels.length) % labels.length
  show(current.value)
}

function toggleAuto() {
  auto.value = !auto.value
  if (auto.value) {
    intervalId = setInterval(() => next(), 3500) // stories: troca a cada 3.5s
  } else {
    clearInterval(intervalId)
  }
}

onMounted(() => {
  const width = container.value.clientWidth
  const height = container.value.clientHeight

  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(width, height)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  container.value.appendChild(renderer.domElement)

  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x0a0a0a)

  camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 100)
  camera.position.set(4, 3, 6)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true

  const ambient = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambient)
  const dir = new THREE.DirectionalLight(0xffffff, 0.8)
  dir.position.set(5, 8, 4)
  scene.add(dir)

  // Helpers (opcionais)
  const grid = new THREE.GridHelper(10, 10)
  grid.material.opacity = 0.2
  grid.material.transparent = true
  scene.add(grid)
  scene.add(new THREE.AxesHelper(3))

  show(current.value)

  const onResize = () => {
    const w = container.value.clientWidth
    const h = container.value.clientHeight
    renderer.setSize(w, h)
    camera.aspect = w / h
    camera.updateProjectionMatrix()
  }
  window.addEventListener('resize', onResize)

  const tick = () => {
    controls.update()
    renderer.render(scene, camera)
    requestAnimationFrame(tick)
  }
  tick()
})

onBeforeUnmount(() => {
  if (intervalId) clearInterval(intervalId)
  controls?.dispose()
  renderer?.dispose()
})
</script>

<style>
html, body, #app { height: 100%; margin: 0; }
.wrapper { height: 100vh; width: 100%; position: relative; background: #0a0a0a; }
.scene { position: absolute; inset: 0; }
.hud {
  position: absolute; left: 50%; bottom: 16px; transform: translateX(-50%);
  display: flex; gap: 8px; align-items: center;
  background: rgba(255,255,255,0.08); padding: 8px 12px; border-radius: 12px;
  backdrop-filter: blur(4px); color: #fff; font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Arial, sans-serif;
}
.hud button {
  border: none; padding: 6px 10px; border-radius: 8px;
  background: rgba(255,255,255,0.15); color: #fff; cursor: pointer;
}
.hud button:hover { background: rgba(255,255,255,0.25); }
</style>

<script setup>
import { onMounted, onUnmounted, ref, defineExpose } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader'

const containerRef = ref(null)
let scene, camera, renderer, controls, floor, raycaster, mouse
let furnitureGroup = new THREE.Group()
let selectedObject = null
let isDragging = false
let dragPlane = null
let offset = new THREE.Vector3()
let loader = new GLTFLoader()

// Room dimensions
const ROOM_SIZE = 10
const WALL_HEIGHT = 4

onMounted(() => {
  initScene()
  animate()
  window.addEventListener('resize', onWindowResize)
  window.addEventListener('keydown', onKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('resize', onWindowResize)
  window.removeEventListener('keydown', onKeyDown)
  renderer.dispose()
})

function initScene() {
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x0f172a)
  
  camera = new THREE.PerspectiveCamera(60, containerRef.value.clientWidth / containerRef.value.clientHeight, 0.1, 1000)
  camera.position.set(12, 12, 12)
  
  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.shadowMap.enabled = true
  containerRef.value.appendChild(renderer.domElement)
  
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  
  // Lighting
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambientLight)
  
  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
  directionalLight.position.set(5, 10, 7.5)
  directionalLight.castShadow = true
  directionalLight.shadow.mapSize.width = 1024
  directionalLight.shadow.mapSize.height = 1024
  scene.add(directionalLight)
  
  // Grid helper
  const grid = new THREE.GridHelper(ROOM_SIZE, 10, 0x475569, 0x1e293b)
  grid.position.y = 0.01
  scene.add(grid)
  
  // Build Room
  createRoom()
  
  scene.add(furnitureGroup)
  
  raycaster = new THREE.Raycaster()
  mouse = new THREE.Vector2()
  
  // Drag plane for movement
  dragPlane = new THREE.Mesh(
    new THREE.PlaneGeometry(100, 100),
    new THREE.MeshBasicMaterial({ visible: false })
  )
  dragPlane.rotation.x = -Math.PI / 2
  scene.add(dragPlane)
}

function createRoom() {
  const floorGeo = new THREE.PlaneGeometry(ROOM_SIZE, ROOM_SIZE)
  const floorMat = new THREE.MeshStandardMaterial({ 
    color: 0x334155,
    roughness: 0.8,
    metalness: 0.2
  })
  floor = new THREE.Mesh(floorGeo, floorMat)
  floor.rotation.x = -Math.PI / 2
  floor.receiveShadow = true
  floor.name = 'floor'
  scene.add(floor)
  
  // Walls
  const wallMat = new THREE.MeshStandardMaterial({ color: 0x1e293b })
  
  // Back wall
  const backWall = new THREE.Mesh(new THREE.PlaneGeometry(ROOM_SIZE, WALL_HEIGHT), wallMat)
  backWall.position.set(0, WALL_HEIGHT / 2, -ROOM_SIZE / 2)
  backWall.receiveShadow = true
  scene.add(backWall)
  
  // Left wall
  const leftWall = new THREE.Mesh(new THREE.PlaneGeometry(ROOM_SIZE, WALL_HEIGHT), wallMat)
  leftWall.rotation.y = Math.PI / 2
  leftWall.position.set(-ROOM_SIZE / 2, WALL_HEIGHT / 2, 0)
  leftWall.receiveShadow = true
  scene.add(leftWall)
}

function animate() {
  requestAnimationFrame(animate)
  controls.update()
  renderer.render(scene, camera)
}

function onWindowResize() {
  camera.aspect = containerRef.value.clientWidth / containerRef.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight)
}

// Drag & Drop logic
function onDragOver(event) {
  event.preventDefault()
}

function onDrop(event) {
  event.preventDefault()
  
  const furnitureType = event.dataTransfer.getData('furniture-type')
  if (!furnitureType) return
  
  updateMousePosition(event)
  raycaster.setFromCamera(mouse, camera)
  
  const intersects = raycaster.intersectObject(floor)
  if (intersects.length > 0) {
    const point = intersects[0].point
    addFurniture(furnitureType, point)
  }
}

function updateMousePosition(event) {
  const rect = renderer.domElement.getBoundingClientRect()
  mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
}

function addFurniture(type, position) {
  // Verificamos si el tipo parece una ruta de archivo (.glb o .gltf)
  if (type.endsWith('.glb') || type.endsWith('.gltf')) {
    loader.load(`/models/${type}`, (gltf) => {
      const model = gltf.scene
      model.position.copy(position)
      
      // Ajustar altura basado en el bounding box
      const bbox = new THREE.Box3().setFromObject(model)
      const height = bbox.max.y - bbox.min.y
      model.position.y = 0 // Reset y first
      
      // Centrar el modelo en su base si es necesario
      const center = new THREE.Vector3()
      bbox.getCenter(center)
      model.position.x -= center.x - model.position.x
      model.position.z -= center.z - model.position.z
      model.position.y += (height / 2) - (center.y - model.position.y)

      model.castShadow = true
      model.receiveShadow = true
      model.userData = { type, isExternal: true }
      
      model.traverse(child => {
        if (child.isMesh) {
          child.castShadow = true
          child.receiveShadow = true
        }
      })
      
      furnitureGroup.add(model)
      selectObject(model)
    }, undefined, (error) => {
      console.error('Error cargando el modelo:', error)
    })
  } else {
    const mesh = createFurnitureMesh(type)
    mesh.position.copy(position)
    mesh.position.y = 0 // Base on floor
    
    // Adjust Y based on mesh height
    const bbox = new THREE.Box3().setFromObject(mesh)
    const height = bbox.max.y - bbox.min.y
    mesh.position.y = height / 2
    
    mesh.castShadow = true
    mesh.receiveShadow = true
    mesh.userData = { type, originalColor: mesh.material?.color?.clone() }
    
    furnitureGroup.add(mesh)
    selectObject(mesh)
  }
}

function createFurnitureMesh(type) {
  const group = new THREE.Group()
  
  switch(type) {
    // Añade aquí la lógica de construcción de tus muebles
    // case 'mi-mueble': ... break
      
    default:
      // Objeto por defecto (un cubo blanco) para pruebas
      group.add(new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.5, 0.5), new THREE.MeshStandardMaterial({ color: 0xffffff })))
  }
  
  group.traverse(child => {
    if (child.isMesh) {
      child.castShadow = true
      child.receiveShadow = true
    }
  })
  
  group.userData = { type }
  return group
}

// Selection & Interaction
function onMouseDown(event) {
  updateMousePosition(event)
  raycaster.setFromCamera(mouse, camera)
  
  const intersects = raycaster.intersectObjects(furnitureGroup.children, true)
  
  if (intersects.length > 0) {
    let target = intersects[0].object
    while (target && !furnitureGroup.children.includes(target)) {
      target = target.parent
    }
    
    if (target) {
      selectObject(target)
      controls.enabled = false
      isDragging = true
      
      const dragIntersects = raycaster.intersectObject(dragPlane)
      if (dragIntersects.length > 0) {
        offset.copy(dragIntersects[0].point).sub(selectedObject.position)
      }
    }
  } else {
    deselectObject()
  }
}

function onMouseMove(event) {
  if (isDragging && selectedObject) {
    updateMousePosition(event)
    raycaster.setFromCamera(mouse, camera)
    
    const intersects = raycaster.intersectObject(dragPlane)
    if (intersects.length > 0) {
      selectedObject.position.copy(intersects[0].point.sub(offset))
      // Clamp to room bounds
      selectedObject.position.x = Math.max(-ROOM_SIZE/2, Math.min(ROOM_SIZE/2, selectedObject.position.x))
      selectedObject.position.z = Math.max(-ROOM_SIZE/2, Math.min(ROOM_SIZE/2, selectedObject.position.z))
    }
  }
}

function onMouseUp() {
  isDragging = false
  controls.enabled = true
}

function selectObject(object) {
  deselectObject()
  selectedObject = object
  selectedObject.traverse(child => {
    if (child.isMesh && child.material.emissive) {
      child.material.emissive.setHex(0x333333)
    }
  })
}

function deselectObject() {
  if (selectedObject) {
    selectedObject.traverse(child => {
      if (child.isMesh && child.material.emissive) {
        child.material.emissive.setHex(0x000000)
      }
    })
    selectedObject = null
  }
}

function onKeyDown(event) {
  if (!selectedObject) return
  
  if (event.key.toLowerCase() === 'r') {
    selectedObject.rotation.y += Math.PI / 2
  }
  
  if (event.key === 'Delete' || event.key === 'Backspace') {
    furnitureGroup.remove(selectedObject)
    selectedObject = null
  }
}

// Exposed methods
const clearAll = () => {
  furnitureGroup.clear()
  deselectObject()
}

const resetCamera = () => {
  camera.position.set(12, 12, 12)
  controls.target.set(0, 0, 0)
}

defineExpose({ clearAll, resetCamera })
</script>

<template>
  <div 
    ref="containerRef" 
    class="scene-container"
    @dragover="onDragOver"
    @drop="onDrop"
    @mousedown="onMouseDown"
    @mousemove="onMouseMove"
    @mouseup="onMouseUp"
    @mouseleave="onMouseUp"
  >
  </div>
</template>

<style scoped>
.scene-container {
  width: 100%;
  height: 100%;
  cursor: crosshair;
}

.overlay-hint {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: var(--text-secondary);
  font-size: 14px;
  pointer-events: none;
  background: var(--glass);
  padding: 8px 16px;
  border-radius: 20px;
  border: 1px solid var(--glass-border);
}

</style>

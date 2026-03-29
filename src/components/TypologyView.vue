<template>
  <section id="typology" class="view-section absolute inset-0 flex-col md:flex-row bg-[#05080f]" :class="{active}">
    <div class="w-full md:w-2/3 h-[50vh] md:h-full relative">
      <div ref="threeContainer" class="absolute inset-0"></div>
      <div id="tooltip-3d" class="absolute opacity-0 bg-brand-panel border border-brand-cyan p-2 text-xs text-brand-cyan rounded"></div>
    </div>
    <div class="w-full md:w-1/3 glass-card m-4 md:m-6 p-6 overflow-y-auto">
      <h2 class="text-2xl font-black text-white">拓扑解构</h2>
      <div class="ux-guide"><p class="text-[11px] text-gray-400">悬停鼠标查看3D坐标数据</p></div>
      <div class="space-y-3 mb-8">
        <button @click="updateBP('wudian')" class="type-btn px-5 py-4 border border-white/10 rounded-xl bg-black/40 text-left">庑殿顶 <span class="text-[9px] text-brand-gold">特级规制</span></button>
        <button @click="updateBP('xieshan')" class="type-btn px-5 py-4 border border-white/10 rounded-xl bg-black/40 text-left">歇山顶 <span class="text-[9px] text-brand-cyan">高级规制</span></button>
        <button @click="updateBP('yingshan')" class="type-btn px-5 py-4 border border-white/10 rounded-xl bg-black/40 text-left">硬山顶 <span class="text-[9px] text-gray-400">基础规制</span></button>
      </div>
      <div class="w-full aspect-square max-w-[260px] mx-auto relative"><canvas ref="hexCanvas" width="260" height="260" class="absolute"></canvas></div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onUnmounted } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls'

const props = defineProps(['active'])
const threeContainer = ref(null)
const hexCanvas = ref(null)
let scene, camera, renderer, controls, group = null

const stats = {wudian:[100,95,100,90,95],xieshan:[80,85,80,90,85],yingshan:[40,50,20,40,40]}

const initThree = () => {
  if(!threeContainer.value || scene) return
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(40, threeContainer.value.clientWidth/threeContainer.value.clientHeight,0.1,1000)
  renderer = new THREE.WebGLRenderer({antialias:true,alpha:true})
  renderer.setSize(threeContainer.value.clientWidth,threeContainer.value.clientHeight)
  threeContainer.value.appendChild(renderer.domElement)
  controls = new OrbitControls(camera,renderer.domElement)
  controls.autoRotate = true
  camera.position.set(0,15,25)

  const animate = () => {requestAnimationFrame(animate);controls.update();renderer.render(scene,camera)}
  animate()
}

const buildModel = (type) => {
  if(group) scene.remove(group)
  group = new THREE.Group()
  const lineMat = new THREE.LineBasicMaterial({color:0xd4af37})
  const points = []
  for(let x=-7;x<=7;x++)for(let z=-5;z<=5;z++)points.push(x,0,z,x+1,0,z)
  const geo = new THREE.BufferGeometry().setFromPoints(points)
  group.add(new THREE.LineSegments(geo,lineMat))
  scene.add(group)
}

const drawHex = (val) => {
  const ctx = hexCanvas.value.getContext('2d')
  ctx.clearRect(0,0,260,260)
  ctx.beginPath()
  val.forEach((v,i)=>{
    const angle = (i*2*Math.PI/5)-Math.PI/2
    const r = 105*(v/100)
    ctx.lineTo(130+Math.cos(angle)*r,130+Math.sin(angle)*r)
  })
  ctx.closePath()
  ctx.fillStyle='rgba(8,145,178,0.2)'
  ctx.fill()
  ctx.strokeStyle='#0891b2'
  ctx.stroke()
}

const updateBP = (type) => {buildModel(type);drawHex(stats[type])}
watch(()=>props.active, (v)=>{if(v){initThree();updateBP('wudian')}})
onUnmounted(()=>{if(renderer) renderer.dispose()})
</script>
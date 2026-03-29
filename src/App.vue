<template>
  <div class="h-screen flex flex-col antialiased">
    <canvas ref="globalBgCanvas" class="fixed inset-0 -z-10 pointer-events-none opacity-40"></canvas>

    <!-- 导航栏 -->
    <header class="bg-brand-dark/60 backdrop-blur-xl z-50 flex-shrink-0 border-b border-white/5 relative">
      <div class="absolute bottom-0 left-0 w-full h-[1px] bg-gradient-to-r from-transparent via-brand-gold/40 to-transparent"></div>
      <div class="container mx-auto px-6 h-16 flex items-center justify-between">
        <div class="flex items-center space-x-4">
          <span class="text-brand-gold text-2xl font-serif font-black">⛩️ 营造密码</span>
          <span class="hidden md:inline text-[10px] text-brand-gold/60 border-l border-brand-gold/30 pl-4 ml-2 tracking-widest font-mono">新中式数字交互图志</span>
        </div>
        <nav class="flex space-x-2 overflow-x-auto py-2">
          <button @click="switchView('map')" class="nav-btn px-5 py-1.5 rounded-full text-xs font-bold transition-all" :class="currentView==='map'?'text-white bg-white/10':'text-gray-400 hover:text-white'">🗺️ 地理网格</button>
          <button @click="switchView('timeline')" class="nav-btn px-5 py-1.5 rounded-full text-xs font-bold transition-all" :class="currentView==='timeline'?'text-white bg-white/10':'text-gray-400 hover:text-white'">⏳ 时代溯源</button>
          <button @click="switchView('typology')" class="nav-btn px-5 py-1.5 rounded-full text-xs font-bold transition-all" :class="currentView==='typology'?'text-white bg-white/10':'text-gray-400 hover:text-white'">📐 拓扑解构</button>
          <button @click="switchView('ai')" class="nav-btn px-5 py-1.5 rounded-full text-xs font-bold transition-all" :class="currentView==='ai'?'text-white bg-white/10':'text-gray-400 hover:text-white'">🤖 潜空间AI</button>
          <button @click="switchView('mechanics')" class="nav-btn px-5 py-1.5 rounded-full text-xs font-bold transition-all" :class="currentView==='mechanics'?'text-white bg-white/10':'text-gray-400 hover:text-white'">⚖️ 力学演算</button>
        </nav>
      </div>
    </header>

    <!-- 模块 -->
    <main class="flex-1 relative overflow-hidden flex bg-gradient-to-br from-[#05080f] to-[#0a0f18]">
      <MapView :active="currentView==='map'" />
      <TimelineView :active="currentView==='timeline'" />
      <TypologyView :active="currentView==='typology'" />
      <AiView :active="currentView==='ai'" />
      <MechanicsView :active="currentView==='mechanics'" />
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import MapView from './components/MapView.vue'
import TimelineView from './components/TimelineView.vue'
import TypologyView from './components/TypologyView.vue'
import AiView from './components/AiView.vue'
import MechanicsView from './components/MechanicsView.vue'

const currentView = ref('map')
const globalBgCanvas = ref(null)
let bgAnim = null

const switchView = (v) => { currentView.value = v }

// 全局星尘背景
const initBg = () => {
  const canvas = globalBgCanvas.value
  const ctx = canvas.getContext('2d')
  let w = window.innerWidth, h = window.innerHeight
  canvas.width = w; canvas.height = h

  const dots = Array(80).fill().map(()=>({
    x:Math.random()*w, y:Math.random()*h, vx:(Math.random()-0.5)*0.3, vy:(Math.random()-0.5)*0.3, r:Math.random()*1.5
  }))

  const draw = () => {
    ctx.clearRect(0,0,w,h)
    ctx.fillStyle = 'rgba(212,175,55,0.3)'
    ctx.strokeStyle = 'rgba(212,175,55,0.05)'
    dots.forEach((d,i)=>{
      d.x+=d.vx; d.y+=d.vy
      if(d.x<0||d.x>w)d.vx*=-1
      if(d.y<0||d.y>h)d.vy*=-1
      ctx.beginPath(); ctx.arc(d.x,d.y,d.r,0,Math.PI*2); ctx.fill()
      for(let j=i+1;j<dots.length;j++){
        const d2=dots[j]
        if(Math.hypot(d.x-d2.x,d.y-d2.y)<100){ctx.beginPath();ctx.moveTo(d.x,d.y);ctx.lineTo(d2.x,d2.y);ctx.stroke()}
      }
    })
    bgAnim = requestAnimationFrame(draw)
  }
  draw()
  window.addEventListener('resize',()=>{w=window.innerWidth;h=window.innerHeight;canvas.width=w;canvas.height=h})
}

onMounted(initBg)
onUnmounted(()=>{cancelAnimationFrame(bgAnim)})
</script>
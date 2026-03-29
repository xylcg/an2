<template>
  <section id="ai" class="view-section absolute inset-0 p-4 md:p-8" :class="{active}">
    <div class="max-w-7xl mx-auto space-y-6">
      <div class="text-center"><h2 class="text-4xl font-black text-white">智能识别</h2><p class="text-brand-cyan text-xs">潜空间聚类算法</p></div>
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div class="glass-card p-8 relative" id="scan-container">
          <div id="upload-ui" class="text-center">
            <div class="w-20 h-20 mx-auto border border-brand-cyan rounded-full flex items-center justify-center cursor-pointer" @click="runScan">
              <span class="text-3xl">📸</span>
            </div>
            <h3 class="text-lg font-bold text-white">录入建筑影像</h3>
          </div>
          <div id="scanning-ui" class="hidden absolute inset-0 scanning">
            <div class="scanner-line"></div>
            <div class="absolute inset-0 flex flex-col items-center justify-center">
              <div class="text-brand-cyan text-xs">扫描中...</div>
              <div class="w-48 h-1 bg-white/10"><div class="h-full bg-brand-cyan" id="scan-progress"></div></div>
            </div>
          </div>
        </div>
        <div class="glass-card p-6 gradient-border-top">
          <h3 class="text-xl font-black text-white">🧠 潜空间聚类池</h3>
          <div class="ux-guide"><p class="text-[11px]">鼠标移入产生粒子排斥</p></div>
          <div class="w-full h-[200px] relative cursor-crosshair"><canvas ref="particleCanvas" class="absolute inset-0"></canvas></div>
          <div id="ai-results" class="hidden space-y-3"><h4 class="text-xl font-bold text-brand-gold">重檐庑殿顶</h4></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
const props = defineProps(['active'])
const particleCanvas = ref(null)
let particles = [], anim = null

const initParticle = () => {
  const canvas = particleCanvas.value
  const ctx = canvas.getContext('2d')
  canvas.width = canvas.parentElement.clientWidth
  canvas.height = 200
  particles = Array(150).fill().map(()=>({
    x:Math.random()*canvas.width,y:Math.random()*canvas.height,c:Math.random()>0.5?'#0891b2':'#d4af37'
  }))

  const draw = () => {
    ctx.fillStyle='rgba(7,10,16,0.3)'
    ctx.fillRect(0,0,canvas.width,canvas.height)
    particles.forEach(p=>{
      ctx.beginPath();ctx.arc(p.x,p.y,2,0,Math.PI*2);ctx.fillStyle=p.c;ctx.fill()
    })
    anim = requestAnimationFrame(draw)
  }
  draw()
}

const runScan = () => {
  document.getElementById('upload-ui').classList.add('hidden')
  document.getElementById('scanning-ui').classList.remove('hidden')
  setTimeout(()=>{
    document.getElementById('scanning-ui').classList.add('hidden')
    document.getElementById('ai-results').classList.remove('hidden')
  },2500)
}

watch(()=>props.active, (v)=>{if(v) initParticle()})
onUnmounted(()=>{cancelAnimationFrame(anim)})
</script>
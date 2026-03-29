<template>
  <section id="mechanics" class="view-section absolute inset-0 p-4 md:p-8" :class="{active}">
    <div class="max-w-7xl mx-auto space-y-6">
      <div class="text-center"><h2 class="text-4xl font-black text-white">力学演算</h2><p class="text-brand-red text-xs">物理仿真模型</p></div>
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div class="glass-card p-6 gradient-border-top">
          <h3 class="text-xl font-black text-white">🌊 动态流体干涉波</h3>
          <div class="p-4 rounded-xl bg-black/30 mb-4">
            <label class="text-xs text-brand-red font-bold">震级：<span id="quake-val">0.0</span></label>
            <input type="range" min="0" max="100" value="0" @input="updateWave" class="w-full accent-brand-red">
          </div>
          <div class="w-full h-[200px] relative cursor-crosshair"><canvas ref="waveCanvas" class="absolute inset-0"></canvas></div>
        </div>
        <div class="glass-card p-6 gradient-border-top">
          <h3 class="text-xl font-black text-white">⚡ 榫卯应力场</h3>
          <div class="w-full min-h-[220px] relative"><canvas ref="stressCanvas" class="absolute inset-0"></canvas></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onUnmounted } from 'vue'
const props = defineProps(['active'])
const waveCanvas = ref(null)
const stressCanvas = ref(null)
let intensity = 0, waveAnim = null, stressAnim = null

const updateWave = (e) => {
  intensity = e.target.value
  document.getElementById('quake-val').innerText = (intensity/10).toFixed(1)
}

const initWave = () => {
  const ctx = waveCanvas.value.getContext('2d')
  let time = 0
  const draw = () => {
    ctx.clearRect(0,0,waveCanvas.value.width,waveCanvas.value.height)
    time += 0.05
    ctx.beginPath();ctx.strokeStyle='rgba(255,255,255,0.3)'
    for(let x=0;x<waveCanvas.value.width;x++){
      const y = 100 + Math.sin(x*0.05+time)*(10+intensity)
      x===0?ctx.moveTo(x,y):ctx.lineTo(x,y)
    }
    ctx.stroke()
    waveAnim = requestAnimationFrame(draw)
  }
  draw()
}

watch(()=>props.active, (v)=>{if(v){initWave()}})
onUnmounted(()=>{cancelAnimationFrame(waveAnim);cancelAnimationFrame(stressAnim)})
</script>
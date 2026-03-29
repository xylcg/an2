<template>
  <section id="timeline" class="view-section absolute inset-0 overflow-y-auto p-4 md:p-8" :class="{active}">
    <div class="max-w-6xl mx-auto space-y-6">
      <div class="text-center"><h2 class="text-4xl font-black text-white">千年溯源</h2><p class="text-brand-cyan text-xs">历史营造算法推演</p></div>
      <div class="glass-card p-3 flex gap-3 overflow-x-auto gradient-border-top">
        <button @click="updateEvo('han')" class="evo-btn interactive-btn flex-1 min-w-[120px] py-4 text-center border border-white/5 rounded-lg hover:border-brand-gold/50">
          <div class="text-[10px] text-brand-gold/80">公元前206</div><div class="text-lg font-bold text-white">汉代</div>
        </button>
        <button @click="updateEvo('tang')" class="evo-btn interactive-btn flex-1 min-w-[120px] py-4 text-center border border-white/5 rounded-lg hover:border-brand-gold/50">
          <div class="text-[10px] text-brand-gold/80">公元618</div><div class="text-lg font-bold text-white">唐代</div>
        </button>
        <button @click="updateEvo('song')" class="evo-btn interactive-btn flex-1 min-w-[120px] py-4 text-center border border-white/5 rounded-lg hover:border-brand-gold/50">
          <div class="text-[10px] text-brand-gold/80">公元960</div><div class="text-lg font-bold text-white">宋代</div>
        </button>
        <button @click="updateEvo('ming')" class="evo-btn interactive-btn flex-1 min-w-[120px] py-4 text-center border border-white/5 rounded-lg hover:border-brand-gold/50">
          <div class="text-[10px] text-brand-gold/80">公元1368</div><div class="text-lg font-bold text-white">明代</div>
        </button>
        <button @click="updateEvo('qing')" class="evo-btn interactive-btn flex-1 min-w-[120px] py-4 text-center border border-white/5 rounded-lg hover:border-brand-gold/50">
          <div class="text-[10px] text-brand-gold/80">公元1644</div><div class="text-lg font-bold text-white">清代</div>
        </button>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-8 glass-card p-8">
          <div class="flex justify-around">
            <div class="w-36 h-36 relative"><canvas ref="ring1" width="144" height="144" class="absolute"></canvas><div class="absolute inset-0 flex flex-col items-center justify-center"><span ref="val1" class="text-3xl text-white">0</span><span class="text-[10px] text-brand-cyan">%</span></div><span class="absolute -bottom-8 text-xs text-brand-cyan">斗拱/柱高比</span></div>
            <div class="w-36 h-36 relative"><canvas ref="ring2" width="144" height="144" class="absolute"></canvas><div class="absolute inset-0 flex flex-col items-center justify-center"><span ref="val2" class="text-3xl text-white">0</span><span class="text-[10px] text-brand-red">°</span></div><span class="absolute -bottom-8 text-xs text-brand-red">屋面坡度</span></div>
            <div class="w-36 h-36 relative"><canvas ref="ring3" width="144" height="144" class="absolute"></canvas><div class="absolute inset-0 flex flex-col items-center justify-center"><span ref="val3" class="text-3xl text-white">0.0</span><span class="text-[10px] text-brand-gold">m</span></div><span class="absolute -bottom-8 text-xs text-brand-gold">出檐深度</span></div>
          </div>
        </div>
        <div class="lg:col-span-4 glass-card p-8">
          <div class="text-8xl text-white/5 absolute top-2 right-2" ref="bgChar">唐</div>
          <h3 class="text-3xl font-black text-brand-gold" ref="title">唐代</h3>
          <p class="text-xs text-gray-300 leading-loose" ref="desc"></p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch } from 'vue'
const props = defineProps(['active'])
const ring1 = ref(null), ring2 = ref(null), ring3 = ref(null)
const val1 = ref(null), val2 = ref(null), val3 = ref(null)
const title = ref(null), desc = ref(null), bgChar = ref(null)

const data = {
  han:{name:'汉代',bg:'汉',dg:40,slope:15,eave:4.0,desc:'古朴雄浑，斗拱初级'},
  tang:{name:'唐代',bg:'唐',dg:50,slope:20,eave:3.5,desc:'大唐气象，斗拱鼎盛'},
  song:{name:'宋代',bg:'宋',dg:30,slope:30,eave:2.8,desc:'比例修长，规制标准化'},
  ming:{name:'明代',bg:'明',dg:15,slope:40,eave:1.8,desc:'结构刚硬，斗拱缩小'},
  qing:{name:'清代',bg:'清',dg:10,slope:45,eave:1.2,desc:'规制程式化，装饰为主'}
}

const drawRing = (canvas, val, max, color) => {
  const ctx = canvas.value.getContext('2d')
  ctx.clearRect(0,0,144,144)
  ctx.beginPath(); ctx.arc(72,72,55,0,Math.PI*2); ctx.strokeStyle='rgba(255,255,255,0.05)'; ctx.lineWidth=6; ctx.stroke()
  ctx.beginPath(); ctx.arc(72,72,55,-Math.PI/2,-Math.PI/2 + Math.PI*2*(val/max)); ctx.strokeStyle=color; ctx.lineWidth=6; ctx.stroke()
}

const updateEvo = (key) => {
  const d = data[key]
  title.value.innerText = d.name
  bgChar.value.innerText = d.bg
  desc.value.innerText = d.desc
  val1.value.innerText = d.dg
  val2.value.innerText = d.slope
  val3.value.innerText = d.eave.toFixed(1)
  drawRing(ring1, d.dg, 60, '#0891b2')
  drawRing(ring2, d.slope, 60, '#9b2226')
  drawRing(ring3, d.eave, 5.0, '#d4af37')
}

watch(()=>props.active, (v)=>{if(v) updateEvo('tang')})
</script>
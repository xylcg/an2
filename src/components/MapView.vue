<template>
  <section id="map" class="view-section absolute inset-0 flex-col md:flex-row" :class="{active}">
    <div class="w-full md:w-[420px] glass-card m-4 md:m-6 md:mr-0 flex flex-col z-10">
      <div class="p-6 pb-2">
        <h2 class="text-3xl font-black text-brand-light mb-1">广厦万千</h2>
        <p class="text-[10px] text-brand-gold/80 font-mono tracking-widest">空间维度数据分布图谱</p>
        <div class="ux-guide">
          <strong class="text-brand-cyan text-xs">💠 探索指引</strong>
          <p class="text-[11px] text-gray-400">拖拽缩放地图，点击发光节点查看古建数据</p>
        </div>
      </div>
      <div id="map-info-placeholder" class="flex-1 flex flex-col items-center justify-center text-brand-gold/40 p-6">
        <div class="w-20 h-20 border border-dashed border-brand-gold/30 rounded-full animate-spin flex items-center justify-center">
          <span class="text-2xl">📍</span>
        </div>
        <p class="font-mono text-[10px] animate-pulse">等待节点数据连线</p>
      </div>
      <div id="map-info-panel" class="hidden flex-col p-6 pt-0 overflow-y-auto">
        <div class="mb-5 relative">
          <div class="absolute -left-6 top-1 w-1 h-10 bg-brand-red shadow-glow-red rounded-r"></div>
          <h3 id="geo-title" class="text-2xl font-black text-white font-serif"></h3>
          <div class="flex gap-2">
            <span id="geo-subtitle" class="text-[10px] bg-brand-gold text-brand-dark px-2 py-0.5 rounded"></span>
            <span id="geo-climate" class="text-[10px] border border-brand-cyan text-brand-cyan px-2 py-0.5 rounded"></span>
          </div>
        </div>
        <p id="geo-desc" class="text-xs text-gray-300 p-4 rounded-lg bg-black/40 border border-white/5"></p>
        <div class="space-y-5 p-4 rounded-lg bg-black/20 border border-white/5">
          <h4 class="text-[11px] text-gray-400 border-b border-white/10 pb-2">多维量化指标</h4>
          <div v-for="i in 4" :key="i" class="data-row">
            <div class="flex justify-between text-xs"><span></span><span :id="`stat-val-${i-1}`">0</span></div>
            <div class="data-bar-track"><div :id="`stat-bar-${i-1}`" class="data-bar-fill" style="width:0%"></div></div>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3 text-xs mt-4">
          <div class="bg-black/30 p-3 rounded-lg border border-white/5">
            <span class="text-gray-500 text-[10px] block">核心材质</span>
            <b id="geo-mat"></b>
          </div>
          <div class="bg-black/30 p-3 rounded-lg border border-white/5">
            <span class="text-gray-500 text-[10px] block">主要功能</span>
            <b id="geo-func"></b>
          </div>
        </div>
      </div>
    </div>
    <div class="w-full md:w-[calc(100%-420px)] h-[50vh] md:h-full relative">
      <div ref="mapContainer" id="echarts-map-container" class="absolute inset-0"></div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import * as echarts from 'echarts'

const props = defineProps(['active'])
const mapContainer = ref(null)
let eMap = null

const geoData = [
  {name:'北京故宫',coord:[116.397,39.908],type:'皇家宫殿',climate:'暖温带半湿润区',mat:'琉璃瓦/金丝楠木',func:'帝国政权',desc:'中国古典建筑最高等级',stats:[95,100,80,95]},
  {name:'避暑山庄',coord:[117.93,40.97],type:'皇家园林',climate:'温带季风',mat:'青砖/松木',func:'夏都',desc:'中国最大皇家园林',stats:[90,90,85,90]},
  {name:'福建土楼',coord:[117.03,24.60],type:'防御民居',climate:'亚热带季风',mat:'夯土/杉木',func:'宗族防卫',desc:'生土夯筑奇迹',stats:[85,50,100,75]},
  {name:'布达拉宫',coord:[91.11,29.65],type:'宫堡群',climate:'高原季风',mat:'花岗岩/白玛草',func:'政教中心',desc:'海拔最高建筑群',stats:[100,90,95,95]}
]

const initMap = async () => {
  if(!mapContainer.value || eMap) return
  eMap = echarts.init(mapContainer.value)
  const res = await fetch('https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json')
  const json = await res.json()
  echarts.registerMap('china', json)

  const option = {
    backgroundColor:'transparent',geo:{map:'china',roam:true,zoom:1.4,itemStyle:{areaColor:'rgba(15,23,42,0.6)',borderColor:'#0891b2'}},
    series:[{type:'effectScatter',coordinateSystem:'geo',data:geoData.map(d=>({name:d.name,value:d.coord,detail:d})),symbolSize:12,rippleEffect:{color:'#d4af37'}}]
  }
  eMap.setOption(option)
  eMap.on('click', (params)=>{if(params.data) updatePanel(params.data.detail)})
}

const updatePanel = (data) => {
  document.getElementById('map-info-placeholder').classList.add('hidden')
  document.getElementById('map-info-panel').classList.remove('hidden')
  document.getElementById('geo-title').innerText = data.name
  document.getElementById('geo-subtitle').innerText = data.type
  document.getElementById('geo-climate').innerText = data.climate
  document.getElementById('geo-desc').innerText = data.desc
  document.getElementById('geo-mat').innerText = data.mat
  document.getElementById('geo-func').innerText = data.func

  data.stats.forEach((val,i)=>{
    document.getElementById(`stat-bar-${i}`).style.width = val+'%'
    document.getElementById(`stat-val-${i}`).innerText = val
  })
}

watch(()=>props.active, (v)=>{if(v) initMap()})
onUnmounted(()=>{if(eMap) eMap.dispose()})
</script>
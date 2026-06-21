<template>
  <div class="bg-slate-800 rounded-lg p-4 border border-slate-700">
    <div class="flex items-center justify-between mb-4">
      <h3 class="text-sm font-bold text-slate-400">分子组合观察 ({{ store.selectedMolecules.length }})</h3>
      <button
        v-if="store.selectedMolecules.length > 0"
        @click="store.clearSelected()"
        class="text-xs px-2 py-1 rounded bg-slate-700 text-slate-400 hover:bg-slate-600 hover:text-slate-200 transition"
      >清空</button>
    </div>

    <div v-if="store.selectedMolecules.length === 0" class="text-slate-500 text-sm py-8 text-center">
      勾选左侧分子加入观察列表，统一查看类别分布与性质区间
    </div>

    <div v-else class="space-y-4">
      <div>
        <h4 class="text-xs font-bold text-slate-500 mb-2">类别分布</h4>
        <div class="flex flex-wrap gap-2">
          <span
            v-for="(count, category) in store.categoryDistribution"
            :key="category"
            :class="['text-xs px-2 py-1 rounded-full border', getCategoryStyle(category)]"
          >{{ category }} · {{ count }}</span>
        </div>
      </div>

      <div>
        <h4 class="text-xs font-bold text-slate-500 mb-2">性质区间</h4>
        <div class="space-y-3">
          <div v-if="store.propertyRanges">
            <div v-for="prop in propertyList" :key="prop.key" class="space-y-1">
              <div class="flex justify-between text-xs">
                <span class="text-slate-400">{{ prop.label }}</span>
                <span class="text-slate-500 font-mono">
                  min {{ formatValue(store.propertyRanges[prop.key].min, prop.key) }}
                  · avg <span class="text-cyan-400 font-bold">{{ formatValue(store.propertyRanges[prop.key].avg, prop.key) }}</span>
                  · max {{ formatValue(store.propertyRanges[prop.key].max, prop.key) }}
                </span>
              </div>
              <div class="h-2 bg-slate-900 rounded-full overflow-hidden relative">
                <div
                  class="absolute h-full bg-gradient-to-r from-cyan-600 to-cyan-400 rounded-full"
                  :style="getBarStyle(prop.key)"
                ></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div>
        <h4 class="text-xs font-bold text-slate-500 mb-2">已选分子</h4>
        <div class="space-y-1 max-h-60 overflow-y-auto">
          <div
            v-for="mol in store.selectedMolecules"
            :key="mol.id"
            :class="['flex items-center justify-between p-2 rounded-lg border transition-all cursor-pointer', store.currentMolecule?.id === mol.id ? 'border-cyan-500 bg-cyan-900/30' : 'border-slate-700 bg-slate-900 hover:border-slate-500']"
          >
            <div class="flex-1 min-w-0" @click="store.selectMolecule(mol)">
              <div class="flex items-center gap-2">
                <span class="text-sm font-bold text-slate-200">{{ mol.name }}</span>
                <span class="text-xs px-1.5 py-0.5 rounded bg-slate-700 text-slate-400">{{ mol.category }}</span>
              </div>
              <div class="text-xs text-slate-500 mt-0.5 font-mono">MW {{ mol.mw }} · LogP {{ mol.logP }}</div>
            </div>
            <button
              @click.stop="store.removeSelected(mol.id)"
              class="ml-2 text-slate-500 hover:text-red-400 transition text-lg leading-none px-1"
            >×</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useMoleculeStore } from '../store/molecule'

const store = useMoleculeStore()

const propertyList = [
  { key: 'mw', label: '分子量 MW', unit: '', isPercent: false },
  { key: 'logP', label: '脂溶性 LogP', unit: '', isPercent: false },
  { key: 'logS', label: '溶解度 LogS', unit: '', isPercent: false },
  { key: 'proteinBinding', label: '蛋白结合率', unit: '%', isPercent: true },
  { key: 'bioavailability', label: '生物利用度', unit: '%', isPercent: true }
]

const categoryColors: Record<string, string> = {
  '解热镇痛': 'bg-red-900/30 text-red-400 border-red-700',
  '抗生素': 'bg-green-900/30 text-green-400 border-green-700',
  '中枢神经': 'bg-purple-900/30 text-purple-400 border-purple-700',
  '降糖药': 'bg-yellow-900/30 text-yellow-400 border-yellow-700',
  '维生素': 'bg-pink-900/30 text-pink-400 border-pink-700',
  '消化系统': 'bg-orange-900/30 text-orange-400 border-orange-700',
  '心血管': 'bg-blue-900/30 text-blue-400 border-blue-700',
  '降脂药': 'bg-teal-900/30 text-teal-400 border-teal-700'
}

function getCategoryStyle(category: string) {
  return categoryColors[category] || 'bg-slate-700 text-slate-400 border-slate-600'
}

function formatValue(value: number, key: string) {
  const prop = propertyList.find(p => p.key === key)
  if (prop?.isPercent) return `${value}%`
  return value
}

function getBarStyle(key: string) {
  if (!store.propertyRanges) return {}
  const ranges = store.propertyRanges
  const globalMin: Record<string, number> = {
    mw: 0,
    logP: -3,
    logS: -10,
    proteinBinding: 0,
    bioavailability: 0
  }
  const globalMax: Record<string, number> = {
    mw: 500,
    logP: 6,
    logS: 2,
    proteinBinding: 100,
    bioavailability: 100
  }
  const min = ranges[key].min
  const max = ranges[key].max
  const gMin = globalMin[key]
  const gMax = globalMax[key]
  const range = gMax - gMin
  const left = ((min - gMin) / range) * 100
  const width = ((max - min) / range) * 100
  return {
    left: `${Math.max(0, Math.min(100, left))}%`,
    width: `${Math.max(2, Math.min(100 - left, width))}%`
  }
}
</script>

<script setup lang="ts">
import { computed } from 'vue'

// M10: höjdprofilen ritad direkt i SVG i stället för chart.js/auto (~200 kB okomprimerat).
// Samma innehåll: grön linje med fylld yta under, höjdaxel (m) och tidsmarkeringar längs x-axeln.
const props = defineProps<{ labels: string[]; elevations: (number | null)[] }>()

const WIDTH = 640
const HEIGHT = 260
const PAD = { top: 16, right: 16, bottom: 32, left: 48 }
const PLOT_W = WIDTH - PAD.left - PAD.right
const PLOT_H = HEIGHT - PAD.top - PAD.bottom

const chart = computed(() => {
  const valid = props.elevations
    .map((value, index) => (value === null ? null : { index, value }))
    .filter((p): p is { index: number; value: number } => p !== null)

  if (valid.length < 2) return null

  const minVal = Math.min(...valid.map((p) => p.value))
  const maxVal = Math.max(...valid.map((p) => p.value))
  const span = maxVal - minVal || 1
  const yMin = Math.floor((minVal - span * 0.08) / 10) * 10
  const yMax = Math.ceil((maxVal + span * 0.08) / 10) * 10
  const yRange = yMax - yMin || 1
  const maxIndex = Math.max(props.elevations.length - 1, 1)

  const xOf = (i: number) => PAD.left + (i / maxIndex) * PLOT_W
  const yOf = (v: number) => PAD.top + (1 - (v - yMin) / yRange) * PLOT_H

  const pts = valid.map((p) => ({ x: xOf(p.index), y: yOf(p.value) }))
  const line = pts
    .map((p, i) => `${i === 0 ? 'M' : 'L'}${p.x.toFixed(1)},${p.y.toFixed(1)}`)
    .join(' ')
  const baseline = PAD.top + PLOT_H
  const area = `${line} L${pts[pts.length - 1].x.toFixed(1)},${baseline} L${pts[0].x.toFixed(1)},${baseline} Z`

  const yTicks = Array.from({ length: 5 }, (_, i) => {
    const value = Math.round(yMin + (yRange * i) / 4)
    return { value, y: yOf(value) }
  })

  const step = Math.max(1, Math.floor(maxIndex / 4))
  const xTicks: { label: string; x: number }[] = []
  for (let i = 0; i <= maxIndex; i += step) {
    if (props.labels[i]) xTicks.push({ label: props.labels[i], x: xOf(i) })
  }
  if (props.labels[maxIndex] && xTicks[xTicks.length - 1]?.label !== props.labels[maxIndex]) {
    xTicks.push({ label: props.labels[maxIndex], x: xOf(maxIndex) })
  }

  return { line, area, yTicks, xTicks }
})
</script>

<template>
  <svg
    v-if="chart"
    class="elevation-chart"
    :viewBox="`0 0 ${WIDTH} ${HEIGHT}`"
    width="640"
    height="260"
    role="img"
    aria-label="Höjdprofil för turen"
  >
    <g class="grid">
      <line
        v-for="tick in chart.yTicks"
        :key="`g-${tick.value}`"
        :x1="PAD.left"
        :x2="WIDTH - PAD.right"
        :y1="tick.y"
        :y2="tick.y"
      />
    </g>
    <path :d="chart.area" fill="rgba(47, 133, 90, 0.15)" />
    <path :d="chart.line" fill="none" stroke="#2f855a" stroke-width="2" stroke-linejoin="round" />
    <g class="axis">
      <text
        v-for="tick in chart.yTicks"
        :key="`y-${tick.value}`"
        :x="PAD.left - 8"
        :y="tick.y + 4"
        text-anchor="end"
      >
        {{ tick.value }} m
      </text>
      <text
        v-for="tick in chart.xTicks"
        :key="`x-${tick.x}`"
        :x="tick.x"
        :y="HEIGHT - 8"
        text-anchor="middle"
      >
        {{ tick.label }}
      </text>
    </g>
  </svg>
</template>

<style scoped>
.elevation-chart {
  width: 100%;
  height: auto;
  display: block;
}
.grid line {
  stroke: #e2e8f0;
  stroke-width: 1;
}
.axis text {
  fill: #666;
  font-size: 11px;
}
</style>

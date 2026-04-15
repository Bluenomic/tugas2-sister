<script setup>
defineProps({
  avgLatency: Number,
  rrCompleted: Number,
  psPublishedCount: Number,
  psDeliveredCount: Number
})
</script>

<template>
  <section class="mb-8 bg-slate-900 rounded-xl shadow-lg border border-slate-800 p-6">
    <h2 class="text-xl font-bold mb-4 text-white border-b border-slate-800 pb-2">
        <i class="fas fa-chart-line mr-2 text-red-500"></i> Metrik Sistem Terdistribusi
    </h2>
    <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
        <div class="bg-slate-950 p-4 rounded-lg border border-red-900/30">
            <p class="text-sm text-red-400 font-semibold mb-1">Rata-rata Latensi (Req-Res)</p>
            <p class="text-2xl font-bold text-white">{{ avgLatency > 0 ? avgLatency.toFixed(0) : 0 }} <span class="text-sm font-normal text-slate-400">ms</span></p>
        </div>
        <div class="bg-slate-950 p-4 rounded-lg border border-red-900/30">
            <p class="text-sm text-red-400 font-semibold mb-1">Total Request Selesai</p>
            <p class="text-2xl font-bold text-white">{{ rrCompleted }} <span class="text-sm font-normal text-slate-400">pesan</span></p>
        </div>
        <div class="bg-slate-950 p-4 rounded-lg border border-red-900/30">
            <p class="text-sm text-red-400 font-semibold mb-1">Pesan Dipublish (Pub-Sub)</p>
            <p class="text-2xl font-bold text-white">{{ psPublishedCount }} <span class="text-sm font-normal text-slate-400">pesan</span></p>
        </div>
        <div class="bg-slate-950 p-4 rounded-lg border border-red-900/30">
            <p class="text-sm text-red-400 font-semibold mb-1">Pesan Diterima (Fan-out)</p>
            <p class="text-2xl font-bold text-white">{{ psDeliveredCount }} <span class="text-sm font-normal text-slate-400">pesan</span></p>
        </div>
    </div>
    <p class="text-xs text-slate-500 mt-4"><i class="fas fa-info-circle text-red-500/50"></i> <strong class="text-slate-400">Request-Response</strong> berfokus pada komunikasi 1-to-1 dengan kepastian balasan. <strong class="text-slate-400">Publish-Subscribe</strong> berfokus pada komunikasi 1-to-N tanpa blokir.</p>
  </section>
</template>
<script setup>
defineProps({
  avgLatency: Number,
  rrCompleted: Number,
  psPublishedCount: Number,
  psDeliveredCount: Number
})
</script>

<template>
  <section class="mb-8 bg-white rounded-xl shadow-sm border border-slate-200 p-6">
    <h2 class="text-xl font-bold mb-4 text-slate-700 border-b pb-2">
        <i class="fas fa-chart-line mr-2"></i> Metrik Sistem Terdistribusi
    </h2>
    <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
        <div class="bg-blue-50 p-4 rounded-lg border border-blue-100">
            <p class="text-sm text-blue-600 font-semibold mb-1">Rata-rata Latensi (Req-Res)</p>
            <p class="text-2xl font-bold text-blue-800">{{ avgLatency > 0 ? avgLatency.toFixed(0) : 0 }} <span class="text-sm font-normal">ms</span></p>
        </div>
        <div class="bg-blue-50 p-4 rounded-lg border border-blue-100">
            <p class="text-sm text-blue-600 font-semibold mb-1">Total Request Selesai</p>
            <p class="text-2xl font-bold text-blue-800">{{ rrCompleted }} <span class="text-sm font-normal">pesan</span></p>
        </div>
        <div class="bg-purple-50 p-4 rounded-lg border border-purple-100">
            <p class="text-sm text-purple-600 font-semibold mb-1">Pesan Dipublish (Pub-Sub)</p>
            <p class="text-2xl font-bold text-purple-800">{{ psPublishedCount }} <span class="text-sm font-normal">pesan</span></p>
        </div>
        <div class="bg-purple-50 p-4 rounded-lg border border-purple-100">
            <p class="text-sm text-purple-600 font-semibold mb-1">Pesan Diterima (Fan-out)</p>
            <p class="text-2xl font-bold text-purple-800">{{ psDeliveredCount }} <span class="text-sm font-normal">pesan</span></p>
        </div>
    </div>
    <p class="text-xs text-slate-500 mt-4"><i class="fas fa-info-circle"></i> <strong>Request-Response</strong> berfokus pada komunikasi 1-to-1 dengan kepastian balasan (latensi tinggi). <strong>Publish-Subscribe</strong> berfokus pada komunikasi 1-to-N tanpa blokir (throughput fan-out tinggi).</p>
  </section>
</template>
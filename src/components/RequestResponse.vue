<script setup>
import { ref, reactive } from 'vue'

const emit = defineEmits(['update-metrics'])

const rrInput = ref("Halo Server!")
const rrIsBusy = ref(false)
const rrLogs = ref([])
const rrStatus = reactive({ client: 'idle', server: 'idle' })

const getTime = () => new Date().toLocaleTimeString('id-ID', { hour12: false, hour: '2-digit', minute:'2-digit', second:'2-digit', fractionalSecondDigits: 2 })
const delay = (ms) => new Promise(res => setTimeout(res, ms))

const addRRLog = (source, message) => {
    rrLogs.value.unshift({ time: getTime(), source, message })
}

const sendRequest = async () => {
    if(!rrInput.value || rrIsBusy.value) return
    rrIsBusy.value = true
    
    const msg = rrInput.value
    const startTime = performance.now()
    
    rrStatus.client = 'Mengirim Request...'
    addRRLog('Client', `Mengirim request: "${msg}"`)
    await delay(600 + Math.random() * 400) 
    
    rrStatus.client = 'Menunggu...'
    rrStatus.server = 'Memproses...'
    addRRLog('Server', `Menerima request: "${msg}"`)
    await delay(800 + Math.random() * 500)
    
    const responseData = `ACK: Memproses "${msg}" berhasil.`
    rrStatus.server = 'Mengirim Response...'
    addRRLog('Server', `Mengirim response kembali`)
    await delay(500 + Math.random() * 300)
    
    const endTime = performance.now()
    const latency = Math.round(endTime - startTime)
    
    // Kirim metrik ke App.vue
    emit('update-metrics', latency)
    
    rrStatus.server = 'idle'
    rrStatus.client = 'Menerima'
    addRRLog('Client', `Response Diterima (${latency}ms): ${responseData}`)
    
    await delay(500)
    rrStatus.client = 'idle'
    rrIsBusy.value = false
}
</script>

<template>
  <section class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden flex flex-col">
      <div class="bg-slate-800 text-white p-4 border-b">
          <h2 class="text-lg font-bold"><i class="fas fa-exchange-alt mr-2"></i> Model Request-Response</h2>
      </div>
      
      <div class="p-6 flex-grow flex flex-col">
          <!-- Visualisasi -->
          <div class="flex items-center justify-between mb-8 bg-slate-50 p-6 rounded-lg border">
              <div :class="rrStatus.client === 'idle' ? 'node-idle border-blue-300' : 'node-active border-blue-500 bg-blue-100'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-white w-28">
                  <i class="fas fa-desktop text-3xl text-blue-600 mb-2"></i>
                  <span class="font-bold text-sm">Client</span>
                  <span class="text-xs text-blue-600 font-semibold mt-1">{{ rrStatus.client }}</span>
              </div>

              <div class="flex flex-col items-center flex-grow relative px-4">
                  <div class="w-full h-1 bg-slate-300 rounded relative">
                      <div v-if="rrStatus.client === 'Mengirim Request...'" class="absolute h-full bg-blue-500 transition-all duration-500 w-full animate-pulse"></div>
                      <div v-if="rrStatus.server === 'Mengirim Response...'" class="absolute h-full bg-green-500 transition-all duration-500 w-full animate-pulse"></div>
                  </div>
                  <span class="text-xs text-slate-500 mt-2 font-mono">
                      <i v-if="rrStatus.client === 'Mengirim Request...'" class="fas fa-chevron-right text-blue-500"></i>
                      <i v-if="rrStatus.server === 'Mengirim Response...'" class="fas fa-chevron-left text-green-500"></i>
                      Network
                  </span>
              </div>

              <div :class="rrStatus.server === 'idle' ? 'node-idle border-green-300' : 'node-active border-green-500 bg-green-100'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-white w-28">
                  <i class="fas fa-server text-3xl text-green-600 mb-2"></i>
                  <span class="font-bold text-sm">Server</span>
                  <span class="text-xs text-green-600 font-semibold mt-1">{{ rrStatus.server }}</span>
              </div>
          </div>

          <!-- Kontrol -->
          <div class="mb-6">
              <label class="block text-sm font-semibold text-slate-700 mb-2">Pesan Request</label>
              <div class="flex gap-2">
                  <input v-model="rrInput" @keyup.enter="sendRequest" :disabled="rrIsBusy" type="text" placeholder="Masukkan data..." class="flex-grow px-4 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none bg-white text-slate-900 disabled:bg-slate-100">
                  <button @click="sendRequest" :disabled="rrIsBusy" class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-semibold transition-colors disabled:opacity-50 disabled:cursor-not-allowed">
                      <i class="fas fa-paper-plane mr-1"></i> Send
                  </button>
              </div>
          </div>

          <!-- Log -->
          <div class="flex-grow flex flex-col">
              <h3 class="text-sm font-semibold text-slate-700 mb-2">Event Logs</h3>
              <div class="bg-slate-900 text-green-400 font-mono text-[11px] p-3 rounded-lg h-40 overflow-y-auto log-container">
                  <div v-if="rrLogs.length === 0" class="text-slate-500 italic">Menunggu komunikasi...</div>
                  <div v-for="(log, idx) in rrLogs" :key="idx" class="mb-1 flex gap-2">
                      <span class="text-slate-500 shrink-0 w-[85px]">[{{ log.time }}]</span> 
                      <span :class="log.source === 'Client' ? 'text-blue-400' : 'text-green-400 font-bold'" class="shrink-0 w-[65px]">[{{ log.source }}]</span> 
                      <span class="text-white break-all">{{ log.message }}</span>
                  </div>
              </div>
          </div>
      </div>
  </section>
</template>

<style scoped>
.node-active {
    box-shadow: 0 0 15px rgba(59, 130, 246, 0.5);
    transform: scale(1.02);
    transition: all 0.3s ease;
}
.node-idle {
    transition: all 0.3s ease;
}
.log-container::-webkit-scrollbar { width: 6px; }
.log-container::-webkit-scrollbar-track { background: #f1f1f1; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
</style>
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
  <section class="bg-slate-900 rounded-xl shadow-lg border border-slate-800 overflow-hidden flex flex-col">
      <div class="bg-red-950/40 text-white p-4 border-b border-red-900/30">
          <h2 class="text-lg font-bold"><i class="fas fa-exchange-alt mr-2 text-red-500"></i> Model Request-Response</h2>
      </div>
      
      <div class="p-6 flex-grow flex flex-col">
          <!-- Visualisasi -->
          <div class="flex items-center justify-between mb-8 bg-slate-950 p-6 rounded-lg border border-slate-800">
              <div :class="rrStatus.client === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-slate-900 w-28">
                  <i class="fas fa-desktop text-3xl text-red-500 mb-2"></i>
                  <span class="font-bold text-sm text-slate-200">Client</span>
                  <span class="text-xs text-red-400 font-semibold mt-1">{{ rrStatus.client }}</span>
              </div>

              <div class="flex flex-col items-center flex-grow relative px-4">
                  <div class="w-full h-1 bg-slate-800 rounded relative">
                      <div v-if="rrStatus.client === 'Mengirim Request...'" class="absolute h-full bg-red-500 transition-all duration-500 w-full animate-pulse shadow-[0_0_10px_rgba(239,68,68,0.5)]"></div>
                      <div v-if="rrStatus.server === 'Mengirim Response...'" class="absolute h-full bg-red-400 transition-all duration-500 w-full animate-pulse shadow-[0_0_10px_rgba(239,68,68,0.5)]"></div>
                  </div>
                  <span class="text-xs text-slate-500 mt-2 font-mono uppercase tracking-wider">
                      Network
                  </span>
              </div>

              <div :class="rrStatus.server === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-slate-900 w-28">
                  <i class="fas fa-server text-3xl text-red-500 mb-2"></i>
                  <span class="font-bold text-sm text-slate-200">Server</span>
                  <span class="text-xs text-red-400 font-semibold mt-1">{{ rrStatus.server }}</span>
              </div>
          </div>

          <!-- Kontrol -->
          <div class="mb-6">
              <label class="block text-sm font-semibold text-slate-400 mb-2">Pesan Request</label>
              <div class="flex gap-2">
                  <input v-model="rrInput" @keyup.enter="sendRequest" :disabled="rrIsBusy" type="text" placeholder="Masukkan data..." class="flex-grow px-4 py-2 border border-slate-700 rounded-lg focus:ring-2 focus:ring-red-500 outline-none bg-slate-950 text-white disabled:bg-slate-900">
                  <button @click="sendRequest" :disabled="rrIsBusy" class="bg-red-600 hover:bg-red-700 text-white px-6 py-2 rounded-lg font-semibold transition-colors disabled:opacity-50 disabled:cursor-not-allowed shadow-lg shadow-red-900/20">
                      <i class="fas fa-paper-plane mr-1"></i> Send
                  </button>
              </div>
          </div>

          <!-- Log -->
          <div class="flex-grow flex flex-col">
              <h3 class="text-sm font-semibold text-slate-400 mb-2 uppercase tracking-tight">Event Logs</h3>
              <div class="bg-black text-red-400 font-mono text-[11px] p-3 rounded-lg h-40 overflow-y-auto log-container border border-slate-800">
                  <div v-if="rrLogs.length === 0" class="text-slate-700 italic">Menunggu komunikasi...</div>
                  <div v-for="(log, idx) in rrLogs" :key="idx" class="mb-1 flex gap-2">
                      <span class="text-slate-600 shrink-0 w-[85px]">[{{ log.time }}]</span> 
                      <span :class="log.source === 'Client' ? 'text-red-500' : 'text-red-400 font-bold'" class="shrink-0 w-[65px]">[{{ log.source }}]</span> 
                      <span class="text-slate-300 break-all">{{ log.message }}</span>
                  </div>
              </div>
          </div>
      </div>
  </section>
</template>

<style scoped>
.node-active {
    box-shadow: 0 0 20px rgba(239, 68, 68, 0.3);
    transform: scale(1.02);
    transition: all 0.3s ease;
}
.node-idle {
    transition: all 0.3s ease;
}
.log-container::-webkit-scrollbar { width: 6px; }
.log-container::-webkit-scrollbar-track { background: #0f172a; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb:hover { background: #ef4444; }
</style>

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
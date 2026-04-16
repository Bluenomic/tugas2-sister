<script setup>
import { ref, reactive, computed } from 'vue'

const emit = defineEmits(['update-metrics'])

const psInputTopic = ref("penguinz0")
const psInputMsg = ref("This situation is crazy")
const psIsBusy = ref(false)
const psLogs = ref([])
const psStatus = reactive({ publisher: 'idle', broker: 'idle', packets: [] })

let subIdCounter = 1
const newSubTopic = ref("penguinz0")
const psSubscribers = ref([
    { id: subIdCounter++, name: 'Subscriber #1', topic: 'penguinz0', status: 'idle', icon: 'fa-user' },
    { id: subIdCounter++, name: 'Subscriber #2', topic: 'penguinz0', status: 'idle', icon: 'fa-user' },
    { id: subIdCounter++, name: 'Subscriber #3', topic: 'Tom Scott', status: 'idle', icon: 'fa-user' }
])

const getTime = () => new Date().toLocaleTimeString('id-ID', { hour12: false, hour: '2-digit', minute:'2-digit', second:'2-digit', fractionalSecondDigits: 2 })
const delay = (ms) => new Promise(res => setTimeout(res, ms))

const addPSLog = (source, message) => {
    psLogs.value.unshift({ time: getTime(), source, message })
}

const addSubscriber = () => {
    if(psSubscribers.value.length >= 4 || !newSubTopic.value) return
    psSubscribers.value.push({
        id: subIdCounter++,
        name: `Subscriber #${subIdCounter}`,
        topic: newSubTopic.value,
        status: 'idle',
        icon: 'fa-user'
    })
}

const removeSubscriber = (id) => {
    psSubscribers.value = psSubscribers.value.filter(s => s.id !== id)
}

const availableTopics = computed(() => {
    const topics = psSubscribers.value.map(s => s.topic)
    return [...new Set(topics)]
})

// Menghitung posisi vertical untuk paket (dalam persentase)
const getSubVerticalPos = (subId) => {
    const index = psSubscribers.value.findIndex(s => s.id === subId)
    if (index === -1) return 50
    const total = psSubscribers.value.length
    if (total === 1) return 50
    // Distribusi merata berdasarkan urutan flex-col
    return (index / (total - 1)) * 80 + 10 // Rentang 10% - 90%
}

const publishMessage = async () => {
    if(!psInputMsg.value || psIsBusy.value) return
    psIsBusy.value = true

    const topic = psInputTopic.value
    const msg = psInputMsg.value

    // 1. Creator Upload Video
    psStatus.publisher = 'publishing'
    addPSLog('Creator', `Channel [${topic}] mengunggah video: "${msg}"`)
    emit('update-metrics', 1, 0)
    
    // Animasi ke YouTube Server
    psStatus.packets.push({ id: Date.now(), type: 'to-broker' })
    await delay(600)
    psStatus.packets = []
    psStatus.publisher = 'idle'

    // 2. YouTube Server Processing
    psStatus.broker = 'routing'
    addPSLog('YouTube Server', `Memproses notifikasi untuk subscriber channel [${topic}]...`)
    await delay(800)
    psStatus.broker = 'idle'

    // 3. YouTube Server mengirim ke Subscriber
    let matchesFound = 0
    psSubscribers.value.forEach((sub, index) => {
        if (sub.topic === topic) {
            matchesFound++
            setTimeout(async () => {
                const packetId = Date.now() + index
                psStatus.packets.push({ 
                    id: packetId, 
                    type: 'to-sub', 
                    subId: sub.id,
                    top: getSubVerticalPos(sub.id)
                })
                
                await delay(600)
                psStatus.packets = psStatus.packets.filter(p => p.id !== packetId)
                
                sub.status = 'receiving'
                addPSLog(sub.name, `Notifikasi: "${msg}" muncul di HP!`)
                emit('update-metrics', 0, 1)
                
                setTimeout(() => { sub.status = 'idle' }, 800)
            }, index * 200) 
        }
    })

    if(matchesFound === 0) {
        addPSLog('YouTube Server', `Info: Video diunggah, tapi tidak ada subscriber aktif untuk channel [${topic}]`)
    }

    psIsBusy.value = false
}
</script>

<template>
  <section class="bg-slate-900 rounded-xl shadow-lg border border-slate-800 overflow-hidden flex flex-col">
      <div class="bg-red-950/40 text-white p-4 border-b border-red-900/30">
          <h2 class="text-lg font-bold"><i class="fab fa-youtube mr-2 text-red-500"></i> Pub-Sub: Skenario Notifikasi YouTube</h2>
          <p class="text-[11px] text-slate-400 mt-1 italic">Interaksi asinkron: Creator hanya upload sekali, YouTube menyebarkan notifikasi ke jutaan subscriber.</p>
      </div>
      
      <div class="p-6 flex-grow flex flex-col">
          <!-- Visualisasi -->
          <div class="flex items-center justify-between mb-8 bg-slate-950 p-4 rounded-lg border border-slate-800 relative min-h-[240px]">
              
              <!-- Publisher -->
              <div :class="psStatus.publisher === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-3 border-2 rounded-xl bg-slate-900 min-w-[85px] z-10">
                  <i class="fas fa-video text-2xl text-red-500 mb-1"></i>
                  <span class="font-bold text-[10px] text-slate-300">Creator</span>
              </div>

              <!-- Jaringan Publisher -> Broker -->
              <div class="flex-grow h-1 bg-slate-800 mx-2 relative">
                   <div v-for="p in psStatus.packets.filter(x => x.type === 'to-broker')" :key="p.id" class="packet-to-broker absolute top-[-10px]">
                       <i class="fas fa-cloud-upload-alt text-red-500 text-xs"></i>
                   </div>
              </div>

              <!-- Broker -->
              <div :class="psStatus.broker === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-slate-900 min-w-[110px] z-10 text-center">
                  <i class="fab fa-youtube text-3xl text-red-600 mb-1"></i>
                  <span class="font-bold text-[10px] text-slate-300 leading-tight">YouTube<br>Notification</span>
              </div>

              <!-- Jaringan Broker -> Subscribers (Dynamic Lines) -->
              <div class="flex-grow mx-2 relative h-full min-w-[60px] flex items-center">
                  <!-- Garis SVG Dinamis -->
                  <svg class="absolute inset-0 w-full h-full pointer-events-none">
                      <!-- Jalur Utama dari Broker -->
                      <line x1="0" y1="50%" x2="20" y2="50%" stroke="#1e293b" stroke-width="2" />
                      <!-- Garis Backbone Vertikal -->
                      <line x1="20" y1="10%" x2="20" y2="90%" stroke="#1e293b" stroke-width="2" />
                      <!-- Garis ke setiap Subscriber -->
                      <line v-for="sub in psSubscribers" :key="'line-'+sub.id" 
                            x1="20" :y1="getSubVerticalPos(sub.id) + '%'" 
                            x2="100%" :y2="getSubVerticalPos(sub.id) + '%'" 
                            stroke="#1e293b" stroke-width="2" />
                  </svg>

                  <!-- Animasi Paket Lonceng -->
                  <div v-for="p in psStatus.packets.filter(x => x.type === 'to-sub')" :key="p.id" 
                       class="packet-to-sub absolute text-red-500 text-xs z-20"
                       :style="{ top: p.top + '%', transform: 'translateY(-50%)' }">
                       <i class="fas fa-bell animate-swing"></i>
                  </div>
              </div>

              <!-- Subscribers List -->
              <div class="flex flex-col justify-between h-full py-2 z-10 gap-4">
                  <div v-for="sub in psSubscribers" :key="sub.id" 
                       :class="sub.status === 'idle' ? 'border-slate-700' : 'border-red-500 bg-red-950/30 node-active'"
                       class="flex flex-col items-center p-2 border-2 rounded-lg bg-slate-900 w-32 relative group">
                      <button @click="removeSubscriber(sub.id)" class="absolute -top-2 -right-2 bg-red-600 text-white rounded-full w-5 h-5 flex items-center justify-center text-[10px] opacity-0 group-hover:opacity-100 transition-opacity">
                          <i class="fas fa-times"></i>
                      </button>
                      <i :class="['fas', sub.icon, 'text-red-400 mb-1']"></i>
                      <span class="font-bold text-[10px] text-slate-200 truncate w-full text-center">{{ sub.name }}</span>
                      <span class="text-[9px] bg-slate-950 text-slate-400 px-1 border border-slate-800 rounded truncate max-w-full">Sub: {{ sub.topic }}</span>
                  </div>
              </div>
          </div>

          <!-- Kontrol -->
          <div class="mb-4 bg-slate-950 p-3 rounded-lg border border-slate-800">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div>
                      <label class="block text-[10px] font-bold text-slate-500 mb-1 uppercase tracking-wider">Tambah Subscriber Baru</label>
                      <div class="flex gap-2">
                          <input v-model="newSubTopic" type="text" placeholder="Nama Channel..." class="flex-grow px-3 py-1.5 text-xs border border-slate-700 rounded bg-slate-900 text-white focus:ring-1 focus:ring-red-500 outline-none">
                          <button @click="addSubscriber" :disabled="psSubscribers.length >= 4 || !newSubTopic" class="bg-slate-800 hover:bg-slate-700 text-white px-3 py-1.5 text-xs rounded border border-slate-700 transition-colors disabled:opacity-30">
                              <i class="fas fa-plus"></i>
                          </button>
                      </div>
                  </div>
                  <div>
                      <label class="block text-[10px] font-bold text-slate-500 mb-1 uppercase tracking-wider">Upload Video Baru (Publish)</label>
                      <div class="flex gap-2">
                          <select v-model="psInputTopic" class="w-28 px-2 py-1.5 text-xs border border-slate-700 rounded bg-slate-900 text-white outline-none">
                              <option v-for="topic in availableTopics" :key="topic" :value="topic">{{ topic }}</option>
                          </select>
                          <button @click="publishMessage" :disabled="psIsBusy || !psInputMsg" class="flex-grow bg-red-600 hover:bg-red-700 text-white px-3 py-1.5 text-xs rounded font-bold transition-all shadow-lg shadow-red-900/20">
                              UPLOAD VIDEO
                          </button>
                      </div>
                  </div>
              </div>
          </div>

          <!-- Log -->
          <div class="flex-grow flex flex-col">
              <h3 class="text-xs font-semibold text-slate-400 mb-2 uppercase tracking-tight">YouTube Network Activity</h3>
              <div class="bg-black text-red-400 font-mono text-[11px] p-3 rounded-lg h-32 overflow-y-auto log-container border border-slate-800">
                  <div v-if="psLogs.length === 0" class="text-slate-700 italic">Menunggu Creator mengunggah video...</div>
                  <div v-for="(log, idx) in psLogs" :key="idx" class="mb-1 flex gap-2">
                      <span class="text-slate-600 shrink-0 w-[85px]">[{{ log.time }}]</span> 
                      <span :class="log.source === 'Creator' ? 'text-red-500 font-bold' : (log.source === 'YouTube Server' ? 'text-red-400' : 'text-blue-400')" class="shrink-0 w-[100px] truncate">[{{ log.source }}]</span> 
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
}
.packet-to-broker {
    animation: moveRightPS 0.6s linear forwards;
}
.packet-to-sub {
    animation: moveRightPS 0.6s linear forwards;
}

@keyframes moveRightPS {
    0% { left: 0; opacity: 0; }
    20% { opacity: 1; }
    80% { opacity: 1; }
    100% { left: 100%; opacity: 0; }
}

@keyframes swing {
    0% { transform: rotate(0); }
    25% { transform: rotate(15deg); }
    50% { transform: rotate(-15deg); }
    75% { transform: rotate(10deg); }
    100% { transform: rotate(0); }
}
.animate-swing {
    animation: swing 0.5s ease-in-out infinite;
}

.log-container::-webkit-scrollbar { width: 6px; }
.log-container::-webkit-scrollbar-track { background: #0f172a; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb:hover { background: #ef4444; }
</style>
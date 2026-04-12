<script setup>
const appName = "CYBER_CORE"
</script>

<template>
  <div class="min-h-screen bg-[#05010d] bg-[linear-gradient(to_right,#80808012_1px,transparent_1px),linear-gradient(to_bottom,#80808012_1px,transparent_1px)] bg-[size:40px_40px] flex items-center justify-center p-6 font-mono">
    
    <div class="relative group max-w-md w-full">
      
      <div class="absolute -inset-0.5 bg-gradient-to-r from-[#bc13fe] to-[#7a1cf2] rounded-2xl blur opacity-30 group-hover:opacity-100 transition duration-500 animate-pulse"></div>
      
      <div class="relative bg-[#0d0221]/90 backdrop-blur-2xl border border-[#bc13fe]/30 p-8 rounded-2xl shadow-[0_0_50px_-12px_rgba(188,19,254,0.5)] overflow-hidden">
        
        <div class="absolute inset-0 pointer-events-none bg-[linear-gradient(rgba(18,16,16,0)_50%,rgba(0,0,0,0.25)_50%),linear-gradient(90deg,rgba(255,0,0,0.06),rgba(0,255,0,0.02),rgba(0,0,255,0.06))] bg-[size:100%_2px,3px_100%]"></div>

        <div class="flex flex-col items-center mb-8 relative z-10">
          <div class="w-16 h-16 bg-[#1a0533] border-2 border-[#bc13fe] rounded-none rotate-45 flex items-center justify-center mb-6 shadow-[0_0_15px_#bc13fe]">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 text-[#bc13fe] -rotate-45" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
          </div>
          
          <h1 class="text-4xl font-black tracking-[0.2em] text-white uppercase italic italic-shadow">
            {{ appName }}
          </h1>
          <div class="h-[2px] w-20 bg-[#bc13fe] mt-2 shadow-[0_0_10px_#bc13fe]"></div>
          <p class="text-[#a855f7] mt-4 text-[10px] tracking-widest uppercase font-bold">
            System Protocol: Active
          </p>
        </div>

        <div class="space-y-6 relative z-10">
          <div class="grid grid-cols-2 gap-4">
            <div class="p-3 bg-[#1a0533]/50 border-l-4 border-[#bc13fe] group-hover:bg-[#bc13fe]/10 transition-all">
              <span class="block text-[10px] text-gray-400 uppercase">Uptime</span>
              <span class="text-[#f5d0fe] text-sm font-bold tracking-tighter">99.99%</span>
            </div>
            <div class="p-3 bg-[#1a0533]/50 border-l-4 border-[#7a1cf2] group-hover:bg-[#7a1cf2]/10 transition-all">
              <span class="block text-[10px] text-gray-400 uppercase">Latency</span>
              <span class="text-[#f5d0fe] text-sm font-bold tracking-tighter">12ms</span>
            </div>
          </div>
          
          <div class="relative h-4 bg-black/50 border border-[#bc13fe]/20 p-[2px]">
            <div class="bg-gradient-to-r from-[#7a1cf2] to-[#bc13fe] h-full w-[70%] shadow-[0_0_15px_#bc13fe]"></div>
          </div>
        </div>

        <button class="relative w-full mt-10 group/btn">
          <div class="absolute inset-0 bg-[#bc13fe] translate-x-1 translate-y-1"></div>
          <div class="relative bg-white text-black font-black py-3 px-4 uppercase tracking-tighter transition-transform active:translate-x-0.5 active:translate-y-0.5">
            Initialize_Access
          </div>
        </button>

        <div class="mt-8 flex justify-between items-center text-[9px] text-[#bc13fe]/60 uppercase tracking-widest font-bold">
          <span>Encrypted_Connection</span>
          <span class="animate-pulse">● Live</span>
        </div>
      </div>
    </div>

  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&display=swap');

.font-mono {
  font-family: 'Orbitron', sans-serif;
}

.italic-shadow {
  text-shadow: 2px 2px #bc13fe, 4px 4px #000;
}

div {
  animation: bootSequence 1s cubic-bezier(0.23, 1, 0.32, 1);
}

@keyframes bootSequence {
  0% { opacity: 0; transform: scale(0.95) skewX(-10deg); filter: brightness(2); }
  50% { opacity: 0.5; transform: skewX(5deg); }
  100% { opacity: 1; transform: scale(1) skewX(0deg); filter: brightness(1); }
}
</style>
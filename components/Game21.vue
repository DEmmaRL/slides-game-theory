<script setup>
import { ref } from 'vue'

const total = ref(0)
const turn = ref(1)
const winner = ref(null)
const history = ref([])

function play(n) {
  if (winner.value) return
  
  const move = {
    player: turn.value,
    from: total.value,
    added: n,
    to: total.value + n
  }
  
  total.value += n
  history.value.push(move)

  if (total.value >= 21) {
    total.value = 21
    winner.value = turn.value
  } else {
    turn.value = turn.value === 1 ? 2 : 1
  }
}

function reset() {
  total.value = 0
  turn.value = 1
  winner.value = null
  history.value = []
}
</script>

<template>
  <div class="flex flex-col items-center p-6 bg-white dark:bg-gray-800 rounded-2xl shadow-xl border border-gray-200 dark:border-gray-700 w-full max-w-2xl mx-auto">
    
    <div class="grid grid-cols-2 gap-8 w-full mb-8">
      <!-- Estado del Juego -->
      <div class="flex flex-col items-center justify-center space-y-4">
        <div class="text-6xl font-black text-blue-600 dark:text-blue-400 tabular-nums">
          {{ total }}
        </div>
        <div class="text-gray-500 uppercase tracking-widest text-sm font-bold">Total Actual</div>
      </div>

      <!-- Turno / Ganador -->
      <div class="flex flex-col items-center justify-center border-l border-gray-100 dark:border-gray-700">
        <template v-if="!winner">
          <div 
            class="px-4 py-2 rounded-full text-white font-bold transition-all duration-300"
            :class="turn === 1 ? 'bg-blue-500 shadow-blue-200' : 'bg-red-500 shadow-red-200'"
          >
            Turno: Jugador {{ turn }}
          </div>
          <p class="text-xs text-gray-400 mt-2">Suma 1 o 2 para ganar</p>
        </template>
        <template v-else>
          <div class="text-2xl font-bold text-green-500 animate-bounce">
            🏆 ¡Gana Jugador {{ winner }}!
          </div>
          <button @click="reset" class="mt-2 text-sm text-blue-500 underline underline-offset-4">
            Jugar de nuevo
          </button>
        </template>
      </div>
    </div>

    <!-- Controles -->
    <div class="flex gap-4 mb-8">
      <button 
        @click="play(1)" 
        :disabled="!!winner"
        class="group relative px-8 py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700 active:scale-95 disabled:opacity-30 disabled:pointer-events-none transition-all"
      >
        + 1
      </button>
      <button 
        @click="play(2)" 
        :disabled="!!winner || total >= 20"
        class="group relative px-8 py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700 active:scale-95 disabled:opacity-30 disabled:pointer-events-none transition-all"
      >
        + 2
      </button>
    </div>

    <!-- Visualizador de Progreso -->
    <div class="w-full space-y-2">
      <div class="flex justify-between text-[10px] text-gray-400 font-mono uppercase">
        <span>Progreso</span>
        <span>21</span>
      </div>
      <div class="flex h-3 w-full bg-gray-100 dark:bg-gray-700 rounded-full overflow-hidden">
        <div 
          class="h-full bg-blue-500 transition-all duration-500 ease-out"
          :style="{ width: `${(total / 21) * 100}%` }"
        ></div>
      </div>
      <div class="flex flex-wrap gap-1 mt-2 justify-center">
        <span 
          v-for="i in 21" 
          :key="i"
          class="w-5 h-5 flex items-center justify-center rounded-md text-[10px] font-bold transition-colors duration-300"
          :class="i <= total ? 'bg-blue-100 text-blue-600 border border-blue-200' : 'bg-gray-50 text-gray-300 border border-gray-100'"
        >
          {{ i }}
        </span>
      </div>
    </div>
  </div>
</template>

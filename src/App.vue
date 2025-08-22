<script setup>
import { computed, ref } from 'vue'
import TrafficLight from './components/TrafficLight.vue'

const status = ref('stop')
let blocking = false;

function stopLight() {
  if (blocking) return;
  if (status.value == 'stop') return;

  blocking = true;

  status.value = "waitingStop"
  setTimeout(() => {
    status.value = "stop"
    blocking = false;
  }, 1000)
}

function go() {
  if (blocking) return;
  if (status.value == 'go') return;

  blocking = true;

  status.value = "waitingGo"
  setTimeout(() => {
    status.value = "go"
    blocking = false;
  }, 1000)
}

const inverseStatus = computed(() => {
  switch (status.value) {
    case "waitingStop": {
      return "waitingGo"
    }
  
    case "waitingGo": {
      return "waitingStop"
    }

    case "stop": {
      return "go"
    }

    case "go": {
      return "stop"
    }
  }
})

window.go = go;
window.stopLight = stopLight;
</script>

<template>
  <button :disabled="status.startsWith('waiting')" @click="status === 'go' ? stopLight() : go()">Toggle</button>
  <div style="display: flex; gap: 20px">
    <div style="display: flex; flex-direction: column; align-items: center;">
      <div>North-South</div>
      <TrafficLight :status="status" />
    </div>
    <div style="display: flex; flex-direction: column; align-items: center;">
      <div>West-East</div>
      <TrafficLight :status="inverseStatus" />
    </div>
  </div>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>

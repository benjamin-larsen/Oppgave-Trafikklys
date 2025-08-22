<script setup>
import { computed } from 'vue';
const props = defineProps({
  status: String
})

/* status
waitingStop = { redOn: false, yellowOn: true, greenOn: false }
waitingGo = { redOn: true, yellowOn: true, greenOn: false }
stop = { redOn: true, yellowOn: false, greenOn: false }
go = { redOn: false, yellowOn: false, greenOn: true }
*/

const redOn = computed(() => {
  return props.status === 'waitingGo' || props.status === 'stop';
})
const yellowOn = computed(() => {
  return props.status === 'waitingGo' || props.status === 'waitingStop';
});
const greenOn = computed(() => {
  return props.status === 'go';
});

</script>

<template>
  <div class="trafficLight">
    <div class="light" :style="{ color: redOn ? '#f72c2c' : '#444' }"></div>
    <div class="light" :style="{ color: yellowOn ? '#ff0' : '#444' }"></div>
    <div class="light" :style="{ color: greenOn ? '#0fc80f' : '#444' }"></div>
  </div>
</template>

<style>
.trafficLight {
  width: 60px;
  height: 150px;
  background-color: rgb(29, 29, 29);
  border-radius: 5px;

  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
  align-items: center;
}

.trafficLight::before {
  content: "";
  position: absolute;
  background-color: aliceblue;
}

.light {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background-color: currentColor;
  box-shadow: 0 0 30px 5px currentColor;
}
</style>
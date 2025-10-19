<template>
  <div class="container">
    <div ref="playerRef" class="player"></div>
    <div class="row">
      <el-button @click="handlePlay">播放</el-button>
      <el-button @click="handlePause">暂停</el-button>
      <el-button @click="handleGoto50">跳到第 50 帧</el-button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import VFramePlayer from '../src';

const playerRef = ref<HTMLDivElement>();
let instance: VFramePlayer | undefined;

onMounted(() => {
  instance = new VFramePlayer({
    dom: playerRef.value,
    preload: true,
    autoplay: true,
    fps: 60,
    loop: 1,
    imgArr: Array.from({ length: 151 }).map(
      (_, index) => `https://vmllab-js.github.io/vFramePlayer/image/${index}.jpg`
    ),
  });
});

onUnmounted(() => {
  instance?.destroy();
  instance = undefined;
});

function handlePlay() {
  instance?.play();
}

function handlePause() {
  instance?.pause();
}

function handleGoto50() {
  instance?.goto(49);
}
</script>

<style scoped lang="scss">
.container {
  gap: 16px;
  display: flex;
  align-items: flex-start;
}
.player {
  width: 320px;
  height: 504px;
  position: relative;
}
.row {
  gap: 8px;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
}
</style>

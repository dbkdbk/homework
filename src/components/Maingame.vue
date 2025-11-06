<template>
  <div class="stage">
    <div class="hud" v-if="gameKaishi && !gameJieshu">
      已经坚持了：{{ score.toFixed(3) }} 秒，太有石粒了~
    </div>

    <div class="player" :style="{ left: playerX + 'px', top: playerY + 'px' }"></div>

    <div
      class="obstacle"
      v-for="(o, i) in obstacles"
      :key="i"
      :style="{ left: o.x + 'px', top: o.y + 'px', width: o.size + 'px', height: o.size + 'px' }"
    ></div>

    <div class="cover" v-if="!gameJieshu && !gameKaishi">
      <h1>躲避球游戏喵</h1>
      <button class="btn" @click="startGame">开始游戏</button>
    </div>

    <div
      class="video-overlay"
      v-if="showVideo"
      @click="closeVideoToCoverr"
    >
      <video
        ref="videoEl"
        :src="endVideo"
        class="video"
        playsinline
        webkit-playsinline
        @ended="closeVideoToCoverr"
      ></video>
      <audio ref="audioEl" :src="endAudio" preload="auto"></audio>
      <div class="video-hint">点击返回结束面板</div>
    </div>

    <div class="coverr" v-if="gameJieshu && !gameKaishi && !showVideo">
      <h1>游戏结束喵</h1>
      <p>你坚持了 {{ score.toFixed(3) }} 秒</p>
      <button class="btn" @click="playDefeatCG">播放战败CG</button>
      <button class="btn" @click="gameRestart">重新开始</button>
      <button class="btn" @click="gotoback">返回主菜单</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'
import endVideoImport from '../assets/end.mp4'
import endAudioImport from '../assets/end.mp3'

const obstacles = ref([])
const obstacleSpeed = ref(2)
const obstacleDelay = ref(1000)

const playerX = ref(window.innerWidth / 2)
const playerY = ref(window.innerHeight / 2)

const gameKaishi = ref(false)
const gameJieshu = ref(false)
const score = ref(0)
const timestart = ref(0)
let rafId = 0
let lastSpawn = 0

const showVideo = ref(false)
const videoEl = ref(null)
const audioEl = ref(null)
const endVideo = endVideoImport
const endAudio = endAudioImport

function shengCheng () {
  const side = Math.floor(Math.random() * 4)
  const size = Math.random() * 30 + 20
  const W = window.innerWidth
  const H = window.innerHeight
  let x, y
  if (side === 0) { x = Math.random() * W; y = -size }
  else if (side === 1) { x = W + size; y = Math.random() * H }
  else if (side === 2) { x = Math.random() * W; y = H + size }
  else { x = -size; y = Math.random() * H }

  const angle = Math.atan2(playerY.value - y, playerX.value - x)
  const vx = Math.cos(angle) * obstacleSpeed.value
  const vy = Math.sin(angle) * obstacleSpeed.value
  obstacles.value.push({ x, y, size, vx, vy })
}

function updateScore (ts) {
  score.value = (ts - timestart.value) / 1000
  moredifficult()
  if (ts - lastSpawn > obstacleDelay.value) {
    shengCheng()
    lastSpawn = ts
  }
  for (const o of obstacles.value) {
    o.x += o.vx
    o.y += o.vy
  }
  const W = window.innerWidth
  const H = window.innerHeight
  obstacles.value = obstacles.value.filter(
    o => o.x > -o.size && o.x < W + o.size && o.y > -o.size && o.y < H + o.size
  )
  if (pengzhuang()) { endGame(); return }
  if (gameKaishi.value && !gameJieshu.value) {
    rafId = requestAnimationFrame(updateScore)
  }
}

function onMouseMove (e) {
  if (!gameKaishi.value || gameJieshu.value) return
  playerX.value = e.clientX
  playerY.value = e.clientY
}

onMounted(() => window.addEventListener('mousemove', onMouseMove))
onBeforeUnmount(() => {
  window.removeEventListener('mousemove', onMouseMove)
  cancelAnimationFrame(rafId)
})

function startGame () {
  showVideo.value = false
  gameKaishi.value = true
  gameJieshu.value = false
  score.value = 0
  obstacles.value = []
  obstacleSpeed.value = 2
  obstacleDelay.value = 1000
  playerX.value = window.innerWidth / 2
  playerY.value = window.innerHeight / 2
  timestart.value = performance.now()
  lastSpawn = timestart.value
  cancelAnimationFrame(rafId)  
  rafId = requestAnimationFrame(updateScore)
}

function endGame () {
  gameJieshu.value = true
  gameKaishi.value = false
  cancelAnimationFrame(rafId)
  playerX.value = window.innerWidth / 2
  playerY.value = window.innerHeight / 2
}

function playDefeatCG () {
  showVideo.value = true
  nextTick(() => {
    try {
      if (videoEl.value) {
        videoEl.value.muted = false
        videoEl.value.currentTime = 0
        videoEl.value.play()
      }
      audioEl.value?.play?.()
    } catch (e) {}
  })
}

function closeVideoToCoverr () {
  showVideo.value = false
  if (videoEl.value) {
    try {
      videoEl.value.pause()
      videoEl.value.currentTime = 0
      videoEl.value.muted = true
    } catch (e) {}
  }
  if (audioEl.value) {
    try {
      audioEl.value.pause()
      audioEl.value.currentTime = 0
    } catch (e) {}
  }
}

function gotoback () {
  gameKaishi.value = false
  gameJieshu.value = false
  score.value = 0
  playerX.value = window.innerWidth / 2
  playerY.value = window.innerHeight / 2
  obstacles.value = []
  cancelAnimationFrame(rafId)
}

function gameRestart () {
  startGame()
}

function pengzhuang () {
  const pr = 10
  for (const o of obstacles.value) {
    const r = o.size / 2
    const dx = playerX.value - o.x
    const dy = playerY.value - o.y
    if (Math.hypot(dx, dy) < pr + r) return true
  }
  return false
}

function moredifficult () {
  obstacleSpeed.value += 0.05
  obstacleDelay.value -= 0.01
  if (obstacleDelay.value < 10) {
    obstacleDelay.value = 100
  }
  if (obstacleSpeed.value > 20) {
    obstacleSpeed.value = 20
  }
}
</script>

<style scoped>
.stage {
  position: relative;
  width: 100vw; height: 100vh;
  background: #fff; overflow: hidden;
}
.player {
  position:absolute;
  width:20px;
  height:20px;
  background: #4cc9f0; border-radius: 50%;
  transform: translate(-50%, -50%);
  box-shadow: 0 0 20px rgba(76,201,240,.8);
}
.hud{
  position: absolute; top: 16px; left: 16px;
  color: #fff; background: rgba(0,0,0,.45);
  padding: 6px 10px;
}
.cover{
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #fff;
  background: rgba(215, 85, 85, 0.55);
  gap: 12px;
  text-align: center;
}
.coverr{
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #fff;
  background: rgba(0, 0, 0, 0.55);
  gap: 12px;
  text-align: center;
}
.btn {
  padding: 10px 18px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  background: #4cc9f0;
  color: #112;
  font-weight: 700;
}
.btn:hover {
  filter: brightness(.80);
  transform: translateY(-10px);
}
.obstacle{
  position:absolute; background:#f72585;
  border-radius:50%;
  transform:translate(-50%,-50%);
  box-shadow:0 0 10px rgba(247,37,133,.7);
}
.video-overlay {
  position: absolute;
  inset: 0;
  z-index: 9999;
  background: #000;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.video-overlay .video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  pointer-events: none;
}
.video-overlay .video-hint {
  position: absolute;
  bottom: 6vh;
  left: 50%;
  transform: translateX(-50%);
  color: rgba(255,255,255,.9);
  background: rgba(0, 0, 0, 0.35);
  padding: .5rem 1rem;
  border-radius: 8px;
  font-size: 14px;
}
</style>

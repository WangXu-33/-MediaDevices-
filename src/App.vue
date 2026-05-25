<template>
  <main class="app-shell">
    <header class="topbar">
      <div>
        <p class="eyebrow">Gesture Color Studio</p>
        <h1>手势彩绘视频</h1>
      </div>
      <div class="status-strip">
        <span :class="['status-dot', isRunning ? 'is-live' : '']"></span>
        <span>{{ cameraStatus }}</span>
        <span>{{ modelStatus }}</span>
      </div>
    </header>

    <section class="workspace">
      <div class="stage-panel">
        <div class="stage-toolbar">
          <div class="gesture-readout">
            <span>当前手势</span>
            <strong>{{ gestureLabel }}</strong>
          </div>
          <div class="recording-pill" v-if="isRecording">
            <span></span>
            {{ recordingTimeText }}
          </div>
        </div>

        <div class="video-stage" :class="{ 'is-mirrored': mirror }">
          <video ref="videoRef" autoplay playsinline muted></video>
          <canvas ref="paintCanvasRef" class="paint-layer"></canvas>
          <canvas v-show="showGuide" ref="guideCanvasRef" class="guide-layer"></canvas>

          <div v-if="captureFrame" class="capture-overlay" :style="captureFrameStyle">
            <div class="capture-corner top-left"></div>
            <div class="capture-corner top-right"></div>
            <div class="capture-corner bottom-left"></div>
            <div class="capture-corner bottom-right"></div>
            <div class="capture-scan"></div>
            <div class="capture-hud">
              <span>{{ captureCountdownText }}</span>
              <button type="button" @click="saveCaptureSelection">立即截图</button>
            </div>
          </div>

          <div v-if="!isRunning" class="stage-empty">
            <Wand2 :size="40" />
            <h2>打开摄像头后，用食指在空气中作画</h2>
            <p>PC 端优先适配，视频只在浏览器本地处理。</p>
            <button class="primary-action" type="button" @click="startExperience">
              <Camera :size="18" />
              启动摄像头
            </button>
          </div>
        </div>

        <p v-if="errorMessage" class="error-text">{{ errorMessage }}</p>
        <canvas ref="compositeCanvasRef" class="composite-canvas"></canvas>
      </div>

      <aside class="control-panel">
        <section class="control-section">
          <div class="section-heading">
            <Camera :size="18" />
            <h2>视频设置</h2>
          </div>

          <label class="field">
            <span>分辨率</span>
            <select v-model="resolution" :disabled="isRunning">
              <option value="1280x720">1280 x 720</option>
              <option value="960x540">960 x 540</option>
              <option value="640x480">640 x 480</option>
            </select>
          </label>

          <label class="toggle-row">
            <span>镜像画面</span>
            <input v-model="mirror" type="checkbox" />
          </label>

          <label class="toggle-row">
            <span>显示手部关键点</span>
            <input v-model="showGuide" type="checkbox" />
          </label>

          <label class="field">
            <span>边缘安全区 {{ edgeSafePercent }}%</span>
            <input v-model.number="edgeSafePercent" min="0" max="24" step="1" type="range" />
          </label>

          <label class="toggle-row">
            <span>桌面增强识别</span>
            <input v-model="deskMode" type="checkbox" />
          </label>
        </section>

        <section class="control-section">
          <div class="section-heading">
            <Paintbrush :size="18" />
            <h2>画笔设置</h2>
          </div>

          <div class="mode-grid" role="group" aria-label="绘制模式">
            <button
              v-for="mode in modes"
              :key="mode.value"
              type="button"
              :class="{ active: drawMode === mode.value }"
              @click="drawMode = mode.value"
            >
              {{ mode.label }}
            </button>
          </div>

          <div class="trigger-panel">
            <span>落笔方式</span>
            <div class="trigger-grid" role="group" aria-label="落笔方式">
              <button
                v-for="trigger in drawTriggers"
                :key="trigger.value"
                type="button"
                :class="{ active: drawTrigger === trigger.value }"
                @click="drawTrigger = trigger.value"
              >
                {{ trigger.label }}
              </button>
            </div>
          </div>

          <label class="field">
            <span>书写灵敏度 {{ pinchSensitivity.toFixed(1) }}</span>
            <input v-model.number="pinchSensitivity" min="0.5" max="1.4" step="0.1" type="range" />
          </label>

          <div class="swatches" aria-label="画笔颜色">
            <button
              v-for="color in colorPresets"
              :key="color"
              type="button"
              :class="{ active: brushColor === color }"
              :style="{ backgroundColor: color }"
              :aria-label="`选择颜色 ${color}`"
              @click="brushColor = color"
            ></button>
          </div>

          <label class="field">
            <span>自定义颜色</span>
            <input v-model="brushColor" type="color" />
          </label>

          <label class="field">
            <span>画笔粗细 {{ brushSize }}px</span>
            <input v-model.number="brushSize" min="2" max="36" type="range" />
          </label>

          <label class="field">
            <span>透明度 {{ Math.round(brushOpacity * 100) }}%</span>
            <input v-model.number="brushOpacity" min="0.25" max="1" step="0.05" type="range" />
          </label>
        </section>

        <section class="control-section">
          <div class="section-heading">
            <Video :size="18" />
            <h2>导出</h2>
          </div>

          <div class="action-grid">
            <button type="button" @click="clearPainting">
              <Trash2 :size="17" />
              清空
            </button>
            <button type="button" @click="saveImage">
              <ImageDown :size="17" />
              保存图片
            </button>
            <button v-if="!isRecording" type="button" @click="startRecording">
              <Play :size="17" />
              开始录制
            </button>
            <button v-else type="button" class="danger" @click="stopRecording">
              <Square :size="17" />
              停止录制
            </button>
          </div>
        </section>

        <section class="control-section hint-section">
          <h2>手势</h2>
          <ul>
            <li><span>食指伸出</span><strong>常规绘制</strong></li>
            <li><span>拇指 + 食指捏合</span><strong>书写落笔</strong></li>
            <li><span>张开手掌</span><strong>暂停</strong></li>
            <li><span>食指 + 中指</span><strong>切换颜色</strong></li>
            <li><span>握拳保持</span><strong>清空画布</strong></li>
            <li><span>双手 L 形取景</span><strong>2 秒截图</strong></li>
            <li><span>安全区边缘</span><strong>映射到画布边角</strong></li>
          </ul>
        </section>
      </aside>
    </section>
  </main>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, ref } from 'vue'
import { FilesetResolver, HandLandmarker } from '@mediapipe/tasks-vision'
import {
  Camera,
  ImageDown,
  Paintbrush,
  Play,
  Square,
  Trash2,
  Video,
  Wand2
} from 'lucide-vue-next'

const MEDIAPIPE_VERSION = '0.10.35'
const MODEL_URL =
  'https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task'

const videoRef = ref(null)
const paintCanvasRef = ref(null)
const guideCanvasRef = ref(null)
const compositeCanvasRef = ref(null)

const cameraStatus = ref('摄像头未启动')
const modelStatus = ref('模型未加载')
const gestureLabel = ref('等待手势')
const errorMessage = ref('')

const isRunning = ref(false)
const isRecording = ref(false)
const mirror = ref(true)
const showGuide = ref(true)
const resolution = ref('1280x720')
const edgeSafePercent = ref(12)
const deskMode = ref(true)
const drawMode = ref('rainbow')
const drawTrigger = ref('pinch')
const pinchSensitivity = ref(0.9)
const brushColor = ref('#19f7ff')
const brushSize = ref(12)
const brushOpacity = ref(0.9)
const recordingSeconds = ref(0)
const captureFrame = ref(null)
const captureProgress = ref(0)

const modes = [
  { label: '彩色', value: 'color' },
  { label: '彩虹', value: 'rainbow' },
  { label: '荧光', value: 'neon' },
  { label: '橡皮', value: 'eraser' }
]

const drawTriggers = [
  { label: '捏合落笔', value: 'pinch' },
  { label: '食指常画', value: 'index' }
]

const colorPresets = ['#19f7ff', '#ff4d8d', '#ffe15a', '#7cff6b', '#8b5cf6', '#ff8a3d']

const recordingTimeText = computed(() => {
  const minutes = String(Math.floor(recordingSeconds.value / 60)).padStart(2, '0')
  const seconds = String(recordingSeconds.value % 60).padStart(2, '0')
  return `${minutes}:${seconds}`
})

const captureCountdownText = computed(() => {
  if (!captureFrame.value) return ''
  const remaining = Math.max(0, Math.ceil((1 - captureProgress.value) * 2))
  return remaining > 0 ? `保持 ${remaining}s 自动截图` : '正在截图'
})

const captureFrameStyle = computed(() => {
  const frame = captureFrame.value
  if (!frame) return {}
  return {
    left: `${frame.xPercent}%`,
    top: `${frame.yPercent}%`,
    width: `${frame.widthPercent}%`,
    height: `${frame.heightPercent}%`,
    '--capture-angle': `${captureProgress.value * 360}deg`
  }
})

let handLandmarker = null
let cameraStream = null
let animationId = 0
let compositeAnimationId = 0
let mediaRecorder = null
let recordingTimer = 0
let recordedChunks = []
let lastPoint = null
let smoothedPoint = null
let lastDrawAt = 0
let hue = 190
let lastColorSwitchAt = 0
let fistStartedAt = 0
let captureHoldStartedAt = 0
let captureStableFrame = null
let lastAutoCaptureAt = 0
let captureSavedDuringHold = false

const DRAW_GRACE_MS = 220
const SMOOTHING = 0.38
const MAX_BRIDGE_RATIO = 0.18
const CAPTURE_HOLD_MS = 2000

async function startExperience() {
  errorMessage.value = ''
  try {
    await nextTick()
    await loadHandModel()
    await startCamera()
    resizeCanvases()
    isRunning.value = true
    cameraStatus.value = '摄像头运行中'
    runDetectionLoop()
  } catch (error) {
    errorMessage.value = formatError(error)
    cameraStatus.value = '摄像头启动失败'
  }
}

async function loadHandModel() {
  if (handLandmarker) return
  modelStatus.value = '模型加载中'
  const vision = await FilesetResolver.forVisionTasks(
    `https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@${MEDIAPIPE_VERSION}/wasm`
  )
  handLandmarker = await HandLandmarker.createFromOptions(vision, {
    baseOptions: {
      modelAssetPath: MODEL_URL,
      delegate: 'GPU'
    },
    numHands: 2,
    minHandDetectionConfidence: 0.35,
    minHandPresenceConfidence: 0.35,
    minTrackingConfidence: 0.35,
    runningMode: 'VIDEO'
  })
  modelStatus.value = '模型已就绪'
}

async function startCamera() {
  if (!navigator.mediaDevices?.getUserMedia) {
    throw new Error('当前浏览器不支持摄像头 API')
  }

  const [width, height] = resolution.value.split('x').map(Number)
  cameraStream = await navigator.mediaDevices.getUserMedia({
    video: {
      width: { ideal: width },
      height: { ideal: height },
      facingMode: 'user'
    },
    audio: false
  })

  const video = videoRef.value
  video.srcObject = cameraStream
  await new Promise((resolve) => {
    video.onloadedmetadata = resolve
  })
  await video.play()
}

function runDetectionLoop() {
  const video = videoRef.value
  if (!video || !handLandmarker || !isRunning.value) return

  if (video.readyState >= 2) {
    const result = handLandmarker.detectForVideo(video, performance.now())
    const hands = result.landmarks || []
    drawGuide(hands)
    handleHands(hands)
  }

  animationId = requestAnimationFrame(runDetectionLoop)
}

function handleHands(hands) {
  const now = performance.now()

  if (!hands.length) {
    gestureLabel.value = '未检测到手'
    releaseBrushIfExpired(now)
    fistStartedAt = 0
    resetCaptureFrame()
    return
  }

  // Two valid frame hands pause drawing and drive the screenshot selection box.
  const frame = detectCaptureFrame(hands)
  if (frame) {
    gestureLabel.value = '双手取景截图'
    lastPoint = null
    smoothedPoint = null
    fistStartedAt = 0
    updateCaptureFrame(frame, now)
    return
  }

  resetCaptureFrame()

  const landmarks = hands[0]
  const gesture = classifyGesture(landmarks)
  gestureLabel.value = gesture.label

  if (gesture.type === 'switch') {
    switchColorWithCooldown()
    releaseBrush()
    return
  }

  if (gesture.type === 'clear') {
    handleFistClear()
    releaseBrush()
    return
  }

  fistStartedAt = 0

  if (gesture.type !== 'draw') {
    releaseBrushIfExpired(now)
    return
  }

  drawAtLandmark(landmarks[8], now)
}

function classifyGesture(landmarks) {
  const index = isFingerExtended(landmarks, 8, 6, 5)
  const middle = isFingerExtended(landmarks, 12, 10, 9)
  const ring = isFingerExtended(landmarks, 16, 14, 13)
  const pinky = isFingerExtended(landmarks, 20, 18, 17)
  const extendedCount = [index, middle, ring, pinky].filter(Boolean).length
  const pinching = isPinching(landmarks)

  // Pinch-to-write must win over open-palm pause so handwriting does not drop strokes.
  if (drawTrigger.value === 'pinch') {
    if (pinching) return { type: 'draw', label: '捏合书写' }
    if (index || middle || ring || pinky) return { type: 'hover', label: '抬笔中' }
  }

  if (extendedCount === 0) return { type: 'clear', label: '握拳保持清空' }
  if (index && middle && !ring && !pinky) return { type: 'switch', label: '切换颜色' }
  if (extendedCount >= 4) return { type: 'pause', label: '张手暂停' }

  if (index && !ring && !pinky) return { type: 'draw', label: '食指绘制' }

  return { type: 'hover', label: '识别中' }
}

function isFingerExtended(landmarks, tipIndex, pipIndex, mcpIndex) {
  if (deskMode.value) {
    const wrist = landmarks[0]
    const tip = landmarks[tipIndex]
    const pip = landmarks[pipIndex]
    const mcp = landmarks[mcpIndex]
    const tipDistance = normalizedDistance(wrist, tip)
    const pipDistance = normalizedDistance(wrist, pip)
    const mcpDistance = normalizedDistance(wrist, mcp)
    return tipDistance > pipDistance * 1.04 && tipDistance > mcpDistance * 1.14
  }

  const tip = landmarks[tipIndex]
  const pip = landmarks[pipIndex]
  const mcp = landmarks[mcpIndex]
  return tip.y < pip.y - 0.018 && pip.y < mcp.y + 0.04
}

function isPinching(landmarks) {
  const pinchDistance = normalizedDistance(landmarks[4], landmarks[8])
  const palmWidth = normalizedDistance(landmarks[5], landmarks[17])
  const palmLength = normalizedDistance(landmarks[0], landmarks[9])
  // Scale the pinch threshold by hand size so distance from the camera is less disruptive.
  const handScale = Math.max(palmWidth, palmLength * 0.72, 0.055)
  const baseRatio = deskMode.value ? 0.88 : 0.72
  const threshold = clamp(handScale * baseRatio * pinchSensitivity.value, 0.045, 0.18)
  return pinchDistance < threshold
}

function switchColorWithCooldown() {
  const now = performance.now()
  if (now - lastColorSwitchAt < 700) return
  const currentIndex = colorPresets.indexOf(brushColor.value)
  brushColor.value = colorPresets[(currentIndex + 1) % colorPresets.length]
  lastColorSwitchAt = now
}

function handleFistClear() {
  const now = performance.now()
  if (!fistStartedAt) {
    fistStartedAt = now
    return
  }
  if (now - fistStartedAt > 1200) {
    clearPainting()
    fistStartedAt = 0
  }
}

function drawAtLandmark(landmark, now) {
  const canvas = paintCanvasRef.value
  const ctx = canvas?.getContext('2d')
  if (!canvas || !ctx) return

  const rawPoint = mapLandmarkToCanvas(landmark, canvas)
  const point = smoothPoint(rawPoint)

  if (!lastPoint) {
    lastPoint = point
    lastDrawAt = now
    return
  }

  const distance = pointDistance(lastPoint, point)
  const maxBridgeDistance = Math.min(canvas.width, canvas.height) * MAX_BRIDGE_RATIO
  const gap = now - lastDrawAt
  if (gap > DRAW_GRACE_MS || distance > maxBridgeDistance) {
    lastPoint = point
    lastDrawAt = now
    return
  }

  ctx.save()
  ctx.lineCap = 'round'
  ctx.lineJoin = 'round'
  ctx.lineWidth = brushSize.value
  ctx.globalAlpha = brushOpacity.value

  if (drawMode.value === 'eraser') {
    ctx.globalCompositeOperation = 'destination-out'
    ctx.strokeStyle = 'rgba(0, 0, 0, 1)'
  } else {
    ctx.globalCompositeOperation = 'source-over'
    ctx.strokeStyle = resolveStrokeColor()
    if (drawMode.value === 'neon') {
      ctx.shadowColor = brushColor.value
      ctx.shadowBlur = brushSize.value * 1.8
    }
  }

  ctx.beginPath()
  ctx.moveTo(lastPoint.x, lastPoint.y)
  ctx.lineTo(point.x, point.y)
  ctx.stroke()
  ctx.restore()

  lastPoint = point
  lastDrawAt = now
}

function smoothPoint(point) {
  if (!smoothedPoint) {
    smoothedPoint = point
    return point
  }
  smoothedPoint = {
    x: smoothedPoint.x + (point.x - smoothedPoint.x) * SMOOTHING,
    y: smoothedPoint.y + (point.y - smoothedPoint.y) * SMOOTHING
  }
  return smoothedPoint
}

function releaseBrush() {
  lastPoint = null
  smoothedPoint = null
  lastDrawAt = 0
}

function releaseBrushIfExpired(now) {
  if (!lastDrawAt || now - lastDrawAt > DRAW_GRACE_MS) {
    releaseBrush()
  }
}

function resolveStrokeColor() {
  if (drawMode.value === 'rainbow') {
    hue = (hue + 2.5) % 360
    return `hsl(${hue}, 96%, 58%)`
  }
  return brushColor.value
}

function mapLandmarkToCanvas(landmark, canvas, options = {}) {
  const useSafeArea = options.safeArea !== false
  const margin = edgeSafePercent.value / 100
  const activeRatio = Math.max(0.1, 1 - margin * 2)
  // Safe-area mapping lets inner camera pixels reach the canvas edges.
  const normalizedX = useSafeArea ? clamp((landmark.x - margin) / activeRatio, 0, 1) : clamp(landmark.x, 0, 1)
  const normalizedY = useSafeArea ? clamp((landmark.y - margin) / activeRatio, 0, 1) : clamp(landmark.y, 0, 1)
  const x = (mirror.value ? 1 - normalizedX : normalizedX) * canvas.width
  return {
    x,
    y: normalizedY * canvas.height
  }
}

function drawGuide(hands) {
  const canvas = guideCanvasRef.value
  const ctx = canvas?.getContext('2d')
  if (!canvas || !ctx) return

  ctx.clearRect(0, 0, canvas.width, canvas.height)
  if (!showGuide.value) return
  drawSafeAreaGuide(ctx, canvas)
  if (!hands.length) return

  const chains = [
    [0, 1, 2, 3, 4],
    [0, 5, 6, 7, 8],
    [0, 9, 10, 11, 12],
    [0, 13, 14, 15, 16],
    [0, 17, 18, 19, 20],
    [5, 9, 13, 17]
  ]

  ctx.save()
  ctx.lineWidth = 3
  ctx.strokeStyle = 'rgba(255, 255, 255, 0.55)'
  ctx.fillStyle = 'rgba(25, 247, 255, 0.85)'

  hands.forEach((landmarks) => {
    chains.forEach((chain) => {
      ctx.beginPath()
      chain.forEach((index, chainIndex) => {
        const point = mapLandmarkToCanvas(landmarks[index], canvas)
        if (chainIndex === 0) ctx.moveTo(point.x, point.y)
        else ctx.lineTo(point.x, point.y)
      })
      ctx.stroke()
    })

    landmarks.forEach((landmark, index) => {
      const point = mapLandmarkToCanvas(landmark, canvas)
      ctx.beginPath()
      ctx.arc(point.x, point.y, index === 8 || index === 4 ? 7 : 4, 0, Math.PI * 2)
      ctx.fill()
    })
  })
  ctx.restore()
}

function drawSafeAreaGuide(ctx, canvas) {
  const margin = edgeSafePercent.value / 100
  if (margin <= 0) return

  const x = canvas.width * margin
  const y = canvas.height * margin
  const width = canvas.width * (1 - margin * 2)
  const height = canvas.height * (1 - margin * 2)

  ctx.save()
  ctx.setLineDash([14, 10])
  ctx.lineWidth = 3
  ctx.strokeStyle = 'rgba(255, 225, 90, 0.82)'
  ctx.shadowColor = 'rgba(255, 225, 90, 0.45)'
  ctx.shadowBlur = 12
  ctx.strokeRect(x, y, width, height)
  ctx.setLineDash([])
  ctx.fillStyle = 'rgba(255, 225, 90, 0.12)'
  ctx.fillRect(x, y, width, height)
  ctx.restore()
}

function detectCaptureFrame(hands) {
  if (hands.length < 2) return null

  const frameHands = hands.filter(isFrameHand)
  if (frameHands.length < 2) return null

  const canvas = paintCanvasRef.value
  if (!canvas) return null

  // Capture framing uses raw video coordinates; drawing safe-area compression would distort large boxes.
  const points = frameHands.slice(0, 2).flatMap((hand) => [
    mapLandmarkToCanvas(hand[4], canvas, { safeArea: false }),
    mapLandmarkToCanvas(hand[8], canvas, { safeArea: false })
  ])

  const padding = Math.min(canvas.width, canvas.height) * 0.055
  const left = Math.max(0, Math.min(...points.map((point) => point.x)) - padding)
  const top = Math.max(0, Math.min(...points.map((point) => point.y)) - padding)
  const right = Math.min(canvas.width, Math.max(...points.map((point) => point.x)) + padding)
  const bottom = Math.min(canvas.height, Math.max(...points.map((point) => point.y)) + padding)
  const width = right - left
  const height = bottom - top

  if (width < canvas.width * 0.12 || height < canvas.height * 0.1) return null

  return {
    x: left,
    y: top,
    width,
    height,
    xPercent: (left / canvas.width) * 100,
    yPercent: (top / canvas.height) * 100,
    widthPercent: (width / canvas.width) * 100,
    heightPercent: (height / canvas.height) * 100
  }
}

function isFrameHand(landmarks) {
  const angle = angleBetween(landmarks[5], landmarks[8], landmarks[4])
  const spread = normalizedDistance(landmarks[4], landmarks[8])
  const palmScale = Math.max(normalizedDistance(landmarks[5], landmarks[17]), normalizedDistance(landmarks[0], landmarks[9]), 0.06)
  return angle > 35 && angle < 145 && spread > palmScale * 0.55
}

function updateCaptureFrame(frame, now) {
  captureFrame.value = blendFrame(captureFrame.value, frame)

  if (!captureStableFrame || frameDelta(captureStableFrame, frame) > 36) {
    captureStableFrame = frame
    captureHoldStartedAt = now
    captureProgress.value = 0
    return
  }

  captureProgress.value = Math.min(1, (now - captureHoldStartedAt) / CAPTURE_HOLD_MS)
  if (captureProgress.value >= 1 && !captureSavedDuringHold && now - lastAutoCaptureAt > 2600) {
    lastAutoCaptureAt = now
    captureSavedDuringHold = true
    saveCaptureSelection()
    captureHoldStartedAt = now
    captureProgress.value = 0
  }
}

function resetCaptureFrame() {
  captureFrame.value = null
  captureProgress.value = 0
  captureHoldStartedAt = 0
  captureStableFrame = null
  captureSavedDuringHold = false
}

function blendFrame(previous, next) {
  if (!previous) return next
  const amount = 0.28
  return {
    x: previous.x + (next.x - previous.x) * amount,
    y: previous.y + (next.y - previous.y) * amount,
    width: previous.width + (next.width - previous.width) * amount,
    height: previous.height + (next.height - previous.height) * amount,
    xPercent: previous.xPercent + (next.xPercent - previous.xPercent) * amount,
    yPercent: previous.yPercent + (next.yPercent - previous.yPercent) * amount,
    widthPercent: previous.widthPercent + (next.widthPercent - previous.widthPercent) * amount,
    heightPercent: previous.heightPercent + (next.heightPercent - previous.heightPercent) * amount
  }
}

function frameDelta(a, b) {
  return Math.max(
    Math.abs(a.x - b.x),
    Math.abs(a.y - b.y),
    Math.abs(a.width - b.width),
    Math.abs(a.height - b.height)
  )
}

function angleBetween(origin, pointA, pointB) {
  const ax = pointA.x - origin.x
  const ay = pointA.y - origin.y
  const bx = pointB.x - origin.x
  const by = pointB.y - origin.y
  const dot = ax * bx + ay * by
  const magnitude = Math.hypot(ax, ay) * Math.hypot(bx, by)
  if (!magnitude) return 0
  const cosine = Math.max(-1, Math.min(1, dot / magnitude))
  return (Math.acos(cosine) * 180) / Math.PI
}

function normalizedDistance(pointA, pointB) {
  return Math.hypot(pointA.x - pointB.x, pointA.y - pointB.y)
}

function pointDistance(pointA, pointB) {
  return Math.hypot(pointA.x - pointB.x, pointA.y - pointB.y)
}

function clamp(value, min, max) {
  return Math.min(max, Math.max(min, value))
}

function resizeCanvases() {
  const video = videoRef.value
  const width = video?.videoWidth || 1280
  const height = video?.videoHeight || 720
  ;[paintCanvasRef.value, guideCanvasRef.value, compositeCanvasRef.value].forEach((canvas) => {
    if (!canvas) return
    canvas.width = width
    canvas.height = height
  })
}

function clearPainting() {
  const canvas = paintCanvasRef.value
  const ctx = canvas?.getContext('2d')
  if (!canvas || !ctx) return
  ctx.clearRect(0, 0, canvas.width, canvas.height)
  lastPoint = null
}

function saveImage() {
  const canvas = compositeCanvasRef.value
  if (!canvas) return
  renderCompositeFrame(canvas)
  canvas.toBlob((blob) => {
    if (!blob) return
    downloadBlob(blob, `手势彩绘-${timestamp()}.png`)
  }, 'image/png')
}

function saveCaptureSelection() {
  const frame = captureFrame.value
  const compositeCanvas = compositeCanvasRef.value
  if (!frame || !compositeCanvas) {
    saveImage()
    return
  }

  renderCompositeFrame(compositeCanvas)
  const cropCanvas = document.createElement('canvas')
  const cropWidth = Math.max(1, Math.round(frame.width))
  const cropHeight = Math.max(1, Math.round(frame.height))
  cropCanvas.width = cropWidth
  cropCanvas.height = cropHeight
  const ctx = cropCanvas.getContext('2d')
  ctx.drawImage(
    compositeCanvas,
    Math.round(frame.x),
    Math.round(frame.y),
    cropWidth,
    cropHeight,
    0,
    0,
    cropWidth,
    cropHeight
  )
  cropCanvas.toBlob((blob) => {
    if (!blob) return
    downloadBlob(blob, `手势取景截图-${timestamp()}.png`)
  }, 'image/png')
}

function startRecording() {
  const canvas = compositeCanvasRef.value
  if (!canvas) return

  if (!window.MediaRecorder || !canvas.captureStream) {
    errorMessage.value = '当前浏览器不支持视频录制'
    return
  }

  recordedChunks = []
  renderCompositeFrame(canvas)
  const stream = canvas.captureStream(30)
  const mimeType = ['video/webm;codecs=vp9', 'video/webm;codecs=vp8', 'video/webm'].find((type) =>
    MediaRecorder.isTypeSupported(type)
  )

  mediaRecorder = new MediaRecorder(stream, mimeType ? { mimeType } : undefined)
  mediaRecorder.ondataavailable = (event) => {
    if (event.data.size > 0) recordedChunks.push(event.data)
  }
  mediaRecorder.onstop = saveRecording
  mediaRecorder.start(1000)

  isRecording.value = true
  recordingSeconds.value = 0
  recordingTimer = window.setInterval(() => {
    recordingSeconds.value += 1
  }, 1000)
  runCompositeLoop()
}

function stopRecording() {
  if (mediaRecorder && mediaRecorder.state !== 'inactive') {
    mediaRecorder.stop()
  }
}

function saveRecording() {
  window.clearInterval(recordingTimer)
  cancelAnimationFrame(compositeAnimationId)
  isRecording.value = false

  const blob = new Blob(recordedChunks, { type: mediaRecorder?.mimeType || 'video/webm' })
  if (blob.size > 0) {
    downloadBlob(blob, `手势彩绘视频-${timestamp()}.webm`)
  }
}

function runCompositeLoop() {
  const canvas = compositeCanvasRef.value
  if (!canvas || !isRecording.value) return
  renderCompositeFrame(canvas)
  compositeAnimationId = requestAnimationFrame(runCompositeLoop)
}

function renderCompositeFrame(canvas) {
  const paintCanvas = paintCanvasRef.value
  const video = videoRef.value
  const ctx = canvas.getContext('2d')
  const width = paintCanvas?.width || 1280
  const height = paintCanvas?.height || 720

  canvas.width = width
  canvas.height = height
  ctx.clearRect(0, 0, width, height)
  ctx.fillStyle = '#09090b'
  ctx.fillRect(0, 0, width, height)

  if (video?.readyState >= 2) {
    ctx.save()
    if (mirror.value) {
      ctx.translate(width, 0)
      ctx.scale(-1, 1)
    }
    ctx.drawImage(video, 0, 0, width, height)
    ctx.restore()
  }

  if (paintCanvas) {
    ctx.drawImage(paintCanvas, 0, 0, width, height)
  }
}

function downloadBlob(blob, filename) {
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = filename
  link.click()
  URL.revokeObjectURL(url)
}

function timestamp() {
  return new Date().toISOString().slice(0, 19).replace(/[-:T]/g, '')
}

function formatError(error) {
  if (error?.name === 'NotAllowedError') return '摄像头权限被拒绝，请在浏览器地址栏允许摄像头权限。'
  if (error?.name === 'NotFoundError') return '没有找到可用摄像头。'
  return error?.message || '启动失败，请检查浏览器和摄像头权限。'
}

function stopCamera() {
  cancelAnimationFrame(animationId)
  cancelAnimationFrame(compositeAnimationId)
  window.clearInterval(recordingTimer)
  cameraStream?.getTracks().forEach((track) => track.stop())
}

onBeforeUnmount(stopCamera)
</script>

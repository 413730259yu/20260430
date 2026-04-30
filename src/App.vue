<script setup>
import { ref, watch, computed, onMounted, onUnmounted } from 'vue'
import confetti from 'canvas-confetti'

// 狀態管理：目前標題、下拉選單項目、選單的顯示狀態
const title = ref('老師的小幫手')
const dropdownItems = ref(['互動程式設計', '教學設計A班', '教育統計概論A班'])
const isDropdownVisible = ref(false)

// 暗黑模式狀態
const isDarkMode = ref(false)
const toggleDarkMode = () => {
  isDarkMode.value = !isDarkMode.value
  
  // 同步切換最外層 body 的 class，確保連邊緣都變成黑色
  if (isDarkMode.value) {
    document.body.classList.add('dark-theme')
  } else {
    document.body.classList.remove('dark-theme')
  }
}

// 新增班級的狀態管理
const showModal = ref(false)
const newClassName = ref('')
const newClassStudents = ref('')

// 隨機抽籤的狀態管理
const showDrawModal = ref(false)
const drawMode = ref('seat') // 'seat' | 'group'
const seatStart = ref(1)
const seatEnd = ref(30)
const totalGroups = ref(5)
const noReplacement = ref(false)
const currentResult = ref('?')
const drawHistory = ref([])
const drawPool = ref([])
const isDrawing = ref(false)

// 隨機分組相關狀態
const groupingTotalStudents = ref(30)
const groupingPeoplePerGroup = ref(4)
const groupingResult = ref([])
const groupingRemainderStrategy = ref('keep') // 'keep' | 'distribute'
const showRemainderOptions = computed(() => {
  const total = groupingTotalStudents.value > 0 ? groupingTotalStudents.value : 1
  const size = groupingPeoplePerGroup.value > 0 ? groupingPeoplePerGroup.value : 1
  return total % size !== 0 && total > size
})

// 隨機順序相關狀態
const orderType = ref('individual') // 'individual' | 'group'
const orderCount = ref(30)
const orderResult = ref([])

// 分組計分相關狀態
const showScoreModal = ref(false)
const savedGroups = ref([])

// 分組計分排行榜 (自動排序)
const sortedGroups = computed(() => {
  // 回傳一個新的排序後陣列，不影響原始資料順序
  return [...savedGroups.value].sort((a, b) => b.score - a.score)
})

// 報告計時相關狀態
const showTimerModal = ref(false)
const timerTotalSeconds = ref(300) // 預設 5 分鐘
const timerRemainingSeconds = ref(300)
const isTimerRunning = ref(false)
let timerIntervalObj = null
const currentGroupTimerIdx = ref(0)
const customTimerMins = ref(5)
const customTimerSecs = ref(0)

// 監考模式相關狀態
const showExamModal = ref(false)
const currentTime = ref('')
let timeInterval = null
const examInfo = ref({
  subject: '',
  timeRange: '',
  invigilator: '',
  rules: ''
})
const examExpectedCount = ref(30) // 預設應到人數
const examAbsentList = ref([]) // 勾選未到的座號名單
const isEditingRules = ref(false) // 編輯考場規則狀態
const isFullscreen = ref(false) // 全螢幕狀態

const toggleFullscreen = () => {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen().catch(() => {})
  } else {
    if (document.exitFullscreen) document.exitFullscreen()
  }
}

onMounted(() => {
  document.addEventListener('fullscreenchange', () => {
    isFullscreen.value = !!document.fullscreenElement
  })
})

// 缺席人數的雙向連動邏輯與下拉選單狀態
const showAbsentDropdown = ref(false)
const manualAbsentCount = ref(0)
const displayAbsentCount = computed({
  get: () => examAbsentList.value.length > 0 ? examAbsentList.value.length : manualAbsentCount.value,
  set: (val) => {
    manualAbsentCount.value = val === '' ? 0 : Number(val)
    // 若手動輸入數字與勾選的陣列長度不符，清空勾選狀態以防資料衝突
    if (manualAbsentCount.value !== examAbsentList.value.length) examAbsentList.value = []
  }
})

// 實到人數（系統自動計算）
const examActualCount = computed(() => examExpectedCount.value - displayAbsentCount.value)

// 卡片資訊與莫蘭迪色系圖示 (SVG)
const cards = [
  { name: '隨機抽籤', color: '#7e9aa8', icon: 'M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zM7.5 18c-.83 0-1.5-.67-1.5-1.5S6.67 15 7.5 15s1.5.67 1.5 1.5S8.33 18 7.5 18zm0-9C6.67 9 6 8.33 6 7.5S6.67 6 7.5 6 9 6.67 9 7.5 8.33 9 7.5 9zm4.5 4.5c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5zm4.5 4.5c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5zm0-9c-.83 0-1.5-.67-1.5-1.5S15.67 6 16.5 6s1.5.67 1.5 1.5S17.33 9 16.5 9z' },
  { name: '監考模式', color: '#9cae96', icon: 'M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm0 10.99h7c-.53 4.12-3.28 7.79-7 8.94V12H5V6.3l7-3.11v8.8z' },
  { name: '報告計時', color: '#be9c9d', icon: 'M11.99 2C6.47 2 2 6.48 2 12s4.47 10 9.99 10C17.52 22 22 17.52 22 12S17.52 2 11.99 2zM12 20c-4.42 0-8-3.58-8-8s3.58-8 8-8 8 3.58 8 8-3.58 8-8 8zm.5-13H11v6l5.25 3.15.75-1.23-4.5-2.67z' },
  { name: '分組計分', color: '#d2bd9a', icon: 'M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z' }
]

// 點擊卡牌處理
const handleCardClick = (card) => {
  if (card.name === '隨機抽籤') {
    showDrawModal.value = true
    resetDraw() // 初始化籤筒
  } else if (card.name === '分組計分') {
    // 如果還沒有任何分組資料，預設產生幾組空組別
    if (savedGroups.value.length === 0) {
      const defaultGroups = totalGroups.value > 0 ? totalGroups.value : 5
      savedGroups.value = Array.from({length: defaultGroups}, (_, i) => ({
         id: i+1, name: `第 ${i+1} 組`, members: [], score: 0, animatingText: '', isOvertaking: false, isDragOver: false, isBombed: false
      }))
    }
    showScoreModal.value = true
  } else if (card.name === '報告計時') {
    showTimerModal.value = true
  } else if (card.name === '監考模式') {
    showExamModal.value = true
  }
}

// 選擇下拉選單項目的功能
const selectTitle = (item) => {
  if (item === 'add_class') {
    showModal.value = true
    isDropdownVisible.value = false
    return
  }
  title.value = item
  isDropdownVisible.value = false // 點選後隱藏選單
}

// 儲存新增班級
const submitNewClass = () => {
  const name = newClassName.value.trim()
  if (name) {
    dropdownItems.value.push(name)
    title.value = name
  }
  showModal.value = false
  newClassName.value = ''
  newClassStudents.value = ''
}

// --- 監考模式時鐘邏輯 ---
const startClock = () => {
  const update = () => {
    currentTime.value = new Date().toLocaleTimeString('zh-TW', { hour12: false })
  }
  update()
  timeInterval = setInterval(update, 1000)
}

const stopClock = () => {
  if (timeInterval) clearInterval(timeInterval)
}

watch(showExamModal, (newVal) => {
  if (newVal) startClock()
  else {
    stopClock()
    if (document.fullscreenElement) document.exitFullscreen().catch(() => {})
  }
})

onUnmounted(() => {
  stopClock()
  pauseTimer()
})

// --- 隨機抽籤邏輯 ---
// 取得完整的初始籤筒
const getFullPool = () => {
  let pool = []
  if (drawMode.value === 'seat') {
    for (let i = seatStart.value; i <= seatEnd.value; i++) pool.push(`${i} 號`)
  } else {
    const groups = totalGroups.value > 0 ? totalGroups.value : 1
    for (let i = 1; i <= groups; i++) pool.push(`第 ${i} 組`)
  }
  return pool
}

// 重置抽籤狀態
const resetDraw = () => {
  drawPool.value = getFullPool()
  drawHistory.value = []
  currentResult.value = '?'
  groupingResult.value = []
  orderResult.value = []
}

// 當設定改變時自動重置籤筒
watch([drawMode, seatStart, seatEnd, totalGroups, noReplacement], () => {
  if (showDrawModal.value) resetDraw()
}, { deep: true })

// 執行抽籤
const startDraw = () => {
  if (isDrawing.value) return
  if (drawPool.value.length === 0 && noReplacement.value) {
    currentResult.value = '已抽完'
    return
  }
  
  isDrawing.value = true
  let counter = 0
  // 產生抽籤快速跳動的動畫效果
  const interval = setInterval(() => {
    if (counter % 3 === 0) playDrawTick() // 每隔幾次播放一次，避免太吵
    let tempPool = (noReplacement.value && drawPool.value.length > 0) ? drawPool.value : getFullPool()
    currentResult.value = tempPool[Math.floor(Math.random() * tempPool.length)]
    counter++
    if (counter > 15) { // 跳動 15 次後停止
      clearInterval(interval)
      const targetPool = noReplacement.value ? drawPool.value : getFullPool()
      const finalIdx = Math.floor(Math.random() * targetPool.length)
      currentResult.value = targetPool[finalIdx]
      playDrawResult() // 抽出結果音效
      drawHistory.value.unshift(currentResult.value)
      if (noReplacement.value) drawPool.value.splice(finalIdx, 1) // 不重複則從籤筒移除
      isDrawing.value = false
    }
  }, 40)
}

// --- 隨機分組與計分邏輯 ---
const generateGroups = () => {
  const total = groupingTotalStudents.value > 0 ? groupingTotalStudents.value : 30
  let students = Array.from({ length: total }, (_, i) => i + 1)
  // 洗牌演算法 (Fisher-Yates Shuffle)
  for (let i = students.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [students[i], students[j]] = [students[j], students[i]];
  }
  
  const size = groupingPeoplePerGroup.value > 0 ? groupingPeoplePerGroup.value : 4
  const chunks = []
  
  if (groupingRemainderStrategy.value === 'distribute' && total % size !== 0 && total > size) {
    const numGroups = Math.floor(total / size)
    for (let i = 0; i < numGroups; i++) {
      chunks.push(students.slice(i * size, (i + 1) * size))
    }
    const remainders = students.slice(numGroups * size)
    remainders.forEach((student, idx) => {
      chunks[idx % numGroups].push(student)
    })
  } else {
    for (let i = 0; i < students.length; i += size) {
      chunks.push(students.slice(i, i + size))
    }
  }
  groupingResult.value = chunks
  playShuffleSound() // 播放完成音效
}

const applyToScoring = () => {
  savedGroups.value = groupingResult.value.map((members, idx) => ({
    id: idx + 1,
    name: `第 ${idx + 1} 組`,
    members: members,
    score: 0,
    animatingText: '',
    isOvertaking: false,
    isDragOver: false,
    isBombed: false
  }))
  alert('已成功套用至「分組計分」卡牌！')
  showDrawModal.value = false
}

const applyOrderToTimer = () => {
  savedGroups.value = orderResult.value.map((item, idx) => ({
    id: idx + 1,
    name: item,
    members: [],
    score: 0,
    animatingText: '',
    isOvertaking: false,
    isDragOver: false,
    isBombed: false
  }));
  currentGroupTimerIdx.value = 0;
  alert('已成功將順序匯入「報告計時」！');
  showDrawModal.value = false;
}

// --- 隨機順序邏輯 ---
const generateOrder = () => {
  let list = Array.from({ length: orderCount.value > 0 ? orderCount.value : 1 }, (_, i) => {
    return orderType.value === 'individual' ? `${i + 1} 號` : `第 ${i + 1} 組`
  })
  // 洗牌演算法 (Fisher-Yates Shuffle)
  for (let i = list.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [list[i], list[j]] = [list[j], list[i]];
  }
  orderResult.value = list
  playShuffleSound() // 播放完成音效
}

// --- 快速對目標加扣分邏輯 ---
const targetGroupNumber = ref(null)

const applyToolToTarget = (toolType) => {
  const targetId = Number(targetGroupNumber.value)
  if (!targetId || targetId <= 0) {
    alert('請先輸入目標組別的數字（例如：1）！')
    return
  }
  const target = savedGroups.value.find(g => g.id === targetId)
  if (!target) {
    alert(`找不到第 ${targetId} 組！請確認組別數字是否正確。`)
    return
  }

  if (toolType === 'envelope') {
     triggerScoreChange(target, 5)
  } else if (toolType === 'bomb') {
     triggerScoreChange(target, -5)
  }
  
  // 施放成功後自動清空輸入框，方便老師連續操作
  targetGroupNumber.value = null
}

const triggerScoreChange = (group, amount) => {
  const oldRank = sortedGroups.value.findIndex(g => g.id === group.id)
  group.score += amount
  
  group.animatingText = amount > 0 ? `+${amount}` : `${amount}`
  setTimeout(() => { group.animatingText = '' }, 800)

  if (amount > 0) {
    const newRank = sortedGroups.value.findIndex(g => g.id === group.id)
    if (newRank < oldRank) {
      group.isOvertaking = true
      setTimeout(() => { group.isOvertaking = false }, 1000)
    }
    confetti({
      particleCount: 100,
      spread: 120,
      origin: { x: 0.5, y: 0.4 },
      zIndex: 9999,
      colors: ['#ff3b30', '#ffcc00', '#ffffff'], // 紅包專屬：紅、金、白
    })
  } else {
    group.isBombed = true // 觸發震動特效
    setTimeout(() => { group.isBombed = false }, 400)
  }
}

// --- 分組計分分數控制 ---
const increaseScore = (group, event) => {
  // 紀錄加分前的名次
  const oldRank = sortedGroups.value.findIndex(g => g.id === group.id)
  
  group.score++

  group.animatingText = '+1'
  setTimeout(() => { group.animatingText = '' }, 800)

  // 計算加分後的新名次
  const newRank = sortedGroups.value.findIndex(g => g.id === group.id)
  if (newRank < oldRank) {
    group.isOvertaking = true // 觸發超越動畫
    setTimeout(() => { group.isOvertaking = false }, 1000)
  }

  // 全螢幕灑彩帶特效
  confetti({
    particleCount: 40, // 降低普通 +1 的彩帶數量，避免頻繁點擊造成網頁卡頓干擾感應
    spread: 120,
    origin: { x: 0.5, y: 0.4 }, // 從畫面中間偏上方噴灑，效果最華麗
    zIndex: 9999, // 確保彩帶飛舞在彈出視窗（Modal）的最上層，不會被遮擋
    colors: ['#0071e3', '#34c759', '#ffcc00', '#ffffff'],
  })
}

const decreaseScore = (group) => {
  group.score--
  group.animatingText = '-1'
  setTimeout(() => {
    group.animatingText = ''
  }, 800)
}

// --- 報告計時邏輯 ---
const currentTimerGroupText = computed(() => {
  if (savedGroups.value.length > 0 && currentGroupTimerIdx.value < savedGroups.value.length) {
    return savedGroups.value[currentGroupTimerIdx.value].name
  }
  return `第 ${currentGroupTimerIdx.value + 1} 組`
})

const nextTimerGroupText = computed(() => {
  if (savedGroups.value.length > 0) {
    if (currentGroupTimerIdx.value + 1 < savedGroups.value.length) return savedGroups.value[currentGroupTimerIdx.value + 1].name
    return '無'
  }
  return `第 ${currentGroupTimerIdx.value + 2} 組`
})

const formattedTimer = computed(() => {
  const m = Math.floor(timerRemainingSeconds.value / 60).toString().padStart(2, '0')
  const s = (timerRemainingSeconds.value % 60).toString().padStart(2, '0')
  return `${m}:${s}`
})

const circleCircumference = 2 * Math.PI * 150 // 圓周長
const timerDashoffset = computed(() => {
  const progress = timerRemainingSeconds.value / timerTotalSeconds.value
  return circleCircumference * (1 - progress)
})

// 共用的 AudioContext 避免超過瀏覽器限制，並解決被自動阻擋的問題
let sharedAudioCtx = null
const initAudio = () => {
  if (!sharedAudioCtx) {
    sharedAudioCtx = new (window.AudioContext || window.webkitAudioContext)()
  }
  if (sharedAudioCtx.state === 'suspended') {
    sharedAudioCtx.resume()
  }
  return sharedAudioCtx
}

// 透過 Web Audio API 產生提示音效 (無須外部音檔)
const playTone = (freq, duration, type = 'sine', isSustained = false) => {
  const ctx = initAudio()
  const osc = ctx.createOscillator()
  const gain = ctx.createGain()
  osc.type = type
  osc.frequency.setValueAtTime(freq, ctx.currentTime)
  gain.gain.setValueAtTime(1, ctx.currentTime)
  
  if (isSustained) {
    // 若為長音，音量維持到結束前 0.1 秒再淡出 (避免突然切斷的爆音)
    gain.gain.setValueAtTime(1, ctx.currentTime + duration - 0.1)
    gain.gain.linearRampToValueAtTime(0.001, ctx.currentTime + duration)
  } else {
    // 原本的指數衰減，適合短促的打擊音或提示音
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration)
  }
  
  osc.connect(gain)
  gain.connect(ctx.destination)
  osc.start()
  osc.stop(ctx.currentTime + duration)
}

const playWarningBeep = () => {
  // 倒數 1 分鐘：輕柔的雙短音 "嘟-嘟-"
  playTone(523.25, 0.15)
  setTimeout(() => playTone(523.25, 0.15), 250)
}

const playEndBeep = () => {
  // 時間到：經典電子錶提示音 "嘟嘟嘟嘟！嘟嘟嘟嘟！"
  const beepSequence = () => {
    playTone(783.99, 0.1)
    setTimeout(() => playTone(783.99, 0.1), 150)
    setTimeout(() => playTone(783.99, 0.1), 300)
    setTimeout(() => playTone(783.99, 0.15), 450)
  }
  
  beepSequence()
  // 隔 0.8 秒後再重複一次
  setTimeout(beepSequence, 800)
}

const playDrawTick = () => playTone(1500, 0.03, 'square')
const playDrawResult = () => {
  playTone(900, 0.1, 'triangle')
  setTimeout(() => playTone(1200, 0.2, 'triangle'), 100)
}
const playShuffleSound = () => {
  playTone(523.25, 0.1)
  setTimeout(() => playTone(659.25, 0.1), 100)
  setTimeout(() => playTone(783.99, 0.2), 200)
}

const tickTimer = () => {
  if (timerRemainingSeconds.value > 0) {
    timerRemainingSeconds.value--
    if (timerRemainingSeconds.value === 60) playWarningBeep()
  } else {
    pauseTimer()
    playEndBeep()
  }
}

const startTimer = () => {
  initAudio() // 在使用者點擊「開始」時立即解鎖瀏覽器的音效限制
  if (!isTimerRunning.value && timerRemainingSeconds.value > 0) {
    isTimerRunning.value = true
    timerIntervalObj = setInterval(tickTimer, 1000)
  }
}
const pauseTimer = () => {
  isTimerRunning.value = false
  if (timerIntervalObj) clearInterval(timerIntervalObj)
}
const resetTimer = () => {
  pauseTimer()
  timerRemainingSeconds.value = timerTotalSeconds.value
}
const setTimer = (mins) => { timerTotalSeconds.value = mins * 60; resetTimer() }
const applyCustomTimer = () => {
  const totalSecs = (customTimerMins.value || 0) * 60 + (customTimerSecs.value || 0)
  if (totalSecs > 0) {
    timerTotalSeconds.value = totalSecs
    resetTimer()
  }
}
const nextTimerGroup = () => { currentGroupTimerIdx.value++; resetTimer() }
const prevTimerGroup = () => { if (currentGroupTimerIdx.value > 0) { currentGroupTimerIdx.value--; resetTimer() } }
</script>

<template>
  <div class="app-container" :class="{ 'dark-mode': isDarkMode }">
    <!-- 頂部標題與下拉選單 -->
    <header class="header">
      <div 
        class="title-wrapper"
        @mouseenter="isDropdownVisible = true"
        @mouseleave="isDropdownVisible = false"
      >
        <h1 class="main-title">
          {{ title }} <span class="caret">▼</span>
        </h1>
        
        <!-- 下拉選單動畫過渡 -->
        <Transition name="fade">
          <ul v-show="isDropdownVisible" class="dropdown-menu">
            <li 
              v-for="(item, index) in dropdownItems" 
              :key="index"
              @click="selectTitle(item)"
              class="dropdown-item"
            >
              {{ item }}
            </li>
            <!-- 提供一個選項可以恢復原本的預設標題 -->
            <li @click="selectTitle('老師的小幫手')" class="dropdown-item default-item">
              老師的小幫手
            </li>
            <li @click="selectTitle('add_class')" class="dropdown-item add-class-item">
              ＋ 新增班級
            </li>
          </ul>
        </Transition>
      </div>
      
      <button class="theme-toggle-btn" @click="toggleDarkMode" title="切換深色/淺色模式">
        {{ isDarkMode ? '☀️' : '🌙' }}
      </button>
    </header>

    <!-- 下方四個卡牌區域 -->
    <main class="main-content">
      <div class="cards-container">
        <div v-for="(card, index) in cards" :key="index" class="card" @click="handleCardClick(card)">
          <div class="card-icon" :style="{ backgroundColor: card.color + '1A', color: card.color }">
            <svg viewBox="0 0 24 24" width="28" height="28" fill="currentColor">
              <path :d="card.icon" />
            </svg>
          </div>
          <h2 class="card-title">{{ card.name }}</h2>
        </div>
      </div>
    </main>

    <!-- 新增班級的彈出視窗 (Modal) -->
    <Transition name="fade">
      <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
        <div class="modal-content">
          <h2 class="modal-title">新增班級</h2>
          <div class="form-group">
            <label>班級名稱</label>
            <input v-model="newClassName" type="text" placeholder="例如：程式設計入門 B班" />
          </div>
          <div class="form-group">
            <label>學生名單</label>
            <textarea v-model="newClassStudents" placeholder="請貼上學生名單，建議每行一位學生..."></textarea>
          </div>
          <div class="modal-actions">
            <button class="btn-cancel" @click="showModal = false">取消</button>
            <button class="btn-submit" @click="submitNewClass">儲存班級</button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- 隨機抽籤的彈出視窗 (Modal) -->
    <Transition name="fade">
      <div v-if="showDrawModal" class="modal-overlay" @click.self="showDrawModal = false">
        <div class="modal-content draw-modal-content">
          <div class="modal-header">
            <h2 class="modal-title" style="margin: 0;">隨機抽籤</h2>
            <button class="btn-close" @click="showDrawModal = false">✕</button>
          </div>

          <!-- 抽籤設定區 -->
          <div class="segmented-control">
            <button :class="{ active: drawMode === 'seat' }" @click="drawMode = 'seat'">座號</button>
            <button :class="{ active: drawMode === 'group' }" @click="drawMode = 'group'">組別</button>
            <button :class="{ active: drawMode === 'randomGroup' }" @click="drawMode = 'randomGroup'">分組</button>
            <button :class="{ active: drawMode === 'order' }" @click="drawMode = 'order'">順序</button>
          </div>
          <div class="settings-row">
            <div v-if="drawMode === 'seat'" class="input-group">
              <input v-model.number="seatStart" type="number" min="1" /> <span>到</span> <input v-model.number="seatEnd" type="number" min="1" />
            </div>
            <div v-if="drawMode === 'group'" class="input-group">
              <span>總共組數</span> <input v-model.number="totalGroups" type="number" min="1" />
            </div>
            <div v-if="drawMode === 'randomGroup'" style="display: flex; flex-direction: column; gap: 0.8rem;">
              <div class="input-group">
                <span>總人數</span> <input v-model.number="groupingTotalStudents" type="number" min="1" />
                <span>每組人數</span> <input v-model.number="groupingPeoplePerGroup" type="number" min="1" />
              </div>
              <div class="input-group" v-if="showRemainderOptions">
                <label class="radio-label"><input type="radio" value="keep" v-model="groupingRemainderStrategy" /> 最後一組人較少</label>
                <label class="radio-label"><input type="radio" value="distribute" v-model="groupingRemainderStrategy" /> 將多出的人隨機塞入其他組</label>
              </div>
            </div>
            <div v-if="drawMode === 'order'" class="input-group">
              <label class="radio-label"><input type="radio" value="individual" v-model="orderType" /> 個人</label>
              <label class="radio-label"><input type="radio" value="group" v-model="orderType" /> 組別</label>
              <span style="margin-left: 0.5rem;">{{ orderType === 'individual' ? '總人數' : '總組數' }}</span>
              <input v-model.number="orderCount" type="number" min="1" />
            </div>
            
            <label class="toggle-switch" v-show="drawMode === 'seat' || drawMode === 'group'">
              <input type="checkbox" v-model="noReplacement" />
              <span class="slider"></span> 不重複抽籤
            </label>
          </div>

          <!-- 大字顯示與按鈕 (抽籤模式) -->
          <div v-if="drawMode === 'seat' || drawMode === 'group'" class="draw-display">
            <div class="result-text" :class="{ 'is-drawing': isDrawing }">{{ currentResult }}</div>
            <button class="btn-start" @click="startDraw" :disabled="isDrawing">開始抽籤</button>
          </div>

          <!-- 隨機分組結果顯示 -->
          <div v-else-if="drawMode === 'randomGroup'" class="grouping-display">
            <button class="btn-start" @click="generateGroups">開始隨機分組</button>
            
            <div v-if="groupingResult.length > 0" class="grouping-results">
               <div v-for="(members, idx) in groupingResult" :key="idx" class="group-result-card">
                 <h4 class="group-title">第 {{ idx + 1 }} 組</h4>
                 <p class="group-members">{{ members.join(', ') }}</p>
               </div>
            </div>
            <button v-if="groupingResult.length > 0" class="btn-apply" @click="applyToScoring">套用到「分組計分」</button>
          </div>

          <!-- 隨機順序結果顯示 -->
          <div v-else-if="drawMode === 'order'" class="order-display">
            <button class="btn-start" @click="generateOrder">產生順序</button>
            <div v-if="orderResult.length > 0" class="order-results">
               <div v-for="(item, idx) in orderResult" :key="idx" class="order-result-card">
                 <span class="order-rank">{{ idx + 1 }}</span>
                 <span class="order-item">{{ item }}</span>
               </div>
            </div>
            <button v-if="orderResult.length > 0" class="btn-apply" @click="applyOrderToTimer">匯入報告計時</button>
          </div>

          <!-- 歷史紀錄 (抽籤模式專屬) -->
          <div v-if="drawMode === 'seat' || drawMode === 'group'" class="history-section">
            <h3>抽籤紀錄 ({{ drawHistory.length }})</h3>
            <div class="history-list">
              <span v-for="(item, idx) in drawHistory" :key="idx" class="history-tag">{{ item }}</span>
            </div>
          </div>
        </div>
      </div>
    </Transition>

    <!-- 分組計分彈出視窗 (Modal) -->
    <Transition name="fade">
      <div v-if="showScoreModal" class="modal-overlay" @click.self="showScoreModal = false">
        <div class="modal-content score-modal-content">
          <div class="modal-header">
            <h2 class="modal-title" style="margin: 0;">分組計分</h2>
            <button class="btn-close" @click="showScoreModal = false">✕</button>
          </div>
          
          <TransitionGroup name="list" tag="div" class="score-grid">
            <div v-for="(group, index) in sortedGroups" :key="group.id" class="score-card" 
                 :class="{ 'is-overtaking': group.isOvertaking }">
              <div v-if="index < 3 && group.score > 0" class="rank-badge" :class="`rank-${index + 1}`">{{ ['🥇', '🥈', '🥉'][index] }}</div>
              <div class="score-group-name">{{ group.name }}</div>
              <div class="score-members" v-if="group.members.length">
                座號：{{ group.members.join(', ') }}
              </div>
              <div class="score-value-wrapper">
                <div class="score-value">{{ group.score }}</div>
                <div v-if="group.animatingText" class="damage-effect" :class="{ 'heal-effect': group.animatingText.startsWith('+') }">{{ group.animatingText }}</div>
              </div>
              <div class="score-actions">
                <button class="btn-score minus" @click.stop="decreaseScore(group)">-1</button>
                <button class="btn-score plus" @click.stop="increaseScore(group, $event)">+1</button>
              </div>
            </div>
          </TransitionGroup>
        </div>
      </div>
    </Transition>

    <!-- 報告計時彈出視窗 (Modal) -->
    <Transition name="fade">
      <div v-if="showTimerModal" class="modal-overlay" @click.self="showTimerModal = false; pauseTimer()">
        <div class="modal-content timer-modal-content">
          <div class="modal-header">
            <h2 class="modal-title" style="margin: 0;">報告計時</h2>
            <button class="btn-close" @click="showTimerModal = false; pauseTimer()">✕</button>
          </div>

          <!-- 組別提示 -->
          <div class="timer-group-info">
            <div class="group-pill current">目前：{{ currentTimerGroupText }}</div>
            <div class="group-pill next">下一組：{{ nextTimerGroupText }}</div>
          </div>

          <!-- 圓形進度條 -->
          <div class="timer-circle-container">
            <svg width="320" height="320" viewBox="0 0 320 320">
              <circle cx="160" cy="160" r="150" fill="none" stroke="#e5e5ea" stroke-width="14" />
              <circle cx="160" cy="160" r="150" fill="none" stroke="#0071e3" stroke-width="14" stroke-linecap="round" :stroke-dasharray="circleCircumference" :stroke-dashoffset="timerDashoffset" class="progress-circle" :class="{ 'time-warning': timerRemainingSeconds <= 60 && timerRemainingSeconds > 0, 'time-up': timerRemainingSeconds === 0 }" />
            </svg>
            <div class="timer-display" :class="{ 'time-warning-text': timerRemainingSeconds <= 60 && timerRemainingSeconds > 0, 'time-up-text': timerRemainingSeconds === 0 }">{{ formattedTimer }}</div>
          </div>

          <!-- 快速時間設定 -->
          <div class="timer-quick-set">
            <button @click="setTimer(5)">5 分鐘</button>
            <button @click="setTimer(10)">10 分鐘</button>
            <button @click="setTimer(15)">15 分鐘</button>
            <div class="custom-time">
              <input v-model.number="customTimerMins" type="number" min="0" /> 分
              <input v-model.number="customTimerSecs" type="number" min="0" max="59" /> 秒
              <button class="btn-custom-set" @click="applyCustomTimer">設定</button>
            </div>
          </div>

          <!-- 播放控制 -->
          <div class="timer-controls">
            <button class="btn-ctrl btn-prev" @click="prevTimerGroup" :disabled="currentGroupTimerIdx === 0">⏮ 上一組</button>
            <button v-if="!isTimerRunning" class="btn-ctrl main-ctrl start" @click="startTimer">▶ 開始</button><button v-else class="btn-ctrl main-ctrl pause" @click="pauseTimer">⏸ 暫停</button>
            <button class="btn-ctrl main-ctrl reset" @click="resetTimer">↺ 重置</button>
            <button class="btn-ctrl btn-next" @click="nextTimerGroup">下一組 ⏭</button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- 監考模式彈出視窗 (Modal) -->
    <Transition name="fade">
      <div v-if="showExamModal" class="modal-overlay" @click.self="showExamModal = false">
        <div class="modal-content exam-modal-content">
          <div class="modal-header">
            <h2 class="modal-title" style="margin: 0;">監考看板</h2>
            <div class="header-actions">
              <button class="btn-fullscreen" @click="toggleFullscreen">
                {{ isFullscreen ? '🗗 退出全螢幕' : '⛶ 進入全螢幕' }}
              </button>
              <button class="btn-close" @click="showExamModal = false">✕</button>
            </div>
          </div>

          <!-- 巨大的數位時鐘 -->
          <div class="exam-clock-container">
            <div class="exam-clock">{{ currentTime }}</div>
          </div>

          <!-- 考試資訊表 -->
          <div class="exam-info-section">
            <input v-model="examInfo.subject" type="text" class="inline-edit-input subject-input" placeholder="點此輸入科目名稱" />
            
            <div class="exam-details">
              <span class="detail-item">
                考試時間：<input v-model="examInfo.timeRange" type="text" class="inline-edit-input detail-input time-input" placeholder="例如：10:00 - 11:30" />
              </span>
              <span class="detail-item">
                監考老師：<input v-model="examInfo.invigilator" type="text" class="inline-edit-input detail-input" placeholder="點此輸入老師姓名" />
              </span>
            </div>
          </div>

          <!-- 應到/未到/實到 統計數據 -->
          <div class="exam-attendance-section">
            <div class="attendance-stats">
              <div class="stat-box expected">
                <div class="stat-label">應到人數</div>
                <div class="stat-value">
                  <input v-model.number="examExpectedCount" type="number" min="1" class="stat-input" />
                </div>
              </div>
              <div class="stat-box absent">
                <div class="stat-label">未到人數</div>
                <div class="stat-value">
                  <input v-model.number="displayAbsentCount" type="number" min="0" class="stat-input absent-input" />
                </div>
              </div>
              <div class="stat-box actual">
                <div class="stat-label">實到人數</div>
                <div class="stat-value">{{ examActualCount }}</div>
              </div>
            </div>

            <!-- 缺席勾選區 (下拉式) -->
            <div class="absent-selector-dropdown">
              <button class="btn-dropdown" @click="showAbsentDropdown = !showAbsentDropdown">
                {{ showAbsentDropdown ? '▲ 收起' : '▼ 展開' }}缺席座號勾選區 (已勾選: {{ examAbsentList.length }})
              </button>
              <Transition name="fade">
                <div v-show="showAbsentDropdown" class="dropdown-checkbox-list">
                  <label v-for="n in examExpectedCount" :key="n" class="dropdown-checkbox-label">
                    <input type="checkbox" :value="n" v-model="examAbsentList" />
                    <span>{{ n }}</span>
                  </label>
                </div>
              </Transition>
            </div>
          </div>

          <!-- 考場規則跑馬燈 -->
          <div class="exam-rules-section">
            <textarea 
              v-if="isEditingRules || !examInfo.rules" 
              v-model="examInfo.rules" 
              rows="2" 
              class="inline-edit-input rules-input" 
              placeholder="點此輸入考場規則... (輸入完畢點選畫面其他空白處，即可變為跑馬燈)"
              @blur="isEditingRules = false"
              @focus="isEditingRules = true"
            ></textarea>
            <div 
              v-else 
              class="marquee-container" 
              @click="isEditingRules = true"
              title="點擊以重新編輯規則"
            >
              <div class="marquee-content">⚠️ 考場規則：{{ examInfo.rules }}</div>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
/* 基礎設定 */
.app-container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
  min-height: 100vh;
  background-color: #fbfbfd;
  color: #1d1d1f;
  display: flex;
  flex-direction: column;
  position: relative;
}

/* 頂部標題區塊 */
.header {
  background-color: rgba(255, 255, 255, 0.85);
  backdrop-filter: saturate(180%) blur(20px);
  color: #1d1d1f;
  padding: 1.5rem 2rem;
  display: flex;
  justify-content: center;
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 0;
  z-index: 100;
  width: 100%;
  box-sizing: border-box;
}

/* 深色模式主題切換按鈕 */
.theme-toggle-btn {
  position: absolute;
  right: 2rem;
  top: 50%;
  transform: translateY(-50%);
  background: transparent;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  opacity: 0.8;
  transition: opacity 0.2s, transform 0.2s;
}

.theme-toggle-btn:hover {
  opacity: 1;
  transform: translateY(-50%) scale(1.1);
}

.title-wrapper {
  position: relative;
  cursor: pointer;
}

.main-title {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  letter-spacing: -0.02em;
}

.caret {
  font-size: 0.9rem;
  color: #86868b;
}

/* 下拉選單樣式 */
.dropdown-menu {
  position: absolute;
  top: calc(100% + 10px);
  left: 50%;
  transform: translateX(-50%);
  background: white;
  color: #1d1d1f;
  list-style: none;
  padding: 0.5rem;
  margin: 0;
  border-radius: 14px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.08), 0 1px 8px rgba(0,0,0,0.04);
  border: 1px solid rgba(0,0,0,0.04);
  width: 240px;
  z-index: 110;
}

.dropdown-item {
  padding: 0.8rem 1.2rem;
  text-align: left;
  font-weight: 400;
  border-radius: 8px;
  transition: background-color 0.2s, color 0.2s;
}

.dropdown-item:hover {
  background-color: #f5f5f7;
  color: #1d1d1f;
}

.default-item {
  border-top: 1px solid #eee;
  color: #888;
  font-size: 0.95em;
  margin-top: 0.3rem;
}

.add-class-item {
  color: #0071e3;
  font-weight: 500;
  border-top: 1px solid #eee;
  margin-top: 0.3rem;
}

.add-class-item:hover {
  background-color: #e8f2fc;
  color: #0077ed;
}

/* 下拉選單動畫 */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translate(-50%, -10px);
}

/* 響應式卡牌區域 */
.main-content {
  flex: 1; /* 佔滿扣除 header 後的所有剩餘高度 */
  display: flex;
  padding: 3rem 1.5rem;
  width: 100%;
  box-sizing: border-box;
}

.cards-container {
  width: 100%;
  max-width: 800px;
  margin: auto; /* 使用 auto 取代強制置中，確保長度超出版面時能正常往下捲動 */
  display: grid;
  /* 使用 auto-fit 與 minmax 讓卡牌隨著視窗寬度流暢地自動切換兩欄或單欄 */
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.8rem;
}

.card {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  background: linear-gradient(180deg, #ffffff 0%, #fcfcfc 100%);
  border-radius: 20px;
  padding: 1.8rem 1.8rem;
  box-shadow: 0 4px 15px rgba(0,0,0,0.03), 0 1px 3px rgba(0,0,0,0.02);
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
  cursor: pointer;
  border: 1px solid rgba(0,0,0,0.04);
}

.card-icon {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 56px;
  height: 56px;
  border-radius: 16px;
}

.card-title {
  margin: 0;
  font-size: 1.3rem;
  font-weight: 500;
  color: #1d1d1f;
}

.card:hover {
  transform: scale(1.02);
  box-shadow: 0 10px 24px rgba(0,0,0,0.06), 0 3px 8px rgba(0,0,0,0.04);
}

/* 彈出視窗 (Modal) 樣式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(5px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 999;
}

.modal-content {
  background: #ffffff;
  border-radius: 20px;
  padding: 2.5rem;
  width: 90%;
  max-width: 480px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.15);
  max-height: 90vh; /* 防止彈出視窗過長超出螢幕 */
  overflow-y: auto; /* 允許在視窗內部滑動捲動 */
}

.draw-modal-content {
  max-width: 540px;
  padding: 2rem;
}

.modal-title {
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
  font-weight: 600;
  color: #1d1d1f;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.btn-fullscreen {
  background: #e5f0ff;
  color: #0071e3;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.1s;
}

.btn-fullscreen:hover {
  background: #cce0ff;
}

.btn-close {
  background: #e5e5ea;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  cursor: pointer;
  color: #86868b;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.2s, color 0.2s;
}

.btn-close:hover {
  background: #d1d1d6;
  color: #1d1d1f;
}

.form-group {
  margin-bottom: 1.2rem;
}

.form-group label {
  display: block;
  font-size: 0.9rem;
  font-weight: 500;
  color: #86868b;
  margin-bottom: 0.5rem;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.8rem 1rem;
  border: 1px solid #d2d2d7;
  border-radius: 10px;
  font-size: 1rem;
  font-family: inherit;
  box-sizing: border-box;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #0071e3;
  box-shadow: 0 0 0 3px rgba(0, 113, 227, 0.2);
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 2rem;
}

.modal-actions button {
  padding: 0.7rem 1.4rem;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  border: none;
  transition: background-color 0.2s;
}

.btn-cancel {
  background-color: #e5e5ea;
  color: #1d1d1f;
}

.btn-cancel:hover {
  background-color: #d1d1d6;
}

.btn-submit {
  background-color: #0071e3;
  color: #ffffff;
}

.btn-submit:hover {
  background-color: #0077ed;
}

/* 隨機分組與分組計分專屬樣式 */
.grouping-display {
  background: rgba(0, 0, 0, 0.03);
  border-radius: 20px;
  padding: 2rem 1.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 1.5rem;
  box-shadow: inset 0 4px 12px rgba(0, 0, 0, 0.04);
  border: 1px solid rgba(0, 0, 0, 0.02);
}

.grouping-results {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
  gap: 1rem;
  width: 100%;
  margin-top: 1.5rem;
  max-height: 280px;
  overflow-y: auto;
  padding: 0.5rem;
}

.group-result-card {
  background: #ffffff;
  border-radius: 12px;
  padding: 1rem;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0,0,0,0.04);
  border: 1px solid rgba(0,0,0,0.02);
}

.group-title {
  margin: 0 0 0.5rem 0;
  font-size: 1rem;
  color: #1d1d1f;
  font-weight: 600;
}

.group-members {
  margin: 0;
  font-size: 0.9rem;
  color: #86868b;
  line-height: 1.4;
}

.btn-apply {
  background-color: #34c759;
  color: white;
  border: none;
  border-radius: 30px;
  padding: 0.8rem 2rem;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  margin-top: 1.5rem;
  transition: transform 0.1s, background-color 0.2s;
}

.btn-apply:active {
  transform: scale(0.95);
}

.btn-apply:hover {
  background-color: #32b353;
}

/* 隨機順序專屬樣式 */
.order-display {
  background: rgba(0, 0, 0, 0.03);
  border-radius: 20px;
  padding: 2rem 1.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 1.5rem;
  box-shadow: inset 0 4px 12px rgba(0, 0, 0, 0.04);
  border: 1px solid rgba(0, 0, 0, 0.02);
}

.order-results {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
  gap: 1rem;
  width: 100%;
  margin-top: 1.5rem;
  max-height: 280px;
  overflow-y: auto;
  padding: 0.5rem;
}

.order-result-card {
  background: #ffffff;
  border-radius: 12px;
  padding: 0.8rem;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 0.6rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.04);
  border: 1px solid rgba(0,0,0,0.02);
}

.order-rank {
  font-size: 0.9rem;
  font-weight: 700;
  color: #0071e3;
  background: #e5f0ff;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  flex-shrink: 0;
}

.order-item {
  font-size: 1rem;
  font-weight: 600;
  color: #1d1d1f;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  cursor: pointer;
  font-weight: 500;
}

.radio-label input[type="radio"] {
  appearance: none;
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 2px solid #d2d2d7;
  background-color: white;
  margin: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.radio-label input[type="radio"]::before {
  content: "";
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background-color: #0071e3;
  transform: scale(0);
  transition: transform 0.15s ease-in-out;
}

.radio-label input[type="radio"]:checked {
  border-color: #0071e3;
}

.radio-label input[type="radio"]:checked::before {
  transform: scale(1);
}

/* 分組計分 Modal 專屬樣式 */
.score-modal-content {
  max-width: 800px;
  padding: 2.5rem;
}

.score-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1.5rem;
  max-height: 65vh;
  overflow-y: auto;
  padding: 0.5rem;
}

.score-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 1.5rem;
  text-align: center;
  box-shadow: 0 8px 24px rgba(0,0,0,0.06);
  border: 1px solid rgba(0,0,0,0.04);
  display: flex;
  flex-direction: column;
  position: relative;
}

.score-group-name {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1d1d1f;
  margin-bottom: 0.3rem;
}

.score-members {
  font-size: 0.85rem;
  color: #86868b;
  margin-bottom: 1rem;
  min-height: 2.8em;
}

.score-value {
  font-size: 3.5rem;
  font-weight: 700;
  color: #0071e3;
  line-height: 1;
}

.score-value-wrapper {
  position: relative;
  margin-bottom: 1rem;
}

.damage-effect {
  position: absolute;
  top: 50%;
  left: 50%;
  font-size: 3rem;
  font-weight: 700;
  color: #d93025;
  text-shadow: 0 0 4px rgba(255, 255, 255, 0.5);
  pointer-events: none;
  animation: float-and-fade 0.6s ease-out forwards;
}

@keyframes float-and-fade {
  from {
    transform: translate(-50%, -50%) scale(1);
    opacity: 1;
  }
  to {
    transform: translate(-50%, -150%) scale(1.2);
    opacity: 0;
  }
}

.score-actions {
  display: flex;
  gap: 0.8rem;
  margin-top: auto;
}

.btn-score {
  flex: 1;
  border: none;
  border-radius: 12px;
  padding: 0.8rem;
  font-size: 1.2rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.1s;
}

.btn-score:active {
  transform: scale(0.95);
}

.btn-score.minus {
  background-color: #fcebeb;
  color: #d93025;
}

.btn-score.minus:hover {
  background-color: #f7d4d4;
}

.btn-score.plus {
  background-color: #e5f0ff;
  color: #0071e3;
}

.btn-score.plus:hover {
  background-color: #cce0ff;
}

.rank-badge {
  position: absolute;
  top: -12px;
  left: -12px;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.8rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
  border: 3px solid white;
  z-index: 5;
}

.rank-badge.rank-1 { background: linear-gradient(45deg, #FFD700, #FFA500); }
.rank-badge.rank-2 { background: linear-gradient(45deg, #C0C0C0, #A9A9A9); }
.rank-badge.rank-3 { background: linear-gradient(45deg, #CD7F32, #A0522D); }


/* 報告計時專屬樣式 */
.timer-modal-content {
  max-width: 600px;
  text-align: center;
}

.timer-group-info {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.group-pill {
  padding: 0.6rem 1.2rem;
  border-radius: 20px;
  font-weight: 600;
  font-size: 1rem;
}

.group-pill.current { background: #e5f0ff; color: #0071e3; }
.group-pill.next { background: #f5f5f7; color: #86868b; }

.timer-circle-container {
  position: relative;
  width: 320px;
  height: 320px;
  margin: 1rem auto 2.5rem;
}

.progress-circle {
  transform: rotate(-90deg);
  transform-origin: 50% 50%;
  transition: stroke-dashoffset 1s linear, stroke 0.3s ease;
}

.progress-circle.time-warning { stroke: #ff9500; }
.progress-circle.time-up { stroke: #ff3b30; }

.timer-display {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 5rem;
  font-weight: 700;
  color: #1d1d1f;
  font-variant-numeric: tabular-nums;
  transition: color 0.3s;
}

.time-warning-text { color: #ff9500; }
.time-up-text { color: #ff3b30; }

.timer-quick-set {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 0.8rem;
  margin-bottom: 2rem;
}

.timer-quick-set button {
  background: #f0f4f8;
  border: none;
  padding: 0.7rem 1.2rem;
  border-radius: 12px;
  font-weight: 600;
  color: #0071e3;
  cursor: pointer;
  transition: background 0.2s;
}

.timer-quick-set button:hover { background: #e0ebf5; }
.custom-time { display: flex; align-items: center; gap: 0.4rem; background: #f5f5f7; padding: 0.4rem 0.6rem; border-radius: 12px; }
.custom-time input { width: 50px; border: 1px solid #d2d2d7; border-radius: 8px; text-align: center; padding: 0.3rem; font-size: 1rem; }
.custom-time .btn-custom-set { background: #e5e5ea; color: #1d1d1f; }
.custom-time .btn-custom-set:hover { background: #d1d1d6; }

.timer-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 0.8rem;
}
.btn-ctrl {
  border: none;
  background: #f5f5f7;
  color: #1d1d1f;
  padding: 0 1.2rem;
  height: 60px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  white-space: nowrap;
  flex-direction: row;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.1s, background 0.2s;
}
.btn-ctrl:active { transform: scale(0.95); }
.btn-ctrl:disabled { opacity: 0.5; cursor: not-allowed; }
.main-ctrl { font-size: 1.2rem; padding: 0 1.8rem; border-radius: 16px; }
.main-ctrl.start { background: #34c759; color: white; box-shadow: 0 4px 12px rgba(52,199,89,0.3); }
.main-ctrl.start:hover { background: #32b353; }
.main-ctrl.pause { background: #ffcc00; color: white; box-shadow: 0 4px 12px rgba(255,204,0,0.3); }
.main-ctrl.pause:hover { background: #e6b800; }
.main-ctrl.reset { background: #ff3b30; color: white; }
.main-ctrl.reset:hover { background: #e6352b; }
.btn-prev, .btn-next { font-size: 0.95rem; }

/* 監考模式專屬樣式 */
.exam-modal-content {
  max-width: 900px;
  padding: 2.5rem;
}

.exam-clock-container {
  height: 40vh;
  min-height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #111113;
  border-radius: 20px;
  padding: 1rem;
  margin-bottom: 2rem;
  box-shadow: inset 0 0 30px rgba(0,0,0,0.8);
}

.exam-clock {
  font-size: clamp(5rem, 12vw, 9.5rem);
  font-weight: 700;
  color: #00ffcc;
  font-family: 'SF Mono', 'Menlo', 'Monaco', 'Courier New', monospace;
  letter-spacing: 0.05em;
  line-height: 1;
  text-shadow: 0 0 20px rgba(0, 255, 204, 0.4), 0 0 40px rgba(0, 255, 204, 0.2);
}

.exam-info-section {
  text-align: center;
  margin-bottom: 2rem;
}

/* 行內編輯樣式 (無干擾體驗) */
.inline-edit-input {
  background: transparent;
  border: 2px dashed rgba(0, 113, 227, 0.3);
  border-radius: 8px;
  font-family: inherit;
  color: #1d1d1f;
  transition: all 0.2s ease;
  box-sizing: border-box;
  text-align: center;
}

.inline-edit-input::placeholder {
  color: rgba(0, 0, 0, 0.3);
}

.inline-edit-input:focus,
.inline-edit-input:not(:placeholder-shown) {
  border-color: transparent;
  outline: none;
}

.inline-edit-input:focus {
  background: rgba(0, 113, 227, 0.05);
}

.subject-input {
  width: 100%;
  font-size: 1.8rem;
  font-weight: 700;
  margin-bottom: 1rem;
  padding: 0.5rem;
}

.exam-details {
  display: flex;
  justify-content: center;
  flex-wrap: wrap; /* 手機版螢幕較窄時允許自動換行 */
  gap: 2rem;
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
  color: #86868b;
  font-weight: 500;
}

.detail-input {
  font-size: 1.3rem;
  width: 200px;
  padding: 0.2rem;
  font-weight: 600;
  color: #1d1d1f;
}

.time-input {
  width: 220px;
}

.rules-input {
  width: 100%;
  font-size: 1.1rem;
  line-height: 1.6;
  padding: 1rem;
  resize: none;
  text-align: center;
  background: rgba(0,0,0,0.02);
}

.attendance-stats {
  display: flex;
  flex-wrap: wrap; /* 手機版允許統計方塊自動換行 */
  gap: 1rem;
  margin-bottom: 1rem;
  margin-top: 1rem;
}

.stat-box {
  flex: 1;
  border-radius: 16px;
  padding: 1rem;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0,0,0,0.04);
}

.stat-box.expected { background: #f0f4f8; color: #0071e3; border: 1px solid #d0e2f3; }
.stat-box.absent { background: #fdf2f2; color: #d93025; border: 1px solid #fad2d2; }
.stat-box.actual { background: #f0f9f2; color: #34c759; border: 1px solid #d1eed8; }

.stat-label {
  font-size: 0.95rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.stat-value {
  font-size: 2.5rem;
  font-weight: 700;
  line-height: 1;
}

.stat-input {
  width: 100%;
  font-size: 2.5rem;
  font-weight: 700;
  color: inherit;
  background: transparent;
  border: none;
  text-align: center;
  padding: 0;
  outline: none;
}

.stat-input:focus {
  background: rgba(0,0,0,0.05);
  border-radius: 12px;
}

.absent-selector-dropdown {
  position: relative;
  text-align: center;
}

.btn-dropdown {
  background: #f0f4f8;
  color: #0071e3;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-dropdown:hover {
  background: #e0ebf5;
}

.dropdown-checkbox-list {
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  border: 1px solid #e5e5ea;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 1rem;
  max-height: 220px;
  overflow-y: auto;
  z-index: 10;
  margin-top: 0.8rem;
  width: 100%;
  max-width: 400px;
}

.dropdown-checkbox-label {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 1rem;
  color: #1d1d1f;
  cursor: pointer;
}

/* 跑馬燈相關樣式 */
.exam-rules-section {
  margin-top: 1.5rem;
  width: 100%;
}

.marquee-container {
  width: 100%;
  overflow: hidden;
  white-space: nowrap;
  background: #fdf2f2;
  border: 1px solid #fad2d2;
  padding: 1rem 0;
  border-radius: 12px;
  cursor: pointer;
  box-sizing: border-box;
  transition: transform 0.2s;
}

.marquee-container:hover {
  transform: scale(1.01);
}

.marquee-content {
  display: inline-block;
  padding-left: 100%;
  animation: marquee 15s linear infinite;
  font-size: 1.25rem;
  font-weight: 600;
  color: #d93025;
}

@keyframes marquee {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-100%); }
}

/* 抽籤專屬樣式 */
.segmented-control {
  display: flex;
  background-color: #e5e5ea;
  border-radius: 10px;
  padding: 3px;
  margin-bottom: 1.2rem;
}

.segmented-control button {
  flex: 1;
  padding: 8px 0;
  border: none;
  background: transparent;
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 500;
  color: #1d1d1f;
  cursor: pointer;
  transition: all 0.2s;
}

.segmented-control button.active {
  background-color: #ffffff;
  box-shadow: 0 2px 4px rgba(0,0,0,0.08), 0 1px 2px rgba(0,0,0,0.04);
}

.settings-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1.5rem;
  gap: 1rem;
  flex-wrap: wrap;
}

.input-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.95rem;
  color: #1d1d1f;
}

.input-group input {
  width: 76px;
  padding: 0.6rem 0.5rem;
  border: none;
  background-color: #f0f4f8;
  border-radius: 12px;
  text-align: center;
  font-size: 1.05rem;
  font-weight: 600;
  color: #1d1d1f;
  transition: background-color 0.2s, box-shadow 0.2s;
}

.input-group input:focus {
  background-color: #e5f0ff;
  box-shadow: 0 0 0 2px rgba(0, 113, 227, 0.3);
  outline: none;
}

.toggle-switch {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  font-size: 0.95rem;
  color: #1d1d1f;
}

.toggle-switch input {
  display: none;
}

.slider {
  position: relative;
  width: 44px;
  height: 24px;
  background-color: #e5e5ea;
  border-radius: 24px;
  transition: 0.3s;
}

.slider::before {
  content: "";
  position: absolute;
  height: 20px;
  width: 20px;
  left: 2px;
  bottom: 2px;
  background-color: white;
  border-radius: 50%;
  transition: 0.3s;
  box-shadow: 0 2px 4px rgba(0,0,0,0.15);
}

.toggle-switch input:checked + .slider {
  background-color: #34c759;
}

.toggle-switch input:checked + .slider::before {
  transform: translateX(20px);
}

.draw-display {
  display: flex;
  flex-direction: column;
  align-items: center;
  background: rgba(0, 0, 0, 0.03);
  border-radius: 20px;
  padding: 2.5rem 1rem;
  margin-bottom: 1.5rem;
  box-shadow: inset 0 4px 12px rgba(0, 0, 0, 0.04);
  border: 1px solid rgba(0, 0, 0, 0.02);
}

.result-text {
  font-size: 4.5rem;
  font-weight: 700;
  color: #1d1d1f;
  margin-bottom: 2rem;
  min-height: 90px;
  display: flex;
  align-items: center;
  letter-spacing: -0.04em;
}

.result-text.is-drawing {
  color: #86868b;
  transform: scale(0.98);
}

.btn-start {
  background: linear-gradient(135deg, #0071e3, #005bb5);
  color: white;
  border: none;
  border-radius: 16px;
  padding: 1.2rem 4rem;
  font-size: 1.3rem;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 4px 15px rgba(0, 113, 227, 0.3);
  transition: transform 0.1s, box-shadow 0.2s;
}

.btn-start:hover:not(:disabled) {
  box-shadow: 0 6px 20px rgba(0, 113, 227, 0.5);
}

.btn-start:active {
  transform: scale(0.95);
}

.btn-start:disabled {
  background: #a1c6ea;
  box-shadow: none;
  cursor: not-allowed;
  transform: none;
}

.history-section h3 {
  font-size: 0.95rem;
  color: #86868b;
  margin-top: 0;
  margin-bottom: 0.8rem;
  font-weight: 500;
}

.history-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  max-height: 120px;
  overflow-y: auto;
}

.history-tag {
  background: #f5f5f7;
  border: 1px solid #e5e5ea;
  padding: 0.4rem 0.8rem;
  border-radius: 12px;
  font-size: 0.9rem;
  color: #1d1d1f;
}

/* 針對小螢幕的手機版調整 */
@media (max-width: 768px) {
  .cards-container {
    /* 手機上變回垂直單欄 */
    grid-template-columns: 1fr;
  }
}

/* --- 監考模式全螢幕覆蓋 --- */
.exam-modal-content.is-fullscreen {
  max-width: 100vw !important;
  max-height: 100vh !important;
  width: 100vw;
  height: 100vh;
  border-radius: 0;
  margin: 0;
  padding: 3rem 5vw;
  display: flex;
  flex-direction: column;
}

.exam-modal-content.is-fullscreen .exam-clock-container {
  flex: 1; /* 讓時鐘佔滿剩餘高度 */
}

.exam-modal-content.is-fullscreen .exam-clock {
  font-size: clamp(8rem, 15vw, 18rem); /* 全螢幕時字體更大更震撼 */
}

/* --- 深色模式樣式覆蓋 --- */
.app-container.dark-mode {
  background-color: #000000;
  color: #f5f5f7;
}

.dark-mode .header {
  background-color: rgba(28, 28, 30, 0.85);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  color: #f5f5f7;
}

.dark-mode .card,
.dark-mode .modal-content,
.dark-mode .dropdown-menu,
.dark-mode .score-card,
.dark-mode .order-result-card,
.dark-mode .group-result-card,
.dark-mode .dropdown-checkbox-list {
  background: #1c1c1e;
  border-color: rgba(255, 255, 255, 0.1);
  color: #f5f5f7;
}

.dark-mode .card {
  background: linear-gradient(180deg, #1c1c1e 0%, #151516 100%);
}

.dark-mode .card-title,
.dark-mode .modal-title,
.dark-mode .score-group-name,
.dark-mode .order-item,
.dark-mode .group-title,
.dark-mode .main-title,
.dark-mode .detail-input,
.dark-mode .input-group,
.dark-mode .subject-input,
.dark-mode .toggle-switch,
.dark-mode .form-group label {
  color: #f5f5f7;
}

.dark-mode .dropdown-item:hover,
.dark-mode .add-class-item:hover {
  background-color: #2c2c2e;
}

.dark-mode .input-group input,
.dark-mode .form-group input,
.dark-mode .form-group textarea,
.dark-mode .rules-input,
.dark-mode .stat-input:focus {
  background-color: #2c2c2e;
  color: #f5f5f7;
}

.dark-mode .btn-close,
.dark-mode .btn-cancel,
.dark-mode .btn-dropdown,
.dark-mode .custom-time .btn-custom-set,
.dark-mode .btn-ctrl:not(.main-ctrl),
.dark-mode .timer-quick-set button,
.dark-mode .history-tag,
.dark-mode .group-pill.next {
  background-color: #2c2c2e;
  color: #f5f5f7;
}

.dark-mode .btn-close:hover,
.dark-mode .btn-cancel:hover,
.dark-mode .btn-ctrl:not(.main-ctrl):hover,
.dark-mode .btn-dropdown:hover {
  background-color: #3a3a3c;
}

.dark-mode .draw-display,
.dark-mode .grouping-display,
.dark-mode .order-display,
.dark-mode .custom-time,
.dark-mode .stat-box.expected,
.dark-mode .segmented-control,
.dark-mode .slider {
  background: #2c2c2e;
  border-color: rgba(255, 255, 255, 0.05);
}

.dark-mode .segmented-control button {
  color: #a1a1a6;
}

.dark-mode .segmented-control button.active {
  background-color: #48484a;
  color: #f5f5f7;
}

.dark-mode .result-text,
.dark-mode .timer-display,
.dark-mode .dropdown-checkbox-label {
  color: #f5f5f7;
}

.dark-mode .radio-label input[type="radio"] {
  background-color: #2c2c2e;
  border-color: #555;
}

.dark-mode .radio-label input[type="radio"]:checked {
  border-color: #66b3ff;
}

.dark-mode .radio-label input[type="radio"]:checked::before {
  background-color: #66b3ff;
}

.dark-mode .stat-box.absent,
.dark-mode .marquee-container,
.dark-mode .btn-score.minus {
  background: #3b1c1c;
  border-color: #5c2a2a;
}

.dark-mode .stat-box.actual {
  background: #1c3b22;
  border-color: #2a5c34;
}

.dark-mode .timer-circle-container circle[stroke="#e5e5ea"] {
  stroke: #2c2c2e;
}

.dark-mode .marquee-content,
.dark-mode .damage-effect,
.dark-mode .btn-score.minus {
  color: #ff6b6b;
}

.dark-mode .btn-score.plus,
.dark-mode .group-pill.current,
.dark-mode .order-rank {
  background: #1a2a40;
  color: #66b3ff;
}

.dark-mode .btn-score.plus:hover {
  background-color: #264066;
}
</style>

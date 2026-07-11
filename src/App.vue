<template>
  <div
    class="bg-transition"
    :style="{ backgroundColor: currentColor, width: '100vw', height: '100vh', position: 'fixed', top: 0, left: 0 }"
    @click="handleScreenClick"
    @mousemove="handleMouseMove"
    @touchstart="handleTouch"
  >
    <!-- Current color indicator (top-right, subtle) -->
    <div
      v-show="showControls"
      class="fixed top-4 right-4 z-50"
      style="transition: opacity 0.3s ease"
    >
      <div class="glass-panel rounded-2xl px-4 py-3 flex items-center gap-3">
        <div
          class="w-8 h-8 rounded-lg border-2 border-white/30"
          :style="{ backgroundColor: currentColor }"
        ></div>
        <span class="text-white/80 font-mono text-sm font-semibold tracking-wide">
          {{ currentColor.toUpperCase() }}
        </span>
      </div>
    </div>

    <!-- Toggle button to show/hide controls -->
    <button
      class="toggle-btn"
      :class="{ 'panel-open': showPanel }"
      :style="showPanel ? { bottom: panelHeight + 12 + 'px' } : {}"
      @click.stop="togglePanel"
      :title="showPanel ? 'Hide color palette' : 'Show color palette'"
    >
      <span v-if="!showPanel">🎨</span>
      <span v-else>✕</span>
    </button>

    <!-- Footer Control Panel -->
    <div
      class="footer-panel glass-panel"
      :class="showPanel ? 'visible-panel' : 'hidden-panel'"
      ref="footerPanel"
    >
      <div class="px-4 pt-4 pb-2">
        <!-- Quick Colors Section -->
        <div class="section-label">Quick Colors</div>
        <div class="color-palette-scroll flex gap-3 overflow-x-auto pb-3" style="-webkit-overflow-scrolling: touch;">
          <div
            v-for="color in quickColors"
            :key="color.hex"
            class="color-swatch-wrapper"
          >
            <div
              class="color-swatch"
              :class="{ active: currentColor === color.hex }"
              :style="{ backgroundColor: color.hex }"
              @click.stop="selectColor(color.hex)"
              :title="color.name"
            ></div>
            <span class="color-name">{{ color.name }}</span>
          </div>
        </div>
      </div>

      <!-- Divider -->
      <div class="border-t border-white/10 mx-4"></div>

      <!-- Hex Input & Full Palette Toggle -->
      <div class="px-4 py-3 flex items-center gap-3 flex-wrap">
        <div class="flex items-center gap-2">
          <span class="text-white/50 text-sm font-bold">#</span>
          <input
            type="text"
            class="hex-input"
            v-model="hexInput"
            placeholder="FF5733"
            maxlength="6"
            @keyup.enter="applyHexColor"
            @click.stop
          />
          <button class="apply-btn" @click.stop="applyHexColor">Apply</button>
        </div>

        <div class="flex-1"></div>

        <!-- Native color picker -->
        <div class="relative" @click.stop>
          <input
            type="color"
            :value="currentColor"
            @input="onNativeColorPick"
            class="w-10 h-10 rounded-lg cursor-pointer border-2 border-white/30"
            style="padding: 0; -webkit-appearance: none; appearance: none;"
            title="Pick any color"
          />
        </div>

        <!-- Expand to full color grid -->
        <button class="expand-btn" @click.stop="toggleFullGrid">
          <span>🎯</span>
          <span>All Colors</span>
        </button>
      </div>
    </div>

    <!-- Full Color Grid Overlay -->
    <div
      class="color-grid-overlay"
      :class="showFullGrid ? 'visible-overlay' : 'hidden-overlay'"
      @click.stop
    >
      <div class="grid-header">
        <span class="grid-title">🎨 Full Color Palette</span>
        <button class="close-grid-btn" @click.stop="toggleFullGrid">✕</button>
      </div>

      <!-- Search/Filter -->
      <div class="px-4 py-2">
        <input
          type="text"
          class="hex-input w-full"
          style="width: 100%;"
          v-model="gridSearch"
          placeholder="Search color name or hex..."
          @click.stop
        />
      </div>

      <!-- Color Grid -->
      <div class="color-grid">
        <div
          v-for="color in filteredGridColors"
          :key="color.hex"
          class="grid-swatch"
          :style="{ backgroundColor: color.hex }"
          :class="{ 'border-white': currentColor === color.hex }"
          @click.stop="selectColorAndClose(color.hex)"
          :title="color.name + ' (' + color.hex + ')'"
        ></div>
      </div>
    </div>

    <!-- Keyboard shortcut hint (shows briefly on load) -->
    <div
      v-show="showHint"
      class="fixed bottom-24 left-1/2 z-50"
      style="transform: translateX(-50%); transition: opacity 0.5s ease;"
    >
      <div class="glass-panel rounded-xl px-5 py-3 text-white/60 text-xs text-center whitespace-nowrap">
        Tap screen or press <kbd class="bg-white/10 px-2 py-1 rounded text-white/80 font-mono">Space</kbd> to toggle controls
      </div>
    </div>
  </div>
</template>

<script>
// Comprehensive color palette
const QUICK_COLORS = [
  { name: 'Pure White', hex: '#FFFFFF' },
  { name: 'Warm White', hex: '#FFF5E1' },
  { name: 'Cool White', hex: '#F0F8FF' },
  { name: 'Red', hex: '#FF0000' },
  { name: 'Crimson', hex: '#DC143C' },
  { name: 'Orange Red', hex: '#FF4500' },
  { name: 'Orange', hex: '#FF8C00' },
  { name: 'Amber', hex: '#FFBF00' },
  { name: 'Yellow', hex: '#FFD700' },
  { name: 'Lime', hex: '#7FFF00' },
  { name: 'Green', hex: '#00FF00' },
  { name: 'Emerald', hex: '#50C878' },
  { name: 'Teal', hex: '#008080' },
  { name: 'Cyan', hex: '#00FFFF' },
  { name: 'Sky Blue', hex: '#87CEEB' },
  { name: 'Blue', hex: '#0000FF' },
  { name: 'Royal Blue', hex: '#4169E1' },
  { name: 'Indigo', hex: '#4B0082' },
  { name: 'Purple', hex: '#8B00FF' },
  { name: 'Violet', hex: '#EE82EE' },
  { name: 'Magenta', hex: '#FF00FF' },
  { name: 'Hot Pink', hex: '#FF69B4' },
  { name: 'Pink', hex: '#FFB6C1' },
  { name: 'Peach', hex: '#FFDAB9' },
  { name: 'Coral', hex: '#FF7F50' },
  { name: 'Salmon', hex: '#FA8072' },
  { name: 'Brown', hex: '#8B4513' },
  { name: 'Maroon', hex: '#800000' },
  { name: 'Navy', hex: '#000080' },
  { name: 'Black', hex: '#000000' },
]

// Generate a comprehensive grid of colors
function generateFullPalette() {
  const colors = []
  
  // Grayscale
  for (let i = 0; i <= 255; i += 17) {
    const hex = i.toString(16).padStart(2, '0')
    const val = Math.round((i / 255) * 100)
    colors.push({ name: `Gray ${val}%`, hex: `#${hex}${hex}${hex}` })
  }

  // Full spectrum - hues
  const saturations = [100, 75, 50]
  const lightnesses = [25, 35, 45, 50, 60, 70, 80]

  for (let h = 0; h < 360; h += 10) {
    for (const s of saturations) {
      for (const l of lightnesses) {
        const hex = hslToHex(h, s, l)
        const name = getHueName(h) + ` S${s} L${l}`
        colors.push({ name, hex })
      }
    }
  }

  return colors
}

function hslToHex(h, s, l) {
  s /= 100
  l /= 100
  const a = s * Math.min(l, 1 - l)
  const f = (n) => {
    const k = (n + h / 30) % 12
    const color = l - a * Math.max(Math.min(k - 3, 9 - k, 1), -1)
    return Math.round(255 * color).toString(16).padStart(2, '0')
  }
  return `#${f(0)}${f(8)}${f(4)}`
}

function getHueName(h) {
  if (h < 15) return 'Red'
  if (h < 40) return 'Orange'
  if (h < 65) return 'Yellow'
  if (h < 80) return 'Yellow-Green'
  if (h < 150) return 'Green'
  if (h < 180) return 'Cyan'
  if (h < 250) return 'Blue'
  if (h < 290) return 'Purple'
  if (h < 330) return 'Pink'
  return 'Red'
}

const FULL_PALETTE = generateFullPalette()

export default {
  name: 'App',
  data() {
    return {
      currentColor: '#000000',
      showPanel: false,
      showFullGrid: false,
      showControls: false,
      showHint: true,
      hexInput: '',
      gridSearch: '',
      quickColors: QUICK_COLORS,
      fullPalette: FULL_PALETTE,
      panelHeight: 160,
      hideTimeout: null,
      hintTimeout: null,
    }
  },
  computed: {
    filteredGridColors() {
      if (!this.gridSearch) return this.fullPalette
      const q = this.gridSearch.toLowerCase().replace('#', '')
      return this.fullPalette.filter(
        (c) =>
          c.name.toLowerCase().includes(q) ||
          c.hex.toLowerCase().replace('#', '').includes(q)
      )
    },
  },
  methods: {
    selectColor(hex) {
      this.currentColor = hex
      this.hexInput = hex.replace('#', '')
      document.title = `🎨 ${hex} — Illumination`
      try { localStorage.setItem('illumination-color', hex) } catch (e) { /* old browsers */ }
    },
    selectColorAndClose(hex) {
      this.selectColor(hex)
      this.showFullGrid = false
    },
    applyHexColor() {
      let hex = this.hexInput.replace('#', '').trim()
      if (hex.length === 3) {
        hex = hex[0] + hex[0] + hex[1] + hex[1] + hex[2] + hex[2]
      }
      if (/^[0-9A-Fa-f]{6}$/.test(hex)) {
        this.selectColor('#' + hex.toUpperCase())
      }
    },
    onNativeColorPick(e) {
      this.selectColor(e.target.value.toUpperCase())
    },
    togglePanel() {
      this.showPanel = !this.showPanel
      this.showControls = this.showPanel
      this.updateBodyCursor()
      if (this.showPanel) {
        this.$nextTick(() => {
          if (this.$refs.footerPanel) {
            this.panelHeight = this.$refs.footerPanel.offsetHeight
          }
        })
      }
    },
    toggleFullGrid() {
      this.showFullGrid = !this.showFullGrid
      if (this.showFullGrid) {
        this.gridSearch = ''
      }
    },
    handleScreenClick() {
      if (this.showFullGrid) {
        this.showFullGrid = false
        return
      }
      // Don't toggle on screen click - use the button instead
    },
    handleMouseMove() {
      this.showControls = true
      this.updateBodyCursor()
      clearTimeout(this.hideTimeout)
      if (!this.showPanel && !this.showFullGrid) {
        this.hideTimeout = setTimeout(() => {
          this.showControls = false
          this.updateBodyCursor()
        }, 3000)
      }
    },
    handleTouch() {
      this.showControls = true
      this.updateBodyCursor()
      clearTimeout(this.hideTimeout)
      this.hideTimeout = setTimeout(() => {
        if (!this.showPanel && !this.showFullGrid) {
          this.showControls = false
          this.updateBodyCursor()
        }
      }, 5000)
    },
    updateBodyCursor() {
      if (this.showControls || this.showPanel || this.showFullGrid) {
        document.body.classList.add('controls-visible')
      } else {
        document.body.classList.remove('controls-visible')
      }
    },
    handleKeydown(e) {
      // Space toggles panel
      if (e.code === 'Space' || e.key === ' ') {
        e.preventDefault()
        this.togglePanel()
      }
      // Escape closes overlays
      if (e.key === 'Escape') {
        if (this.showFullGrid) {
          this.showFullGrid = false
        } else if (this.showPanel) {
          this.showPanel = false
          this.showControls = false
          this.updateBodyCursor()
        }
      }
      // Number keys 1-9 for quick colors
      const num = parseInt(e.key)
      if (num >= 1 && num <= 9 && num <= this.quickColors.length) {
        this.selectColor(this.quickColors[num - 1].hex)
      }
    },
  },
  mounted() {
    window.addEventListener('keydown', this.handleKeydown)
    
    // Show hint for 4 seconds then fade
    this.hintTimeout = setTimeout(() => {
      this.showHint = false
    }, 4000)

    // Restore last used color or default to black
    let savedColor = null
    try { savedColor = localStorage.getItem('illumination-color') } catch (e) { /* old browsers */ }
    if (savedColor && /^#[0-9A-Fa-f]{6}$/.test(savedColor)) {
      this.selectColor(savedColor)
    } else {
      this.currentColor = '#000000'
      document.title = '🎨 Illumination Color Generator'
    }
  },
  beforeUnmount() {
    window.removeEventListener('keydown', this.handleKeydown)
    clearTimeout(this.hideTimeout)
    clearTimeout(this.hintTimeout)
  },
}
</script>

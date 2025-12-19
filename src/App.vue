<script setup>
import { ref } from 'vue'

const showInfo = ref(false)

const links = [
  { 
    name: 'Last.fm', 
    url: 'https://www.last.fm/user/W_yorick', 
    icon: '🎵',
    color: '#b90000' 
  },
  { 
    name: 'Letterboxd', 
    url: 'https://letterboxd.com/w_yorick/', 
    icon: '🎬',
    color: '#40bcf4' 
  },
  { 
    name: 'Backloggd', 
    url: 'https://backloggd.com/u/worick/', 
    icon: '🎮',
    color: '#5e6080' 
  }
]

const toggleInfo = () => {
  showInfo.value = !showInfo.value
}
</script>

<template>
  <div class="bio-container">
    
    <div class="scanlines"></div>

    <img src="/ps1.png" class="floating-img ps1" alt="PS1 Decor" />
    <img src="/cmd.png" class="floating-img cmd-decor" alt="CMD Decor" />
    <img src="/caveira.png" class="floating-img caveira" alt="Skull Decor" />
    <img src="/gato.png" class="floating-img gato" alt="Gato Decor" />

    <div class="retro-window">
      
      <div class="title-bar">
        <div class="title-text">📺 C:\User\Bio\links.exe</div>
        <div class="title-controls">
          <button aria-label="Minimize">_</button>
          <button aria-label="Maximize">□</button>
          <button aria-label="Close" class="close-btn">×</button>
        </div>
      </div>

      <div class="window-content">
        
        <div class="profile-header">
          <div class="avatar-placeholder">
            <img src="https://placehold.co/100x100/png?text=^_^" alt="Avatar" />
          </div>
          <h1>@W_yorick</h1>
          <marquee scrollamount="3" class="status">
            Status: alive
          </marquee>
        </div>

        <div class="links-list">
          <a 
            v-for="(link, index) in links" 
            :key="index" 
            :href="link.url" 
            target="_blank" 
            class="retro-btn"
            :style="{ '--hover-color': link.color }"
          >
            <span class="icon">{{ link.icon }}</span>
            {{ link.name }}
          </a>

          <button @click="toggleInfo" class="retro-btn info-btn">
            <span class="icon">💾</span>
            Info do Sistema
          </button>
        </div>

        <transition name="crt-toggle">
          <div v-if="showInfo" class="info-panel">
            <h3>> TYPE INFO.TXT</h3>
            <p>
              [REGISTRO DO SISTEMA]
              <br><br>
              site estatico feito em vue.js <br>
            </p>
            <p class="specs">
              OS: Webcore Bio v1.0 <br>
              Display: CRT 60Hz
            </p>
          </div>
        </transition>

      </div>
    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=VT323&display=swap');

.bio-container {
  font-family: 'VT323', monospace;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-image: url('/background.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  color: black;
  padding: 20px;
  position: relative;
  overflow: hidden;
}

.scanlines {
  position: fixed;
  top: 0; left: 0;
  width: 100vw; height: 100vh;
  z-index: 9999;
  pointer-events: none;
  background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%);
  background-size: 100% 4px;
  box-shadow: inset 0 0 100px rgba(0,0,0,0.9);
  animation: flicker 0.15s infinite;
  opacity: 0.6;
}

@keyframes flicker {
  0% { opacity: 0.55; }
  50% { opacity: 0.6; }
  100% { opacity: 0.55; }
}

.floating-img {
  position: absolute;
  pointer-events: none;
  filter: drop-shadow(5px 5px 0px rgba(0,0,0,0.5));
}

.ps1 {
  top: 15%;
  left: 5%;
  width: 300px;
  z-index: 5;
  transform: rotate(-15deg);
  opacity: 0.9;
}

.cmd-decor {
  top: 10%;
  right: 10%;
  width: 300px;
  z-index: 5;
  opacity: 0.85;
}

.caveira {
  bottom: 5%;
  right: 5%;
  width: 300px;
  z-index: 15; 
  transform: rotate(10deg);
}

.gato {
  bottom: 5%;
  left: 5%;
  width: 300px;
  z-index: 15;
  transform: rotate(-5deg);
}

.retro-window {
  width: 100%;
  max-width: 380px;
  background: #c0c0c0;
  border: 3px solid;
  border-color: #ffffff #808080 #808080 #ffffff;
  box-shadow: 8px 8px 0px rgba(0,0,0,0.5);
  z-index: 10;
  position: relative;
}

.title-bar {
  background: linear-gradient(90deg, navy, #1084d0);
  padding: 4px 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 2px solid #808080;
}

.title-text {
  color: white;
  font-size: 1.3rem;
  display: flex; align-items: center; gap: 5px;
}

.title-controls button {
  width: 20px; height: 20px;
  background: #c0c0c0;
  border: 2px solid;
  border-color: #ffffff #808080 #808080 #ffffff;
  font-weight: bold; font-size: 12px;
  margin-left: 2px;
  cursor: pointer;
  line-height: 0;
}
.title-controls button:active {
  border-color: #808080 #ffffff #ffffff #808080;
  background: #a0a0a0;
}

.window-content {
  padding: 20px;
  display: flex; flex-direction: column; gap: 15px;
}

.profile-header {
  text-align: center;
  border: 3px solid;
  border-color: #808080 #ffffff #ffffff #808080;
  padding: 15px;
  background: #fff;
}

.avatar-placeholder img {
  width: 100px; height: 100px;
  border: 2px solid black;
  margin-bottom: 5px;
  image-rendering: pixelated;
  object-fit: cover;
}

.profile-header h1 {
  margin: 0; font-size: 2rem; text-transform: uppercase;
}

.status {
  font-size: 1.2rem;
  color: #000;
  background: #0f0;
  border: 1px solid black;
  margin-top: 10px;
}

.links-list {
  display: flex; flex-direction: column; gap: 12px;
}

.retro-btn {
  display: flex; align-items: center; gap: 15px;
  padding: 10px 15px;
  text-decoration: none;
  color: black;
  background: #c0c0c0;
  border: 3px solid;
  border-color: #ffffff #808080 #808080 #ffffff;
  font-size: 1.5rem;
  cursor: pointer;
  transition: none;
}

.retro-btn:active {
  border-color: #808080 #ffffff #ffffff #808080;
  transform: translate(2px, 2px);
}

.retro-btn:hover {
  background: var(--hover-color, #d0d0d0);
  color: white;
  text-shadow: 1px 1px 0px black;
}

.info-btn:hover { --hover-color: #555; }

.info-panel {
  background: black;
  color: #0f0;
  padding: 15px;
  border: 3px solid #808080;
  font-size: 1.1rem;
  box-shadow: inset 0 0 10px #0f0;
}

.specs { margin-top: 15px; font-size: 0.9rem; opacity: 0.8; }

.crt-toggle-enter-active { animation: turn-on 0.3s ease-out; }
.crt-toggle-leave-active { animation: turn-off 0.2s ease-in; }

@keyframes turn-on {
  0% { transform: scale(1, 0.005); opacity: 0; }
  50% { transform: scale(1, 0.005); opacity: 1; }
  100% { transform: scale(1, 1); opacity: 1; }
}
@keyframes turn-off {
  0% { transform: scale(1, 1); opacity: 1; }
  50% { transform: scale(1, 0.005); opacity: 1; }
  100% { transform: scale(1, 0.005); opacity: 0; }
}

@media (max-width: 768px) {
  .ps1 { width: 140px; top: 2%; left: -20px; transform: rotate(-10deg); }
  .cmd-decor { width: 120px; top: 5%; right: 5%; opacity: 0.5; }
  .caveira { width: 110px; bottom: 2%; right: -10px; }
  .gato { width: 120px; bottom: 2%; left: -10px; }
  .retro-window { width: 95%; }
  .bio-container { padding: 10px; }
}
</style>
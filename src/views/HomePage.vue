<template>
  <ion-page>
    <ion-header class="ion-no-border">
      <ion-toolbar class="transparent-toolbar">
        <ion-title class="main-title">Jakarta Weather</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="weather-bg">

      <div v-if="isLoading" class="center-container">
        <ion-spinner name="bubbles" color="light"></ion-spinner>
        <p class="text-light">Loading sky data...</p>
      </div>

      <div v-else class="content-container">

        <div class="hero-section" v-if="currentHeroItem">

          <div class="hero-date">{{ formatFullDate(currentTime) }}</div>

          <div class="hero-clock">{{ formatDigitalClock(currentTime) }}</div>

          <div class="hero-temp">
            {{ currentHeroItem.temp }}<span class="degree">°</span>
          </div>

          <div class="hero-desc">
            <ion-icon :icon="getIcon(currentHeroItem.time)" class="hero-icon"></ion-icon>
            <span>{{ getTimeStatus(currentHeroItem.time) }}</span>
          </div>
        </div>

        <div class="forecast-section">
          <h3 class="section-title">Hourly Forecast</h3>

          <div class="scroll-wrapper">

            <transition name="fade">
              <button v-if="showLeftArrow" class="nav-btn left" @click="scrollList('left')">
                <ion-icon :icon="chevronBackOutline"></ion-icon>
              </button>
            </transition>

            <div class="horizontal-scroll" ref="scrollContainer" @scroll="checkScrollPosition">

              <div
                  v-for="(item, index) in forecastData"
                  :key="index"
                  class="glass-card-vertical"
              >
                <span class="time-text">{{ formatTime(item.time) }}</span>
                <div class="icon-wrapper">
                  <ion-icon :icon="getIcon(item.time)" :class="isDaytime(item.time) ? 'sun-icon' : 'moon-icon'"></ion-icon>
                </div>
                <span class="temp-text">{{ item.temp }}°</span>
              </div>

            </div>

            <transition name="fade">
              <button v-if="showRightArrow" class="nav-btn right" @click="scrollList('right')">
                <ion-icon :icon="chevronForwardOutline"></ion-icon>
              </button>
            </transition>

          </div>
        </div>

      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonSpinner, IonIcon
} from '@ionic/vue';
import { sunny, moon, chevronBackOutline, chevronForwardOutline } from 'ionicons/icons';
import { ref, onMounted, onUnmounted, nextTick, computed } from 'vue';

const forecastData = ref<any[]>([]);
const isLoading = ref(true);
const currentTime = ref(new Date());
let timerInterval: any = null;

const scrollContainer = ref<HTMLElement | null>(null);
const showLeftArrow = ref(false);
const showRightArrow = ref(true);

const currentHeroItem = computed(() => {
  if (forecastData.value.length === 0) return null;

  const currentHourStr = currentTime.value.getHours().toString().padStart(2, '0');

  const match = forecastData.value.find(item => {
    const itemHour = new Date(item.time).getHours().toString().padStart(2, '0');
    return itemHour === currentHourStr;
  });

  return match || forecastData.value[0];
});

onMounted(() => {
  fetchWeatherData();

  timerInterval = setInterval(() => {
    currentTime.value = new Date();
  }, 1000);
});

onUnmounted(() => {
  if (timerInterval) clearInterval(timerInterval);
});

const fetchWeatherData = async () => {
  try {
    const response = await fetch('https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m');
    const data = await response.json();

    const timeArray = data.hourly.time;
    const tempArray = data.hourly.temperature_2m;
    const limitData = 24;

    const now = new Date();
    now.setHours(now.getHours() - 1);
    const startHourIso = now.toISOString().slice(0, 13);

    let mappedData = timeArray.map((time: string, index: number) => {
      return { time: time, temp: tempArray[index] };
    });

    const startIndex = mappedData.findIndex((item: any) => item.time.includes(startHourIso));
    const start = startIndex !== -1 ? startIndex : 0;

    forecastData.value = mappedData.slice(start, start + limitData);

    await nextTick();
    checkScrollPosition();

  } catch (error) {
    console.error("Error fetching data:", error);
  } finally {
    isLoading.value = false;
  }
};

const getScrollAmount = () => {
  if (!scrollContainer.value) return 0;
  const firstCard = scrollContainer.value.querySelector('.glass-card-vertical') as HTMLElement;
  if (!firstCard) return 0;
  const cardWidth = firstCard.offsetWidth;
  const style = window.getComputedStyle(scrollContainer.value);
  const gap = parseInt(style.columnGap || style.gap || '0');
  return cardWidth + gap;
};

const scrollList = (direction: 'left' | 'right') => {
  if (scrollContainer.value) {
    const amount = getScrollAmount();
    scrollContainer.value.scrollBy({
      left: direction === 'left' ? -amount : amount,
      behavior: 'smooth'
    });
  }
};

const checkScrollPosition = () => {
  if (!scrollContainer.value) return;
  const { scrollLeft, scrollWidth, clientWidth } = scrollContainer.value;
  showLeftArrow.value = scrollLeft > 5;
  showRightArrow.value = Math.ceil(scrollLeft + clientWidth) < scrollWidth - 5;
};

const isDaytime = (isoString: string) => {
  const hour = new Date(isoString).getHours();
  return hour >= 6 && hour < 18;
};

const getIcon = (isoString: string) => {
  return isDaytime(isoString) ? sunny : moon;
};

const getTimeStatus = (isoString: string) => {
  return isDaytime(isoString) ? 'Day' : 'Night';
};

const formatFullDate = (dateObj: Date) => {
  return dateObj.toLocaleDateString('en-GB', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
};

const formatDigitalClock = (dateObj: Date) => {
  return dateObj.toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
};

const formatTime = (isoString: string) => {
  return new Date(isoString).toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' });
};
</script>

<style scoped>
ion-content.weather-bg {
  --background: linear-gradient(180deg, #4facfe 0%, #00f2fe 100%);
}

.transparent-toolbar {
  --background: transparent;
  --box-shadow: none;
}
.main-title {
  color: white;
  font-weight: 700;
  text-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.hero-section {
  text-align: center;
  color: white;
  padding: 10px 20px;
}
.hero-date { font-size: 1rem; opacity: 0.9; margin-bottom: 5px; text-transform: uppercase; letter-spacing: 1px;}
.hero-clock { font-size: 1.5rem; font-weight: 300; letter-spacing: 2px; margin: 5px 0; text-shadow: 0 2px 5px rgba(0,0,0,0.2); }
.hero-temp { font-size: 4rem; font-weight: bold; text-shadow: 0 4px 10px rgba(0,0,0,0.2); line-height: 1;}
.degree { font-size: 2.5rem; vertical-align: top; }
.hero-desc {
  display: inline-flex; align-items: center; gap: 8px; margin-top: 15px;
  font-size: 1.1rem; background: rgba(255, 255, 255, 0.2);
  padding: 6px 14px; border-radius: 20px;
}

.forecast-section { margin-top: 20px; }
.section-title {
  color: white; font-size: 0.9rem; margin-bottom: 15px; padding-left: 20px;
  opacity: 0.9; text-transform: uppercase; letter-spacing: 1px;
}

.scroll-wrapper { position: relative; display: flex; align-items: center; }

.horizontal-scroll {
  display: flex;
  overflow-x: auto;
  padding: 20px 5px 30px 5px;
  gap: 12px;
  width: 100%;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  scrollbar-width: none;
}
.horizontal-scroll::-webkit-scrollbar { display: none; }

.glass-card-vertical {
  min-width: calc((100% / 5) - 12px);
  min-height: 500px;
  display: flex; flex-direction: column; align-items: center; justify-content: space-between;

  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
  border-radius: 30px; padding: 25px 5px; color: white;
  border: 1px solid rgba(255, 255, 255, 0.3);
  scroll-snap-align: center;
  transition: all 0.3s ease;
}

.time-text { font-size: 0.85rem; font-weight: 600; opacity: 0.9; }
.icon-wrapper ion-icon { font-size: 5rem; }
.temp-text { font-size: 1.2rem; font-weight: bold; }
.sun-icon { color: #ffeaa7; filter: drop-shadow(0 0 5px rgba(255, 215, 0, 0.5)); }
.moon-icon { color: #dfe6e9; filter: drop-shadow(0 0 5px rgba(255, 255, 255, 0.3)); }

.nav-btn {
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(4px);
  border: 1px solid rgba(255, 255, 255, 0.4);
  border-radius: 50%;
  width: 40px;
  height: 40px;
  display: flex; align-items: center; justify-content: center;
  color: white; z-index: 10; cursor: pointer;
  position: absolute;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  transition: background 0.2s;
}
.nav-btn:active { background: rgba(255,255,255,0.5); transform: scale(0.95); }
.nav-btn.left { left: 10px; }
.nav-btn.right { right: 10px; }

.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

.center-container { height: 100%; display: flex; flex-direction: column; justify-content: center; align-items: center; }
.text-light { color: white; margin-top: 10px; }
</style>
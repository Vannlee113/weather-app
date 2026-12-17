<script setup>
import { computed, ref } from 'vue'

const unit = ref('C')
const activeNav = ref('Today')
const location = ref('San Francisco')
const query = ref('')
const showSearch = ref(false)
const celsius = ref(22)
const temperature = computed(() => unit.value === 'C' ? celsius.value : Math.round(celsius.value * 9 / 5 + 32))

const hourly = [
  { time: 'Now', icon: 'sun', temp: 22 },
  { time: '11 AM', icon: 'sun', temp: 23 },
  { time: '12 PM', icon: 'sun', temp: 24 },
  { time: '1 PM', icon: 'partly', temp: 24 },
  { time: '2 PM', icon: 'partly', temp: 23 },
  { time: '3 PM', icon: 'cloud', temp: 22 },
  { time: '4 PM', icon: 'cloud', temp: 21 },
]
const week = [
  { day: 'Today', date: 'May 24', icon: 'sun', high: 24, low: 16 },
  { day: 'Saturday', date: 'May 25', icon: 'partly', high: 23, low: 15 },
  { day: 'Sunday', date: 'May 26', icon: 'cloud', high: 21, low: 14 },
  { day: 'Monday', date: 'May 27', icon: 'rain', high: 19, low: 13 },
  { day: 'Tuesday', date: 'May 28', icon: 'partly', high: 22, low: 15 },
]
const places = [
  { name: 'Brooklyn', country: 'New York, US', temp: 19, icon: 'cloud', desc: 'Cloudy' },
  { name: 'Lisbon', country: 'Portugal', temp: 26, icon: 'sun', desc: 'Sunny' },
  { name: 'Tokyo', country: 'Japan', temp: 17, icon: 'rain', desc: 'Light rain' },
]
const convert = (value) => unit.value === 'C' ? value : Math.round(value * 9 / 5 + 32)
function searchLocation() {
  if (query.value.trim()) location.value = query.value.trim()
  query.value = ''
  showSearch.value = false
}
function selectNav(item) {
  activeNav.value = item
  if (item === '7-day forecast') {
    document.querySelector('.week-panel')?.scrollIntoView({ behavior: 'smooth', block: 'center' })
  } else if (item === 'Today') {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}
function closeSearchOnEscape(event) {
  if (event.key === 'Escape') showSearch.value = false
}
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar">
      <a class="brand" href="#" aria-label="Daylight home"><span class="brand-mark"><i></i></span><span>daylight<span class="brand-dot">.</span></span></a>
      <div class="side-label">MENU</div>
      <nav class="main-nav">
        <button v-for="item in [{name:'Today',icon:'◉'},{name:'7-day forecast',icon:'▥'},{name:'Map',icon:'⌖'}]" :key="item.name" :class="['nav-item', { selected: activeNav === item.name }]" @click="selectNav(item.name)"><span class="nav-icon">{{ item.icon }}</span>{{ item.name }}</button>
      </nav>
      <div class="side-label locations-label">YOUR LOCATIONS <button class="tiny-plus" @click="showSearch = true">+</button></div>
      <div class="saved-locations">
        <button v-for="place in places" :key="place.name" class="location-row" @click="location = place.name"><span class="location-pin">⌖</span><span>{{ place.name }}</span><span class="location-temp">{{ convert(place.temp) }}°</span></button>
      </div>
      <div class="sidebar-bottom">
        <div class="upgrade-card"><span class="upgrade-spark">✳</span><strong>Weather, without limits.</strong><p>Get detailed forecasts and more with Daylight Plus.</p><button>Explore Plus <span>↗</span></button></div>
        <button class="profile"><span class="avatar">J</span><span class="profile-copy"><strong>Jamie Lee</strong><small>Free account</small></span><span class="profile-more">···</span></button>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div class="breadcrumb"><span>Weather</span><span class="crumb-slash">/</span><strong>{{ activeNav }}</strong></div>
        <div class="top-actions">
          <div v-if="showSearch" class="search-box"><input v-model="query" autofocus placeholder="Search a city…" @keydown.enter="searchLocation" @keydown="closeSearchOnEscape" /><button aria-label="Search" @click="searchLocation">↵</button><button aria-label="Close search" @click="showSearch = false">×</button></div>
          <button v-else class="icon-button search-button" aria-label="Search location" @click="showSearch = true"><svg viewBox="0 0 24 24"><circle cx="10.8" cy="10.8" r="6.4"/><path d="m16 16 4.2 4.2"/></svg></button>
          <span class="top-divider"></span>
          <div class="unit-switch"><button :class="{active:unit==='C'}" @click="unit='C'">°C</button><button :class="{active:unit==='F'}" @click="unit='F'">°F</button></div>
          <button class="icon-button notification" aria-label="Notifications"><svg viewBox="0 0 24 24"><path d="M18 9a6 6 0 0 0-12 0c0 7-3 7-3 9h18c0-2-3-2-3-9M10 21h4"/></svg><i></i></button>
        </div>
      </header>

      <div class="page-wrap">
        <section class="welcome-row"><div><div class="eyebrow"><span class="live-dot"></span> FRIDAY, MAY 24, 2024 <span class="eyebrow-line"></span> LOCAL TIME 10:24 AM</div><h1>A little sunshine<br class="mobile-break"> goes a long way<span class="heading-period">.</span></h1></div><button class="location-pill" @click="showSearch = true"><span class="pin-icon">⌖</span><span><strong>{{ location }}</strong><small>California, United States</small></span><span class="chevron">⌄</span></button></section>

        <section v-if="activeNav === 'Map'" class="map-panel" aria-label="Weather map">
          <div class="map-heading"><div><span class="section-eyebrow">WEATHER NEAR YOU</span><h2>Explore the map</h2><p>Conditions around {{ location }}</p></div><span class="map-key"><i></i> Sunny <i class="cloud-key"></i> Cloudy</span></div>
          <div class="weather-map">
            <div class="map-river"></div><div class="map-road road-one"></div><div class="map-road road-two"></div>
            <button class="map-marker marker-one" @click="location = 'San Francisco'"><span>☀</span> 22° <small>San Francisco</small></button>
            <button class="map-marker marker-two" @click="location = 'Oakland'"><span>☁</span> 20° <small>Oakland</small></button>
            <button class="map-marker marker-three" @click="location = 'San Jose'"><span>☀</span> 24° <small>San Jose</small></button>
            <span class="map-label label-water">PACIFIC OCEAN</span><span class="map-label label-park">GOLDEN GATE PARK</span>
          </div>
          <div class="map-caption"><span>⌖ &nbsp; Showing local conditions</span><span>Updated just now <i></i></span></div>
        </section>

        <template v-else>
        <section class="weather-grid">
          <article class="current-card">
            <div class="card-top"><div><span class="card-kicker">CURRENT WEATHER</span><div class="condition">Mostly sunny <span class="condition-dot">·</span> Feels like {{ convert(24) }}°</div></div><button class="more-button" aria-label="More options">···</button></div>
            <div class="current-middle"><div class="temperature">{{ temperature }}<sup>°</sup></div><div class="weather-art" aria-label="Partly cloudy"><span class="sun-halo"></span><span class="sun-core"></span><span class="cloud-back"></span><span class="cloud-front"></span></div></div>
            <div class="current-bottom"><div><span class="high-low">H: {{ convert(24) }}° <span>·</span> L: {{ convert(16) }}°</span><span class="weather-note">A beautiful day to be outside.</span></div><span class="sunrise-chip"><span>☼</span> UV index <strong>5</strong> <small>Moderate</small></span></div>
          </article>

          <article class="details-card"><div class="details-heading"><span class="card-kicker">TODAY'S DETAILS</span><span class="detail-date">Friday, May 24</span></div><div class="details-grid"><div class="detail-item"><span class="detail-icon humidity">◌</span><div><span class="detail-label">Humidity</span><strong>62<span>%</span></strong><small>Comfortable</small></div></div><div class="detail-item"><span class="detail-icon wind">↗</span><div><span class="detail-label">Wind</span><strong>12 <span>km/h</span></strong><small>From the west</small></div></div><div class="detail-item"><span class="detail-icon visibility">◉</span><div><span class="detail-label">Visibility</span><strong>16 <span>km</span></strong><small>Very clear</small></div></div><div class="detail-item"><span class="detail-icon pressure">⌁</span><div><span class="detail-label">Pressure</span><strong>1016 <span>hPa</span></strong><small>Normal</small></div></div></div><div class="sunset-row"><span class="sunset-icon">◒</span><div><span class="detail-label">Sunset</span><strong>8:21 PM <small>in 9h 57m</small></strong></div><div class="sunset-track"><span></span></div></div></article>
        </section>

        <section class="lower-grid">
          <article class="panel hourly-panel"><div class="panel-heading"><div><span class="section-eyebrow">THE DAY AHEAD</span><h2>Hourly forecast</h2></div><button class="text-action">Next 24 hours <span>→</span></button></div><div class="hourly-list"><div v-for="(hour,index) in hourly" :key="hour.time" :class="['hour-item',{now:index===0}]"><span class="hour-time">{{ hour.time }}</span><WeatherIcon :kind="hour.icon" /><span class="hour-temp">{{ convert(hour.temp) }}°</span><div class="hour-rain"><span v-if="index===5">10%</span></div></div></div><div class="chart-wrap"><div class="chart-labels"><span>24°</span><span>22°</span><span>20°</span></div><svg class="temp-chart" viewBox="0 0 700 82" preserveAspectRatio="none" aria-label="Hourly temperature trend"><defs><linearGradient id="chartFill" x1="0" x2="0" y1="0" y2="1"><stop offset="0" stop-color="#f4b661" stop-opacity=".19"/><stop offset="1" stop-color="#f4b661" stop-opacity="0"/></linearGradient></defs><path d="M0 21 C35 18 55 12 100 11 S165 9 200 9 S270 9 300 15 S365 22 400 29 S465 35 500 39 S565 44 600 50 S665 57 700 62 L700 82 L0 82Z" fill="url(#chartFill)"/><path d="M0 21 C35 18 55 12 100 11 S165 9 200 9 S270 9 300 15 S365 22 400 29 S465 35 500 39 S565 44 600 50 S665 57 700 62" fill="none" stroke="#e6a34d" stroke-width="2.5" stroke-linecap="round"/><circle cx="1" cy="21" r="4" fill="#e6a34d" stroke="white" stroke-width="2"/><circle cx="200" cy="9" r="4" fill="#e6a34d" stroke="white" stroke-width="2"/><circle cx="400" cy="29" r="4" fill="#e6a34d" stroke="white" stroke-width="2"/><circle cx="700" cy="62" r="4" fill="#e6a34d" stroke="white" stroke-width="2"/></svg></div></article>

          <article class="panel week-panel"><div class="panel-heading"><div><span class="section-eyebrow">PLAN AHEAD</span><h2>5-day forecast</h2></div><button class="round-arrow" aria-label="View full forecast">↗</button></div><div class="week-list"><div v-for="day in week" :key="day.day" class="week-row"><span class="week-day">{{ day.day }}<small>{{ day.date }}</small></span><WeatherIcon :kind="day.icon" /><span class="week-condition">{{ day.icon === 'sun' ? 'Sunny' : day.icon === 'rain' ? 'Showers' : day.icon === 'cloud' ? 'Cloudy' : 'Partly cloudy' }}</span><div class="week-range"><span>{{ convert(day.low) }}°</span><i><b :style="{left: `${(day.low - 12) * 7}%`, width: `${(day.high-day.low)*7}%`}"></b></i><strong>{{ convert(day.high) }}°</strong></div></div></div><button class="full-forecast">View 10-day forecast <span>→</span></button></article>
        </section>
        </template>
        <footer class="footer"><span>Weather data by <strong>Open-Meteo</strong></span><span>Last updated 2 minutes ago <i></i></span></footer>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  components: {
    WeatherIcon: {
      props: ['kind'],
      template: `<span :class="['weather-icon', kind]" aria-hidden="true"><i></i><b></b><em></em></span>`
    }
  }
}
</script>

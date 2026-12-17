<script setup>
import { computed, onMounted, ref, watch } from 'vue'

const unit = ref('C')
const activeNav = ref('Today')
const location = ref('San Francisco')
const locationRegion = ref('California, United States')
const query = ref('')
const showSearch = ref(false)
const activePopover = ref('')
const showPlusDialog = ref(false)
const showFullDay = ref(false)
const lastUpdated = ref('Loading weather…')
const celsius = ref(22)
const temperature = computed(() => unit.value === 'C' ? celsius.value : Math.round(celsius.value * 9 / 5 + 32))
const searchResults = ref([])
const searchStatus = ref('')
const searching = ref(false)
const weatherLoading = ref(false)
const weatherError = ref('')
const weather = ref(null)
const weatherTimezone = ref(Intl.DateTimeFormat().resolvedOptions().timeZone)
const sunsetTime = ref('8:21 PM')
const forecastDays = ref(7)
const selectedPlace = ref({ name: 'San Francisco', latitude: 37.7749, longitude: -122.4194 })
const localTimeLabel = computed(() => weather.value?.time ? `${formatLocalClock(weather.value.time)} LOCAL TIME` : 'LOCAL WEATHER')
const mapUrl = computed(() => {
  const latitude = Math.max(-84, Math.min(84, selectedPlace.value.latitude))
  const longitude = Math.max(-180, Math.min(180, selectedPlace.value.longitude))
  const bounds = [
    Math.max(-180, longitude - 0.12), Math.max(-85, latitude - 0.08),
    Math.min(180, longitude + 0.12), Math.min(85, latitude + 0.08),
  ]
  const params = new URLSearchParams({ bbox: bounds.join(','), layer: 'mapnik', marker: `${latitude},${longitude}` })
  return `https://www.openstreetmap.org/export/embed.html?${params}`
})
const visibleHourly = computed(() => showFullDay.value ? hourly.value : hourly.value.slice(0, 7))
const isSaved = computed(() => places.value.some((place) => place.name === selectedPlace.value.name && place.latitude === selectedPlace.value.latitude && place.longitude === selectedPlace.value.longitude))
const dateLabel = computed(() => new Intl.DateTimeFormat('en-US', {
  weekday: 'long', month: 'long', day: 'numeric', year: 'numeric', timeZone: weatherTimezone.value,
}).format(new Date()).toUpperCase())

const hourly = ref([
  { time: 'Now', icon: 'sun', temp: 22 },
  { time: '11 AM', icon: 'sun', temp: 23 },
  { time: '12 PM', icon: 'sun', temp: 24 },
  { time: '1 PM', icon: 'partly', temp: 24 },
  { time: '2 PM', icon: 'partly', temp: 23 },
  { time: '3 PM', icon: 'cloud', temp: 22 },
  { time: '4 PM', icon: 'cloud', temp: 21 },
])
const chartPoints = computed(() => {
  const values = visibleHourly.value.map((hour) => hour.temp)
  const low = Math.min(...values)
  const high = Math.max(...values)
  const span = Math.max(high - low, 1)
  return values.map((temp, index) => ({
    x: values.length < 2 ? 350 : index * 700 / (values.length - 1),
    y: 10 + (high - temp) / span * 52,
  }))
})
const chartLine = computed(() => chartPoints.value.map((point, index) => `${index ? 'L' : 'M'}${point.x} ${point.y}`).join(' '))
const chartArea = computed(() => `${chartLine.value} L700 82 L0 82 Z`)
const chartLabels = computed(() => {
  const temps = visibleHourly.value.map((hour) => hour.temp)
  const high = Math.max(...temps)
  const low = Math.min(...temps)
  return [high, Math.round((high + low) / 2), low]
})
function makeSampleWeek() {
  const conditions = ['sun', 'partly', 'cloud', 'rain', 'partly', 'sun', 'cloud']
  return conditions.map((icon, index) => {
    const date = new Date()
    date.setDate(date.getDate() + index)
    return {
      day: index === 0 ? 'Today' : date.toLocaleDateString([], { weekday: 'long' }),
      date: date.toLocaleDateString([], { month: 'short', day: 'numeric' }),
      icon,
      condition: icon === 'sun' ? 'Sunny' : icon === 'rain' ? 'Showers' : icon === 'cloud' ? 'Cloudy' : 'Partly cloudy',
      high: 24 - index % 4,
      low: 16 - index % 3,
    }
  })
}
const week = ref(makeSampleWeek())
const places = ref([
  { name: 'Brooklyn', country: 'New York, US', temp: 19, icon: 'cloud', desc: 'Cloudy', latitude: 40.6782, longitude: -73.9442 },
  { name: 'Lisbon', country: 'Portugal', temp: 26, icon: 'sun', desc: 'Sunny', latitude: 38.7223, longitude: -9.1393 },
  { name: 'Tokyo', country: 'Japan', temp: 17, icon: 'rain', desc: 'Light rain', latitude: 35.6762, longitude: 139.6503 },
])
watch(places, (savedPlaces) => {
  try {
    localStorage.setItem('daylight-saved-places', JSON.stringify(savedPlaces))
  } catch {
    // Saved locations remain available for the current session.
  }
}, { deep: true })
const convert = (value) => unit.value === 'C' ? value : Math.round(value * 9 / 5 + 32)
function searchLocation() {
  findLocations()
}
let searchTimer
let weatherRequestId = 0
async function findLocations() {
  const term = query.value.trim()
  if (term.length < 2) {
    searchResults.value = []
    searchStatus.value = term ? 'Enter at least 2 characters.' : ''
    return
  }
  searching.value = true
  searchStatus.value = ''
  try {
    const params = new URLSearchParams({ name: term, count: '5', language: 'en', format: 'json' })
    const response = await fetch(`https://geocoding-api.open-meteo.com/v1/search?${params}`)
    if (!response.ok) throw new Error('City search is unavailable right now.')
    const data = await response.json()
    searchResults.value = data.results || []
    searchStatus.value = searchResults.value.length ? '' : 'No matching cities found.'
  } catch {
    searchStatus.value = 'Could not search cities. Check your connection and try again.'
  } finally {
    searching.value = false
  }
}
function queueSearch() {
  clearTimeout(searchTimer)
  searchTimer = setTimeout(findLocations, 300)
}
async function selectLocation(place) {
  const requestId = ++weatherRequestId
  activePopover.value = ''
  selectedPlace.value = place
  location.value = place.name
  locationRegion.value = [place.admin1, place.country].filter(Boolean).join(', ') || place.country || 'Local forecast'
  showSearch.value = false
  query.value = ''
  searchResults.value = []
  weatherError.value = ''
  weatherLoading.value = true
  try {
    const params = new URLSearchParams({
      latitude: String(place.latitude), longitude: String(place.longitude),
      current: 'temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,surface_pressure,wind_speed_10m',
      hourly: 'temperature_2m,precipitation_probability,weather_code',
      daily: 'weather_code,temperature_2m_max,temperature_2m_min,sunrise,sunset',
      forecast_days: String(forecastDays.value), timezone: 'auto', temperature_unit: 'celsius', wind_speed_unit: 'kmh',
    })
    const response = await fetch(`https://api.open-meteo.com/v1/forecast?${params}`)
    if (!response.ok) throw new Error('Weather request failed.')
    const data = await response.json()
    if (requestId !== weatherRequestId) return
    weather.value = data.current
    weatherTimezone.value = data.timezone
    celsius.value = Math.round(data.current.temperature_2m)
    const savedPlace = places.value.find((saved) => saved.name === place.name && saved.latitude === place.latitude && saved.longitude === place.longitude)
    if (savedPlace) {
      savedPlace.temp = Math.round(data.current.temperature_2m)
      savedPlace.icon = weatherKind(data.current.weather_code)
      savedPlace.desc = weatherDescription(data.current.weather_code)
    }
    sunsetTime.value = formatLocalClock(data.daily.sunset[0])
    const startHour = data.hourly.time.findIndex((time) => time >= data.current.time)
    hourly.value = data.hourly.time.slice(startHour, startHour + 24).map((time, index) => ({
      time: index === 0 ? 'Now' : new Date(time).toLocaleTimeString([], { hour: 'numeric' }),
      icon: weatherKind(data.hourly.weather_code[startHour + index]),
      temp: Math.round(data.hourly.temperature_2m[startHour + index]),
      rain: data.hourly.precipitation_probability[startHour + index] || 0,
    }))
    week.value = data.daily.time.map((date, index) => ({
      day: index === 0 ? 'Today' : new Date(`${date}T12:00:00`).toLocaleDateString([], { weekday: 'long' }),
      date: new Date(`${date}T12:00:00`).toLocaleDateString([], { month: 'short', day: 'numeric' }),
      icon: weatherKind(data.daily.weather_code[index]),
      condition: weatherDescription(data.daily.weather_code[index]),
      high: Math.round(data.daily.temperature_2m_max[index]),
      low: Math.round(data.daily.temperature_2m_min[index]),
    }))
    lastUpdated.value = `Updated ${new Date().toLocaleTimeString([], { hour: 'numeric', minute: '2-digit' })}`
  } catch {
    if (requestId !== weatherRequestId) return
    weatherError.value = `Could not update weather for ${location}. Showing the previous forecast.`
  } finally {
    if (requestId === weatherRequestId) weatherLoading.value = false
  }
}
function loadExtendedForecast() {
  forecastDays.value = 10
  selectLocation(selectedPlace.value)
}
function toggleSavedLocation() {
  if (isSaved.value) {
    removeSavedLocation(selectedPlace.value)
    activePopover.value = ''
    return
  }
  places.value.push({
    ...selectedPlace.value,
    country: locationRegion.value,
    temp: celsius.value,
    icon: weatherKind(weather.value?.weather_code),
    desc: weatherDescription(weather.value?.weather_code),
  })
  activePopover.value = ''
}
function removeSavedLocation(place) {
  places.value = places.value.filter((saved) => !(saved.name === place.name && saved.latitude === place.latitude && saved.longitude === place.longitude))
}
function toggleHourlyRange() {
  showFullDay.value = !showFullDay.value
}
function closeTransientUi(event) {
  if (event.key === 'Escape') {
    showSearch.value = false
    activePopover.value = ''
    showPlusDialog.value = false
  }
}
async function refreshSavedPlaces() {
  await Promise.all(places.value.map(async (place) => {
    try {
      const params = new URLSearchParams({
        latitude: String(place.latitude), longitude: String(place.longitude),
        current: 'temperature_2m,weather_code', temperature_unit: 'celsius',
      })
      const response = await fetch(`https://api.open-meteo.com/v1/forecast?${params}`)
      if (!response.ok) return
      const data = await response.json()
      place.temp = Math.round(data.current.temperature_2m)
      place.icon = weatherKind(data.current.weather_code)
      place.desc = weatherDescription(data.current.weather_code)
    } catch {
      // Keep the sample value when live data is unavailable.
    }
  }))
}
onMounted(() => {
  window.addEventListener('keydown', closeTransientUi)
  try {
    const stored = JSON.parse(localStorage.getItem('daylight-saved-places') || 'null')
    if (Array.isArray(stored)) {
      places.value = stored.filter((place) => place?.name && Number.isFinite(place.latitude) && Number.isFinite(place.longitude))
    }
  } catch {
    try {
      localStorage.removeItem('daylight-saved-places')
    } catch {
      // Storage can be disabled by the browser.
    }
  }
  refreshSavedPlaces()
  selectLocation({ name: 'San Francisco', country: 'California, United States', latitude: 37.7749, longitude: -122.4194 })
})
function weatherKind(code = 0) {
  if (code >= 71 && code <= 77 || code >= 85 && code <= 86) return 'cloud'
  if (code >= 51 && code <= 82) return 'rain'
  if (code >= 3) return 'cloud'
  if (code === 1 || code === 2) return 'partly'
  return 'sun'
}
function weatherDescription(code = 0) {
  if (code === 0) return 'Clear sky'
  if (code === 1) return 'Mainly clear'
  if (code === 2) return 'Partly cloudy'
  if (code === 3) return 'Overcast'
  if (code === 45 || code === 48) return 'Foggy'
  if (code >= 51 && code <= 67) return 'Light rain'
  if (code >= 71 && code <= 77) return 'Snow'
  if (code >= 80 && code <= 82) return 'Rain showers'
  if (code >= 95) return 'Thunderstorms'
  return 'Mostly sunny'
}
function weatherEmoji(code = 0) {
  const kind = weatherKind(code)
  return kind === 'rain' ? '☂' : kind === 'cloud' ? '☁' : kind === 'partly' ? '⛅' : '☀'
}
function formatLocalClock(dateTime) {
  const [hourText, minute] = dateTime.slice(11, 16).split(':')
  const hour = Number(hourText)
  return `${hour % 12 || 12}:${minute} ${hour >= 12 ? 'PM' : 'AM'}`
}
function selectNav(item) {
  activeNav.value = item
  if (item === 'Today' || item === '7-day forecast') {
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
      <nav class="main-nav d-flex flex-column">
        <button v-for="item in [{name:'Today',icon:'◉'},{name:'7-day forecast',icon:'▥'},{name:'Map',icon:'⌖'}]" :key="item.name" :class="['nav-item', 'nav-link', { selected: activeNav === item.name }]" @click="selectNav(item.name)"><span class="nav-icon">{{ item.icon }}</span>{{ item.name }}</button>
      </nav>
      <div class="side-label locations-label">YOUR LOCATIONS <button class="tiny-plus" aria-label="Search and add a location" @click="showSearch = true">+</button></div>
      <div class="saved-locations">
        <div v-for="place in places" :key="`${place.name}-${place.latitude}-${place.longitude}`" class="saved-location" :class="{ current: selectedPlace.name === place.name && selectedPlace.latitude === place.latitude && selectedPlace.longitude === place.longitude }"><button class="location-row" :aria-label="`${place.name}: ${place.desc}, ${convert(place.temp)} degrees`" @click="selectLocation(place)"><span class="location-pin" :title="place.desc">{{ place.icon === 'sun' ? '☀' : place.icon === 'rain' ? '☂' : place.icon === 'partly' ? '⛅' : '☁' }}</span><span>{{ place.name }}</span><span class="location-temp">{{ convert(place.temp) }}°</span></button><button class="remove-location" :aria-label="`Remove ${place.name} from saved locations`" @click="removeSavedLocation(place)">×</button></div>
        <div v-if="places.length === 0" class="empty-locations"><span>No saved places yet</span><button @click="showSearch = true">Add a city <b>+</b></button></div>
      </div>
      <div class="sidebar-bottom">
        <div class="upgrade-card card"><span class="upgrade-spark">✳</span><strong>Weather, without limits.</strong><p>Get detailed forecasts and more with Daylight Plus.</p><button @click="showPlusDialog = true">Explore Plus <span>↗</span></button></div>
        <div class="profile-wrap"><button class="profile" @click="activePopover = activePopover === 'profile' ? '' : 'profile'"><span class="avatar">J</span><span class="profile-copy"><strong>Jamie Lee</strong><small>Free account</small></span><span class="profile-more">···</span></button><div v-if="activePopover === 'profile'" class="floating-menu profile-menu"><strong>Jamie Lee</strong><span>Free account</span><button @click="unit = unit === 'C' ? 'F' : 'C'; activePopover = ''">Switch to °{{ unit === 'C' ? 'F' : 'C' }}</button><button @click="selectLocation({ name: 'San Francisco', country: 'California, United States', latitude: 37.7749, longitude: -122.4194 })">Return to San Francisco</button></div></div>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div class="breadcrumb"><span>Weather</span><span class="crumb-slash">/</span><strong>{{ activeNav }}</strong></div>
        <div class="top-actions">
          <div v-if="showSearch" class="search-box"><input v-model="query" type="search" class="form-control form-control-sm" autofocus placeholder="Search a city…" @input="queueSearch" @keydown.enter="searchLocation" @keydown="closeSearchOnEscape" /><button aria-label="Search" @click="searchLocation">↵</button><button aria-label="Close search" @click="showSearch = false">×</button><div v-if="query" class="search-results"><button v-for="place in searchResults" :key="`${place.id}-${place.latitude}`" @click="selectLocation(place)"><strong>{{ place.name }}</strong><span>{{ [place.admin1, place.country].filter(Boolean).join(', ') }}</span></button><p v-if="searching">Searching…</p><p v-else-if="searchStatus">{{ searchStatus }}</p></div></div>
          <button v-else class="icon-button search-button" aria-label="Search location" @click="showSearch = true"><svg viewBox="0 0 24 24"><circle cx="10.8" cy="10.8" r="6.4"/><path d="m16 16 4.2 4.2"/></svg></button>
          <span class="top-divider"></span>
          <div class="unit-switch"><button :class="{active:unit==='C'}" @click="unit='C'">°C</button><button :class="{active:unit==='F'}" @click="unit='F'">°F</button></div>
          <div class="notification-wrap"><button class="icon-button notification" aria-label="Notifications" @click="activePopover = activePopover === 'notifications' ? '' : 'notifications'"><svg viewBox="0 0 24 24"><path d="M18 9a6 6 0 0 0-12 0c0 7-3 7-3 9h18c0-2-3-2-3-9M10 21h4"/></svg><i></i></button><div v-if="activePopover === 'notifications'" class="floating-menu notification-menu"><strong>Weather update</strong><span>{{ weather ? `${weatherDescription(weather.weather_code)} in ${location}` : 'Your local forecast is ready.' }}</span><small>{{ lastUpdated }}</small></div></div>
        </div>
      </header>

      <div class="page-wrap container-fluid">
        <section class="welcome-row"><div><div class="eyebrow"><span class="live-dot"></span> {{ dateLabel }} <span class="eyebrow-line"></span> {{ localTimeLabel }}</div><h1>A little sunshine<br class="mobile-break"> goes a long way<span class="heading-period">.</span></h1></div><button class="location-pill" @click="showSearch = true"><span class="pin-icon">⌖</span><span><strong>{{ location }}</strong><small>{{ locationRegion }}</small></span><span class="chevron">⌄</span></button></section>

        <section v-if="activeNav === 'Map'" class="map-panel card" aria-label="Weather map">
          <div class="map-heading"><div><span class="section-eyebrow">WEATHER NEAR YOU</span><h2>Explore the map</h2><p>Conditions around {{ location }}</p></div><span class="map-key"><i></i> Sunny <i class="cloud-key"></i> Cloudy</span></div>
          <div class="weather-map">
            <iframe :src="mapUrl" :title="`OpenStreetMap centered on ${location}`" loading="lazy" referrerpolicy="no-referrer"></iframe>
            <div class="map-marker marker-one"><span>{{ weather ? weatherEmoji(weather.weather_code) : '☀' }}</span> {{ weather ? convert(Math.round(weather.temperature_2m)) : temperature }}° <small>{{ location }} · {{ weather ? weatherDescription(weather.weather_code) : 'Mostly sunny' }}</small></div>
          </div>
          <div class="map-caption"><span>⌖ &nbsp; Showing local conditions</span><span>{{ lastUpdated }} <i></i></span><a href="https://www.openstreetmap.org/copyright" target="_blank" rel="noreferrer">© OpenStreetMap contributors</a></div>
        </section>

        <section v-else-if="activeNav === '7-day forecast'" class="forecast-page card" aria-label="Daily forecast">
          <div class="forecast-page-heading">
            <div><span class="section-eyebrow">PLAN AHEAD</span><h2>{{ forecastDays === 10 ? '10-day forecast' : '7-day forecast' }}</h2><p>Daily conditions for {{ location }}</p></div>
            <button class="text-action" @click="loadExtendedForecast">{{ forecastDays === 10 ? 'Showing 10 days' : 'View 10-day forecast' }} <span>→</span></button>
          </div>
          <div class="week-list">
            <div v-for="day in week" :key="day.day" class="week-row">
              <span class="week-day">{{ day.day }}<small>{{ day.date }}</small></span>
              <WeatherIcon :kind="day.icon" />
              <span class="week-condition">{{ day.condition }}</span>
              <div class="week-range"><span>{{ convert(day.low) }}°</span><i><b :style="{left: `${(day.low - 12) * 7}%`, width: `${(day.high-day.low)*7}%`}" /></i><strong>{{ convert(day.high) }}°</strong></div>
            </div>
          </div>
        </section>

        <template v-else>
        <section class="weather-grid row g-3">
          <article class="current-card card col-12 col-md-6">
            <div class="card-top"><div><span class="card-kicker">CURRENT WEATHER</span><div class="condition">{{ weather ? weatherDescription(weather.weather_code) : 'Mostly sunny' }} <span class="condition-dot">·</span> Feels like {{ weather ? convert(Math.round(weather.apparent_temperature)) : convert(24) }}°</div></div><div class="weather-menu-wrap"><button class="more-button" aria-label="Weather options" @click="activePopover = activePopover === 'weather' ? '' : 'weather'">···</button><div v-if="activePopover === 'weather'" class="floating-menu weather-menu"><button @click="toggleSavedLocation">{{ isSaved ? 'Remove saved location' : 'Save location' }}</button><button @click="activePopover = ''; selectLocation(selectedPlace)">Refresh forecast</button></div></div></div>
            <div class="current-middle"><div class="temperature">{{ temperature }}<sup>°</sup></div><div class="weather-art" aria-label="Partly cloudy"><span class="sun-halo"></span><span class="sun-core"></span><span class="cloud-back"></span><span class="cloud-front"></span></div></div>
            <div class="current-bottom"><div><span class="high-low">H: {{ convert(week[0]?.high ?? 24) }}° <span>·</span> L: {{ convert(week[0]?.low ?? 16) }}°</span><span class="weather-note">{{ weatherLoading ? 'Updating local conditions…' : weatherError || `Current conditions in ${location}.` }}</span></div><span class="sunrise-chip"><span>☼</span> Humidity <strong>{{ weather?.relative_humidity_2m ?? 62 }}%</strong> <small>{{ weather ? 'Current' : 'Comfortable' }}</small></span></div>
          </article>

          <article class="details-card card col-12 col-md-6"><div class="details-heading"><span class="card-kicker">TODAY'S DETAILS</span><span class="detail-date">{{ weather ? 'Live conditions' : 'Local conditions' }}</span></div><div class="details-grid row row-cols-2 g-3"><div class="detail-item col d-flex"><span class="detail-icon humidity">◌</span><div><span class="detail-label">Humidity</span><strong>{{ weather?.relative_humidity_2m ?? 62 }}<span>%</span></strong><small>{{ weather ? 'Relative humidity' : 'Comfortable' }}</small></div></div><div class="detail-item col d-flex"><span class="detail-icon wind">↗</span><div><span class="detail-label">Wind</span><strong>{{ Math.round(weather?.wind_speed_10m ?? 12) }} <span>km/h</span></strong><small>At your location</small></div></div><div class="detail-item col d-flex"><span class="detail-icon visibility">◉</span><div><span class="detail-label">Feels like</span><strong>{{ convert(Math.round(weather?.apparent_temperature ?? 24)) }}<span>°</span></strong><small>Apparent temperature</small></div></div><div class="detail-item col d-flex"><span class="detail-icon pressure">⌁</span><div><span class="detail-label">Pressure</span><strong>{{ Math.round(weather?.surface_pressure ?? 1016) }} <span>hPa</span></strong><small>Surface pressure</small></div></div></div><div class="sunset-row"><span class="sunset-icon">◒</span><div><span class="detail-label">Sunset</span><strong>{{ sunsetTime }} <small>{{ weather ? 'local time' : 'sample forecast' }}</small></strong></div><div class="sunset-track"><span></span></div></div></article>
        </section>

        <section class="lower-grid row g-3">
          <article class="panel card hourly-panel col-12 col-lg-7"><div class="panel-heading"><div><span class="section-eyebrow">THE DAY AHEAD</span><h2>Hourly forecast</h2></div><button class="text-action" @click="toggleHourlyRange">{{ showFullDay ? 'Next 7 hours' : 'Next 24 hours' }} <span>→</span></button></div><div :class="['hourly-list', { expanded: showFullDay }]"><div v-for="(hour,index) in visibleHourly" :key="hour.time" :class="['hour-item',{now:index===0}]"><span class="hour-time">{{ hour.time }}</span><WeatherIcon :kind="hour.icon" /><span class="hour-temp">{{ convert(hour.temp) }}°</span><div class="hour-rain"><span v-if="hour.rain || index===5">{{ hour.rain ?? 10 }}%</span></div></div></div><div class="chart-wrap"><div class="chart-labels"><span v-for="(label,index) in chartLabels" :key="index">{{ convert(label) }}°</span></div><svg class="temp-chart" viewBox="0 0 700 82" preserveAspectRatio="none" aria-label="Hourly temperature trend"><defs><linearGradient id="chartFill" x1="0" x2="0" y1="0" y2="1"><stop offset="0" stop-color="#f4b661" stop-opacity=".19"/><stop offset="1" stop-color="#f4b661" stop-opacity="0"/></linearGradient></defs><path :d="chartArea" fill="url(#chartFill)"/><path :d="chartLine" fill="none" stroke="#e6a34d" stroke-width="2.5" stroke-linecap="round"/><circle v-for="(point,index) in chartPoints" :key="index" :cx="point.x" :cy="point.y" r="4" fill="#e6a34d" stroke="white" stroke-width="2"/></svg></div></article>

          <article class="panel card week-panel col-12 col-lg-5"><div class="panel-heading"><div><span class="section-eyebrow">PLAN AHEAD</span><h2>{{ forecastDays === 10 ? '10-day forecast' : '7-day forecast' }}</h2></div><button class="round-arrow" aria-label="View extended forecast" @click="loadExtendedForecast">↗</button></div><div class="week-list"><div v-for="day in week" :key="day.day" class="week-row"><span class="week-day">{{ day.day }}<small>{{ day.date }}</small></span><WeatherIcon :kind="day.icon" /><span class="week-condition">{{ day.condition }}</span><div class="week-range"><span>{{ convert(day.low) }}°</span><i><b :style="{left: `${(day.low - 12) * 7}%`, width: `${(day.high-day.low)*7}%`}"></b></i><strong>{{ convert(day.high) }}°</strong></div></div></div><button class="full-forecast" @click="loadExtendedForecast">{{ forecastDays === 10 ? 'Showing 10-day forecast' : 'View 10-day forecast' }} <span>→</span></button></article>
        </section>
        </template>
        <footer class="footer"><span>Weather data by <strong>Open-Meteo</strong></span><span>{{ lastUpdated }} <i></i></span></footer>
      </div>
    </main>
    <div v-if="showPlusDialog" class="modal-backdrop" @click.self="showPlusDialog = false"><section class="plus-dialog" role="dialog" aria-modal="true" aria-labelledby="plus-title"><button class="dialog-close" aria-label="Close" @click="showPlusDialog = false">×</button><span class="upgrade-spark">✳</span><h2 id="plus-title">Daylight Plus</h2><p>A clearer view of every forecast, with extended outlooks, saved places and weather alerts in one place.</p><ul><li>10-day forecasts for your saved locations</li><li>Local conditions at a glance</li><li>Personalized weather alerts</li></ul><button class="dialog-action" @click="showPlusDialog = false">Sounds good</button></section></div>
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

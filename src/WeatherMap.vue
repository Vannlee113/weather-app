<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

const props = defineProps({
  latitude: { type: Number, required: true },
  longitude: { type: Number, required: true },
  temperature: { type: Number, required: true },
  location: { type: String, required: true },
})
const emit = defineEmits(['select'])
const element = ref(null)
let map
let marker
let heatCircle

function colorForTemperature(value) {
  const stops = [[0, [49, 168, 109]], [20, [232, 183, 65]], [40, [222, 83, 77]]]
  const temperature = Math.max(0, Math.min(40, value))
  const [lower, upper] = temperature <= 20 ? stops.slice(0, 2) : stops.slice(1)
  const progress = (temperature - lower[0]) / (upper[0] - lower[0])
  const rgb = lower[1].map((channel, index) => Math.round(channel + (upper[1][index] - channel) * progress))
  return `rgb(${rgb.join(', ')})`
}

function markerIcon(temperature) {
  return L.divIcon({
    className: 'weather-map-icon',
    html: `<span style="--temperature-color:${colorForTemperature(temperature)}"></span>`,
    iconSize: [28, 38],
    iconAnchor: [14, 36],
  })
}

function emitSelectedPoint(event) {
  const { lat, lng } = event.latlng
  marker.setLatLng(event.latlng)
  heatCircle.setLatLng(event.latlng)
  emit('select', { latitude: lat, longitude: lng })
}

onMounted(() => {
  const center = [props.latitude, props.longitude]
  map = L.map(element.value).setView(center, 11)
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>',
  }).addTo(map)
  const color = colorForTemperature(props.temperature)
  heatCircle = L.circle(center, { radius: 18000, color, weight: 1, fillColor: color, fillOpacity: 0.24 }).addTo(map)
  marker = L.marker(center, { draggable: true, icon: markerIcon(props.temperature), title: props.location }).addTo(map)
  marker.on('dragend', () => emitSelectedPoint({ latlng: marker.getLatLng() }))
  map.on('click', emitSelectedPoint)
  requestAnimationFrame(() => map?.invalidateSize())
})

watch(() => [props.latitude, props.longitude, props.temperature, props.location], ([latitude, longitude, temperature, location]) => {
  if (!map || !marker || !heatCircle) return
  const point = L.latLng(latitude, longitude)
  marker.setLatLng(point)
  marker.setIcon(markerIcon(temperature))
  marker.options.title = location
  heatCircle.setLatLng(point)
  const color = colorForTemperature(temperature)
  heatCircle.setStyle({ color, fillColor: color })
  map.panTo(point)
}, { flush: 'post' })

onBeforeUnmount(() => {
  map?.remove()
  map = undefined
})
</script>

<template>
  <div ref="element" class="weather-map-canvas" role="application" :aria-label="`Interactive weather map around ${location}. Click the map or drag the marker to move the location.`"></div>
</template>

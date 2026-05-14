<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <section class="hero">
        <p class="tag">Open-Meteo API</p>
        <h1>Prakiraan Cuaca Jakarta</h1>
        <p>
          Aplikasi sederhana untuk menampilkan data suhu per jam berdasarkan
          field time dan temperature_2m.
        </p>
      </section>

      <section v-if="loading" class="state-box">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Memuat data cuaca...</p>
      </section>

      <section v-else-if="errorMessage" class="state-box error">
        <h2>Data gagal dimuat</h2>
        <p>{{ errorMessage }}</p>
      </section>

      <template v-else>
        <section class="summary">
          <div class="summary-card main">
            <span>Suhu Pertama</span>
            <strong>{{ latestWeather?.temperature }}°C</strong>
            <small>
              {{ latestWeather ? formatTime(latestWeather.time) : "-" }}
            </small>
          </div>

          <div class="summary-card">
            <span>Rata-rata</span>
            <strong>{{ averageTemp }}°C</strong>
            <small>Dari 24 jam data</small>
          </div>

          <div class="summary-card">
            <span>Tertinggi</span>
            <strong>{{ maxTemp }}°C</strong>
            <small>Suhu maksimum</small>
          </div>

          <div class="summary-card">
            <span>Terendah</span>
            <strong>{{ minTemp }}°C</strong>
            <small>Suhu minimum</small>
          </div>
        </section>

        <section class="section-title">
          <h2>Data Cuaca Per Jam</h2>
          <p>Menampilkan field time dan temperature_2m</p>
        </section>

        <ion-list lines="none" class="weather-list">
          <ion-item
            v-for="item in weatherData"
            :key="item.time"
            class="weather-item"
          >
            <ion-label>
              <h2>{{ formatTime(item.time) }}</h2>
              <p>time: {{ item.time }}</p>
              <p>temperature_2m: {{ item.temperature }} °C</p>
            </ion-label>

            <ion-badge :class="getTemperatureClass(item.temperature)">
              {{ item.temperature }}°C
            </ion-badge>
          </ion-item>
        </ion-list>
      </template>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
  IonBadge,
  IonSpinner,
} from "@ionic/vue";

import { ref, computed, onMounted } from "vue";
import axios from "axios";

interface WeatherItem {
  time: string;
  temperature: number;
}

const weatherData = ref<WeatherItem[]>([]);
const loading = ref(true);
const errorMessage = ref("");

const apiUrl =
  "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

const getWeatherData = async () => {
  try {
    loading.value = true;
    errorMessage.value = "";

    const response = await axios.get(apiUrl);

    const times = response.data.hourly.time;
    const temperatures = response.data.hourly.temperature_2m;

    weatherData.value = times
      .slice(0, 24)
      .map((time: string, index: number) => {
        return {
          time: time,
          temperature: temperatures[index],
        };
      });
  } catch (error) {
    errorMessage.value = "Data cuaca tidak berhasil diambil dari API.";
    console.error(error);
  } finally {
    loading.value = false;
  }
};

const latestWeather = computed(() => {
  return weatherData.value.length > 0 ? weatherData.value[0] : null;
});

const temperatures = computed(() => {
  return weatherData.value.map((item) => item.temperature);
});

const averageTemp = computed(() => {
  if (temperatures.value.length === 0) return "-";

  const total = temperatures.value.reduce((sum, temp) => sum + temp, 0);
  return (total / temperatures.value.length).toFixed(1);
});

const maxTemp = computed(() => {
  if (temperatures.value.length === 0) return "-";

  return Math.max(...temperatures.value).toFixed(1);
});

const minTemp = computed(() => {
  if (temperatures.value.length === 0) return "-";

  return Math.min(...temperatures.value).toFixed(1);
});

const formatTime = (time: string) => {
  return new Date(time).toLocaleString("id-ID", {
    day: "2-digit",
    month: "long",
    year: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  });
};

const getTemperatureClass = (temperature: number) => {
  if (temperature >= 32) return "hot";
  if (temperature >= 28) return "warm";
  return "normal";
};

onMounted(() => {
  getWeatherData();
});
</script>

<style scoped>
.hero {
  padding: 26px 18px;
  background: linear-gradient(135deg, #005bea, #00c6fb);
  color: white;
}

.tag {
  margin: 0 0 8px;
  font-size: 12px;
  letter-spacing: 1px;
  text-transform: uppercase;
  opacity: 0.9;
}

.hero h1 {
  margin: 0;
  font-size: 26px;
  font-weight: 700;
}

.hero p {
  margin: 8px 0 0;
  font-size: 14px;
  line-height: 1.5;
}

.summary {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  padding: 16px;
}

.summary-card {
  background: white;
  border-radius: 18px;
  padding: 16px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
}

.summary-card.main {
  grid-column: span 2;
  background: #eef6ff;
}

.summary-card span {
  display: block;
  font-size: 13px;
  color: #666;
  margin-bottom: 6px;
}

.summary-card strong {
  display: block;
  font-size: 30px;
  color: #111;
}

.summary-card small {
  display: block;
  margin-top: 6px;
  font-size: 12px;
  color: #777;
}

.section-title {
  padding: 0 16px 10px;
}

.section-title h2 {
  margin: 0;
  font-size: 18px;
}

.section-title p {
  margin: 4px 0 0;
  font-size: 13px;
  color: #666;
}

.weather-list {
  padding: 0 12px 24px;
  background: transparent;
}

.weather-item {
  --background: white;
  --padding-start: 16px;
  --inner-padding-end: 14px;
  margin-bottom: 10px;
  border-radius: 18px;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.06);
}

.weather-item h2 {
  font-size: 16px;
  font-weight: 700;
  margin-bottom: 6px;
}

.weather-item p {
  margin: 3px 0;
  font-size: 13px;
  color: #666;
}

ion-badge {
  padding: 8px 11px;
  border-radius: 999px;
  font-size: 13px;
}

ion-badge.hot {
  --background: #f94144;
  --color: white;
}

ion-badge.warm {
  --background: #f8961e;
  --color: white;
}

ion-badge.normal {
  --background: #277da1;
  --color: white;
}

.state-box {
  margin: 40px 16px;
  padding: 28px 18px;
  text-align: center;
  background: white;
  border-radius: 18px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
}

.state-box p {
  color: #666;
}

.state-box.error h2 {
  color: #d62828;
}
</style>

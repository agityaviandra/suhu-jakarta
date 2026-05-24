<template>
  <ion-page>
    <ion-content :fullscreen="true">
      <div class="app-container">
        <header class="header fade-in">
          <h1 class="title">Cuaca Jakarta</h1>
          <p class="subtitle">{{ currentDate }} &bull; Jakarta, Indonesia</p>
        </header>

        <div v-if="isLoading" class="loading-container pulse">
          <div class="skeleton-header">
            <div class="skeleton-title"></div>
            <div class="skeleton-subtitle"></div>
          </div>
          
          <div class="divider"></div>
          
          <div class="skeleton-list">
            <div v-for="i in 5" :key="i" class="skeleton-row">
              <div class="skeleton-time"></div>
              <div class="skeleton-spacer"></div>
              <div class="skeleton-emoji"></div>
              <div class="skeleton-temp"></div>
            </div>
          </div>
        </div>

        <div v-else-if="error" class="error-state fade-in">
          <p class="error-msg">{{ error }}</p>
          <ion-button fill="outline" color="dark" class="retry-btn" @click="ambilData">Coba Lagi</ion-button>
        </div>

        <main v-else class="content-area">
          <section v-if="currentWeather" class="current-highlight fade-in">
            <div class="current-main">
              <span class="current-temp" :class="currentWeather.isWarm ? 'text-warm' : 'text-cool'">
                {{ currentWeather.temperature }}
              </span>
              <span class="current-degree" :class="currentWeather.isWarm ? 'text-warm' : 'text-cool'">°</span>
            </div>
            <p class="current-desc">
              <span class="current-emoji">{{ currentWeather.emoji }}</span>
              {{ currentWeather.condition }} saat ini. Angin tenang, kelembapan normal.
            </p>
          </section>

          <div class="divider fade-in"></div>

          <section class="forecast-section">
            <h2 class="section-title fade-in">Prakiraan 24 Jam ke Depan</h2>
            <div class="forecast-list">
              <div 
                v-for="(item, index) in forecastList" 
                :key="index"
                class="weather-card fade-in"
                :class="{ 'is-warm': item.isWarm, 'is-cool': !item.isWarm }"
                :style="{ animationDelay: `${index * 0.03}s` }"
              >
                <div class="time-section">
                  <span class="hour">{{ item.displayHour }}</span>
                  <span class="date">{{ item.displayDate }}</span>
                </div>
                
                <div class="condition-section">
                  <span class="emoji" :title="item.condition">{{ item.emoji }}</span>
                  <span class="condition-name">{{ item.condition }}</span>
                </div>
                
                <div class="temp-section">
                  <span class="temp-val">{{ item.temperature }}</span>
                  <span class="temp-unit">°</span>
                </div>
              </div>
            </div>
          </section>
        </main>
        
        <footer class="footer fade-in">
          <p>Data disediakan secara otomatis oleh Open-Meteo API.</p>
        </footer>
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonContent,
  IonPage,
  IonButton
} from '@ionic/vue';
import { defineComponent } from 'vue';
import EndPointAccess from '@/services/EndPointAccess';

interface WeatherItem {
  rawTime: Date;
  displayHour: string;
  displayDate: string;
  temperature: number;
  rawTemperature: number;
  isWarm: boolean;
  emoji: string;
  condition: string;
}

export default defineComponent({
  name: 'Home',
  components: {
    IonContent,
    IonPage,
    IonButton
  },
  data() {
    return {
      forecastList: [] as WeatherItem[],
      currentWeather: null as WeatherItem | null,
      isLoading: false,
      error: null as string | null
    };
  },
  computed: {
    currentDate(): string {
      return new Date().toLocaleDateString('id-ID', {
        weekday: 'long',
        day: 'numeric',
        month: 'long',
        year: 'numeric'
      });
    }
  },
  mounted() {
    this.ambilData();
  },
  methods: {
    ambilData() {
      this.isLoading = true;
      this.error = null;
      
      const endpointUrl = `${import.meta.env.VITE_API_ENDPOINT}` + `/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m`;
      const resData = new EndPointAccess(endpointUrl);
      
      resData.getRes()
        .then((response: any) => {
          if (response.data && response.data.hourly) {
            const times: string[] = response.data.hourly.time;
            const temps: number[] = response.data.hourly.temperature_2m;
            
            const now = new Date();
            const formattedData: WeatherItem[] = [];

            for (let i = 0; i < times.length; i++) {
              const timeStr = times[i];
              const temp = temps[i];
              const itemDate = new Date(timeStr);

              const oneHourAgo = new Date(now.getTime() - 60 * 60 * 1000);
              if (itemDate < oneHourAgo) {
                continue;
              }

              const displayHour = itemDate.toLocaleTimeString('id-ID', {
                hour: '2-digit',
                minute: '2-digit',
                hour12: false
              }).replace(':', '.');

              const displayDate = itemDate.toLocaleDateString('id-ID', {
                weekday: 'long',
                day: 'numeric',
                month: 'short'
              });

              let emoji = '⛅';
              let condition = 'Cerah Berawan';
              if (temp >= 33) {
                emoji = '☀️';
                condition = 'Cerah';
              } else if (temp >= 30) {
                emoji = '🌤️';
                condition = 'Cerah Berawan';
              } else if (temp <= 26) {
                emoji = '🌧️';
                condition = 'Hujan Ringan';
              } else if (temp <= 28) {
                emoji = '☁️';
                condition = 'Mendung';
              }

              formattedData.push({
                rawTime: itemDate,
                displayHour,
                displayDate,
                temperature: Math.round(temp),
                rawTemperature: temp,
                isWarm: temp >= 30,
                emoji,
                condition
              });

              if (formattedData.length >= 24) {
                break;
              }
            }

            this.forecastList = formattedData;
            this.currentWeather = formattedData[0] || null;
          } else {
            this.error = 'Format data dari API cuaca tidak valid.';
          }
        })
        .catch((err: any) => {
          console.error(err);
          this.error = err.message || 'Gagal mengambil data prakiraan cuaca Jakarta. Silakan coba beberapa saat lagi.';
        })
        .finally(() => {
          this.isLoading = false;
        });
    }
  }
});
</script>

<style scoped>
.app-container {
  width: 100%;
  max-width: 580px;
  margin: 0 auto;
  min-height: 100%;
  display: flex;
  flex-direction: column;
  padding: var(--space-xl) var(--space-md);
}

.content-area {
  display: flex;
  flex-direction: column;
}

.header {
  margin-top: var(--space-lg);
  margin-bottom: var(--space-xl);
  text-align: left;
}

.title {
  font-family: var(--font-display);
  font-size: 3rem;
  font-weight: 300;
  line-height: 1.1;
  color: var(--text-primary);
  letter-spacing: -0.03em;
  margin: 0 0 var(--space-xs) 0;
}

.subtitle {
  font-size: 0.95rem;
  font-weight: 400;
  color: var(--text-secondary);
  letter-spacing: 0.02em;
  text-transform: capitalize;
  margin: 0;
}

.current-highlight {
  margin: var(--space-xl) 0;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  text-align: left;
}

.current-main {
  display: flex;
  align-items: flex-start;
  font-family: var(--font-display);
  font-weight: 200;
  line-height: 0.9;
  letter-spacing: -0.05em;
  margin-bottom: var(--space-md);
}

.current-temp {
  font-size: 8rem;
  transition: var(--transition-smooth);
}

.current-degree {
  font-size: 4rem;
  margin-top: 10px;
  font-weight: 200;
}

.current-desc {
  font-size: 1.05rem;
  color: var(--text-secondary);
  font-weight: 400;
  max-width: 80%;
  display: flex;
  align-items: center;
  gap: var(--space-xs);
  margin: 0;
}

.current-emoji {
  font-size: 1.4rem;
}

.text-warm {
  color: var(--accent-warm);
}

.text-cool {
  color: var(--accent-cool);
}

.divider {
  height: 1px;
  background-color: var(--border-light);
  border: none;
  margin: var(--space-lg) 0;
}

.forecast-section {
  display: flex;
  flex-direction: column;
  margin-bottom: var(--space-xl);
}

.section-title {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: var(--text-secondary);
  font-weight: 600;
  margin: 0 0 var(--space-md) 0;
}

.forecast-list {
  display: flex;
  flex-direction: column;
}

.weather-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-md) var(--space-xs);
  border-bottom: 1px solid var(--border-light);
  background-color: transparent;
  transition: var(--transition-subtle);
  border-radius: var(--radius-sm);
}

.weather-card:hover {
  background-color: var(--bg-secondary);
  padding-left: var(--space-sm);
  padding-right: var(--space-sm);
}

.time-section {
  display: flex;
  flex-direction: column;
  text-align: left;
}

.hour {
  font-size: 1.1rem;
  font-weight: 500;
  color: var(--text-primary);
  line-height: 1.2;
}

.date {
  font-size: 0.75rem;
  color: var(--text-secondary);
  text-transform: capitalize;
  margin-top: 2px;
}

.condition-section {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  flex: 1;
  padding-left: var(--space-lg);
}

.emoji {
  font-size: 1.3rem;
  line-height: 1;
  user-select: none;
}

.condition-name {
  font-size: 0.85rem;
  color: var(--text-secondary);
  font-weight: 400;
}

.temp-section {
  display: flex;
  align-items: flex-start;
  font-family: var(--font-display);
  font-weight: 400;
  line-height: 1;
  transition: var(--transition-smooth);
}

.temp-val {
  font-size: 2rem;
}

.temp-unit {
  font-size: 1.1rem;
  margin-top: 2px;
  font-weight: 300;
}

.is-warm .temp-section {
  color: var(--accent-warm);
}

.is-cool .temp-section {
  color: var(--accent-cool);
}

.loading-container {
  width: 100%;
}

.skeleton-header {
  margin-top: var(--space-lg);
  margin-bottom: var(--space-xl);
}

.skeleton-title {
  height: 48px;
  width: 60%;
  background-color: var(--border-light);
  border-radius: var(--radius-sm);
  margin-bottom: var(--space-sm);
}

.skeleton-subtitle {
  height: 18px;
  width: 40%;
  background-color: var(--border-light);
  border-radius: var(--radius-sm);
}

.skeleton-list {
  display: flex;
  flex-direction: column;
}

.skeleton-row {
  display: flex;
  align-items: center;
  padding: var(--space-md) var(--space-xs);
  border-bottom: 1px solid var(--border-light);
}

.skeleton-time {
  height: 20px;
  width: 80px;
  background-color: var(--border-light);
  border-radius: var(--radius-sm);
}

.skeleton-spacer {
  flex: 1;
}

.skeleton-emoji {
  height: 24px;
  width: 24px;
  background-color: var(--border-light);
  border-radius: 50%;
  margin-right: var(--space-md);
}

.skeleton-temp {
  height: 24px;
  width: 40px;
  background-color: var(--border-light);
  border-radius: var(--radius-sm);
}

.error-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: var(--space-2xl) var(--space-md);
  text-align: center;
}

.error-msg {
  font-size: 1rem;
  color: var(--text-secondary);
  margin-bottom: var(--space-md);
}

.retry-btn {
  --border-radius: var(--radius-sm);
  --color: var(--text-primary);
  --border-color: var(--text-primary);
  font-weight: 500;
}

.footer {
  margin-top: auto;
  padding-top: var(--space-xl);
  border-top: 1px solid var(--border-light);
  text-align: left;
}

.footer p {
  font-size: 0.75rem;
  color: var(--text-secondary);
  margin: 0;
}

@media (max-width: 480px) {
  .title {
    font-size: 2.4rem;
  }
  .header {
    margin-top: var(--space-lg);
    margin-bottom: var(--space-lg);
  }
  .current-temp {
    font-size: 6.5rem;
  }
  .current-degree {
    font-size: 3.2rem;
  }
  .current-highlight {
    margin: var(--space-lg) 0;
  }
  .condition-name {
    display: none;
  }
  .condition-section {
    padding-left: var(--space-md);
  }
}
</style>
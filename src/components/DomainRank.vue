<script setup>
import { ref } from 'vue'
import {
  Chart,
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
} from 'chart.js'

Chart.register(
  LineController,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
)

const domain = ref('')
const labels = ref([])
const datasets = ref([])
const latestRanks = ref({})
const chartRef = ref(null)
let chartInstance = null
let isLoading = ref(false)
let noRankMessages = ref({})

const API_BASE = import.meta.env.VITE_API_BASE

function randomColor() {
  return `hsl(${Math.floor(Math.random() * 360)}, 70%, 50%)`
}

async function fetchRank() {
  // Reset old values
  labels.value = []
  datasets.value = []
  latestRanks.value = {}

  const domainList = domain.value
    .split(',')
    .map((d) => d.trim().toLowerCase())
    .filter((d) => d.length > 0)

  for (const d of domainList) {
    await fetchSingleDomain(d)
  }

  renderChart()
}

async function fetchSingleDomain(d) {
  // Start loading...
  isLoading.value = true

  try {
    const response = await fetch(`${API_BASE}/ranking/${d}`)
    if (!response.ok) throw new Error('API Error')

    const data = await response.json()

    if (!data.ranks || data.ranks.length === 0) {
      noRankMessages.value[d] =
        'This domain is currently outside Tranco’s Top 1M, but may appear occasionally in historical rankings.'
      return
    }

    noRankMessages.value = {}

    latestRanks.value[d] = data.ranks[0]

    const domainLabels = data.labels
    const domainRanks = data.ranks

    if (labels.value.length === 0) {
      labels.value = domainLabels
    }

    if (labels.value.length === 0) {
      labels.value = data.labels
    }

    const minLength = Math.min(labels.value.length, domainLabels.length)

    labels.value = labels.value.slice(-minLength)

    const alignedRanks = domainRanks.slice(-minLength)

    datasets.value.push({
      label: d,
      data: alignedRanks,
      borderColor: randomColor(),
      backgroundColor: randomColor(),
      pointRadius: 3,
      tension: 0.3,
    })

    isLoading.value = false
  } catch (err) {
    isLoading.value = false
    console.error('Error fetching', d, err)
  } finally {
    isLoading.value = false
  }
}

function renderChart() {
  if (chartInstance) chartInstance.destroy()

  chartInstance = new Chart(chartRef.value, {
    type: 'line',
    data: {
      labels: labels.value,
      datasets: datasets.value,
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: {
          display: true,
          position: 'top',
          labels: {
            padding: 20,
            usePointStyle: true,
            font: {
              size: 12,
              weight: '500'
            }
          }
        },
        tooltip: {
          backgroundColor: 'rgba(255, 255, 255, 0.95)',
          titleColor: '#374151',
          bodyColor: '#374151',
          borderColor: '#e5e7eb',
          borderWidth: 1,
          cornerRadius: 8,
          displayColors: true,
          padding: 12
        }
      },
      scales: {
        y: {
          reverse: false,
          title: {
            display: true,
            text: 'Rank',
            font: {
              size: 14,
              weight: '600'
            },
            color: '#374151'
          },
          grid: {
            color: '#f3f4f6',
            drawBorder: false
          },
          ticks: {
            color: '#6b7280',
            font: {
              size: 11
            }
          }
        },
        x: {
          title: {
            display: true,
            text: 'Time Period',
            font: {
              size: 14,
              weight: '600'
            },
            color: '#374151'
          },
          grid: {
            color: '#f3f4f6',
            drawBorder: false
          },
          ticks: {
            color: '#6b7280',
            font: {
              size: 11
            },
            maxTicksLimit: 10
          }
        }
      },
      interaction: {
        intersect: false,
        mode: 'index'
      }
    },
  })
}
</script>

<template>
  <div v-if="isLoading" class="loading-overlay">
    <div class="spinner"></div>
    <p class="loading-text">Fetching rank data...</p>
  </div>

  <div class="page">
    <div class="header">
      <h1 class="title">Get your domain rank</h1>
      <p class="subtitle">It uses tranco api to get ranking data under the hood.</p>
    </div>

    <div class="search-card">
      <div class="search">
        <input
          v-model="domain"
          placeholder="meta.com, google.com"
          class="input"
          @keyup.enter="fetchRank"
        />
        <button class="btn" @click="fetchRank" :disabled="isLoading">
          <span v-if="!isLoading">Get Rank</span>
          <span v-else>Loading...</span>
        </button>
      </div>
    </div>

    <div v-if="latestRanks && Object.keys(latestRanks).length" class="results-card">
      <h3 class="results-title">Latest Rankings</h3>
      <div class="rank-item" v-for="(rank, domain) in latestRanks" :key="domain">
        <span class="rank-badge">#{{ rank.toLocaleString() }}</span>
        <span class="domain-name">{{ domain }}</span>
      </div>
    </div>

    <!-- NO RANK MESSAGE -->
    <div v-if="Object.keys(noRankMessages).length" class="no-rank-card">
      <div class="no-rank-item" v-for="(msg, domain) in noRankMessages" :key="domain">
        <strong class="domain-name">{{ domain }}</strong>
        <p class="no-rank-message">{{ msg }}</p>
      </div>
    </div>

    <!-- CHART -->
    <div v-if="datasets.length" class="chart-card">
      <h3 class="chart-title">Ranking Trends</h3>
      <div class="chart-container">
        <canvas ref="chartRef"></canvas>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.page {
  max-width: 1000px;
  margin: 0 auto;
  padding: 32px 24px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: #FFFFFF;
  min-height: 100vh;
}

.header {
  text-align: center;
  margin-bottom: 40px;
}

.title {
  font-size: 42px;
  font-weight: 700;
  color: #111827;
  margin: 0 0 12px 0;
  letter-spacing: -0.025em;
}

.subtitle {
  font-size: 18px;
  color: #6b7280;
  margin: 0;
  line-height: 1.6;
}

.search-card {
  background: #FFFFFF;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 32px;
  margin-bottom: 32px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
}

.search {
  display: flex;
  gap: 16px;
  align-items: center;
}

.input {
  flex: 1;
  padding: 16px 20px;
  font-size: 16px;
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  outline: none;
  transition: all 0.2s ease;
  background: #FFFFFF;
  color: #111827;
}

.input:focus {
  border-color: #C575E0;
  box-shadow: 0 0 0 3px rgba(197, 117, 224, 0.1);
}

.input::placeholder {
  color: #9ca3af;
}

.btn {
  background: #C575E0;
  color: #FFFFFF;
  padding: 16px 32px;
  border: none;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
  box-shadow: 0 2px 4px rgba(197, 117, 224, 0.2);
}

.btn:hover:not(:disabled) {
  background: #b461d1;
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(197, 117, 224, 0.3);
}

.btn:active:not(:disabled) {
  transform: translateY(0);
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.results-card {
  background: #FFFFFF;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 32px;
  margin-bottom: 32px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
}

.results-title {
  font-size: 20px;
  font-weight: 600;
  color: #111827;
  margin: 0 0 24px 0;
}

.rank-item {
  display: flex;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid #f3f4f6;
}

.rank-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.domain-name {
  font-size: 16px;
  font-weight: 600;
  color: #111827;
}

.rank-badge {
  background: #f3f4f6;
  color: #374151;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 600;
  margin-right: 20px;
}

.no-rank-card {
  background: #FFFFFF;
  border: 1px solid #fbbf24;
  border-radius: 16px;
  padding: 32px;
  margin-bottom: 32px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
}

.no-rank-item {
  padding: 16px 0;
  border-bottom: 1px solid #fef3c7;
}

.no-rank-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.no-rank-message {
  color: #92400e;
  font-size: 15px;
  margin: 8px 0 0 0;
  line-height: 1.5;
}

.chart-card {
  background: #FFFFFF;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
}

.chart-title {
  font-size: 20px;
  font-weight: 600;
  color: #111827;
  margin: 0 0 24px 0;
}

.chart-container {
  position: relative;
  height: 400px;
  width: 100%;
}

.loading-overlay {
  position: fixed;
  inset: 0;
  background: rgba(255, 255, 255, 0.074);
  backdrop-filter: blur(8px);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}

.spinner {
  width: 48px;
  height: 48px;
  border: 4px solid #f3f4f6;
  border-top-color: #C575E0;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

.loading-text {
  margin-top: 16px;
  font-size: 16px;
  color: #374151;
  font-weight: 500;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* Mobile responsiveness */
@media (max-width: 768px) {
  .page {
    padding: 24px 16px;
  }

  .title {
    font-size: 32px;
  }

  .subtitle {
    font-size: 16px;
  }

  .search-card,
  .results-card,
  .no-rank-card,
  .chart-card {
    padding: 24px;
    margin-bottom: 24px;
  }

  .search {
    flex-direction: column;
    gap: 12px;
  }

  .btn {
    width: 100%;
    justify-content: center;
  }

  .rank-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .rank-badge {
    align-self: flex-end;
  }

  .chart-container {
    height: 300px;
  }
}
</style>

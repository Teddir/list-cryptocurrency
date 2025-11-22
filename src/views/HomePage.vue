<template>
  <ion-page>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Cryptocurrency Market</ion-title>
        </ion-toolbar>
      </ion-header>

      <!-- Refresh Button -->
      <div v-if="!loading" class="refresh-container">
        <ion-button 
          @click="fetchCryptocurrencies" 
          :disabled="loading"
          fill="solid"
          color="primary"
          class="refresh-button"
        >
          <ion-icon :icon="refreshOutline" slot="start" v-if="!loading"></ion-icon>
          <ion-spinner v-if="loading" slot="start" name="crescent"></ion-spinner>
          {{ loading ? 'Loading...' : 'Refresh' }}
        </ion-button>
      </div>

      <!-- Loading State -->
      <div v-if="loading && cryptocurrencies.length === 0" class="state-container">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Loading cryptocurrency data...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="state-container">
        <ion-icon :icon="alertCircleOutline" size="large" color="danger"></ion-icon>
        <h2>Error Loading Data</h2>
        <p>{{ error }}</p>
        <ion-button @click="fetchCryptocurrencies" fill="outline" color="primary">
          Try Again
        </ion-button>
      </div>

      <!-- Cryptocurrency Table -->
      <ion-grid v-else-if="cryptocurrencies.length > 0" class="crypto-grid">
        <!-- Header Row -->
        <!-- <ion-row class="table-header">
          <ion-col size="1" class="header-col">Rank</ion-col>
          <ion-col size="6" class="header-col">Name</ion-col>
          <ion-col size="5" class="header-col text-right">USD Price</ion-col>
        </ion-row> -->

        <!-- Data Rows -->
        <ion-row 
          v-for="crypto in cryptocurrencies" 
          :key="crypto.id"
          :class="['crypto-row', { 'row-odd': crypto.rank % 2 === 1, 'row-even': crypto.rank % 2 === 0 }]"
        >
          <ion-col size="2" class="crypto-col">
            <div class="crypto-name">Rank</div>
            <div class="crypto-symbol">{{ crypto.rank }}</div>
          </ion-col>
          
          <ion-col size="6" class="crypto-col">
            <div class="crypto-name">{{ crypto.name }}</div>
            <div class="crypto-symbol">{{ crypto.symbol }}</div>
          </ion-col>

          <ion-col size="4" class="crypto-col">
            <div class="crypto-name">USD</div>
            <div class="crypto-symbol">{{ formatPrice(crypto.price_usd) }}</div>
          </ion-col>
        </ion-row>
      </ion-grid>

      <!-- Empty State -->
      <div v-else class="state-container">
        <ion-icon :icon="informationCircleOutline" size="large"></ion-icon>
        <p>No cryptocurrency data available</p>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { 
  IonContent, 
  IonHeader, 
  IonPage, 
  IonTitle, 
  IonToolbar,
  IonButton,
  IonGrid,
  IonRow,
  IonCol,
  IonIcon,
  IonSpinner
} from '@ionic/vue';
import { refreshOutline, alertCircleOutline, informationCircleOutline } from 'ionicons/icons';

interface Cryptocurrency {
  id: string;
  rank: number;
  name: string;
  symbol: string;
  price_usd: string;
}

const cryptocurrencies = ref<Cryptocurrency[]>([]);
const loading = ref(false);
const error = ref<string | null>(null);

const fetchCryptocurrencies = async () => {
  loading.value = true;
  error.value = null;

  try {
    const response = await fetch('https://api.coinlore.net/api/tickers/');
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const data = await response.json();
    
    if (data.data && Array.isArray(data.data)) {
      cryptocurrencies.value = data.data.map((item: any) => ({
        id: item.id,
        rank: parseInt(item.rank) || 0,
        name: item.name || 'Unknown',
        symbol: item.symbol || 'N/A',
        price_usd: item.price_usd || '0'
      }));
    } else {
      throw new Error('Invalid data format received from API');
    }
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Failed to fetch cryptocurrency data';
    console.error('Error fetching cryptocurrencies:', err);
  } finally {
    loading.value = false;
  }
};

const formatPrice = (price: string): string => {
  const numPrice = parseFloat(price);
  if (isNaN(numPrice)) return '0.00';
  
  if (numPrice < 0.01) {
    return numPrice.toFixed(6);
  } else if (numPrice < 1) {
    return numPrice.toFixed(4);
  } else {
    return numPrice.toLocaleString('en-US', {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2
    });
  }
};

onMounted(() => {
  fetchCryptocurrencies();
});
</script>

<style scoped>
.refresh-container {
  display: flex;
  justify-content: center;
  padding: 16px;
  background: var(--ion-background-color, #ffffff);
  position: sticky;
  top: 0;
  z-index: 10;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.refresh-button {
  --border-radius: 24px;
  font-weight: 600;
  min-width: 140px;
}

.state-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 48px 24px;
  text-align: center;
  min-height: 300px;
}

.state-container ion-spinner {
  margin-bottom: 16px;
}

.state-container h2 {
  margin: 16px 0 8px 0;
  font-size: 20px;
  font-weight: 600;
}

.state-container p {
  margin: 8px 0;
  color: var(--ion-color-medium, #666);
  font-size: 14px;
}

.crypto-grid {
  padding: 0;
}

.table-header {
  background-color: var(--ion-color-primary, #3880ff);
  color: white;
  font-weight: 600;
  padding: 12px 16px;
  margin: 0;
}

.header-col {
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 8px;
}

.header-col.text-right {
  text-align: right;
}

.crypto-row {
  margin: 0;
  padding: 12px 16px;
  min-height: 70px;
  align-items: center;
}

.crypto-row.row-odd {
  background-color: #fff9e6;
}

.crypto-row.row-even {
  background-color: #f8f8f8;
}

.crypto-col {
  padding: 8px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.crypto-name {
  font-size: 13px;
  font-weight: 400;
  margin-bottom: 4px;
  color: var(--ion-text-color, #000);
  line-height: 1.3;
}

.crypto-symbol {
  font-size: 18px;
  font-weight: 700;
  color: var(--ion-text-color, #000);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  line-height: 1.2;
}

/* Dark mode support */
@media (prefers-color-scheme: dark) {
  .crypto-row.row-odd {
    background-color: #2a2a1a;
  }
  
  .crypto-row.row-even {
    background-color: #1e1e1e;
  }
  
  .refresh-container {
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  }
}

/* Responsive adjustments */
@media (min-width: 768px) {
  .crypto-row {
    padding: 12px 24px;
  }
  
  .table-header {
    padding: 12px 24px;
  }
  
  .crypto-name {
    font-size: 14px;
  }
  
  .crypto-symbol {
    font-size: 20px;
  }
  
  .header-col {
    font-size: 16px;
  }
}
</style>

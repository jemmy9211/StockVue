<template>
  <div class="stock-view">
    <!-- Loading Overlay -->
    <transition name="fade">
      <div v-if="isLoading" class="loading-overlay">
        <div class="loading-spinner"></div>
      </div>
    </transition>

    <!-- Provider Panel -->
    <transition name="slide-down">
      <div v-if="showProviderPanel" class="provider-panel">
        <div class="provider-panel-header">
          <h4>API 來源管理</h4>
          <button @click="showProviderPanel = false" class="panel-close">&times;</button>
        </div>
        <div class="provider-list">
          <div 
            v-for="(provider, key) in apiProviders" 
            :key="key"
            :class="['provider-item', { 'active': currentApiProvider === key, 'disabled': provider.failCount >= 3 }]"
            @click="switchProvider(key)"
          >
            <div class="provider-info">
              <span class="provider-name">{{ provider.name }}</span>
              <span class="provider-rate">{{ provider.rateLimit }}</span>
            </div>
            <div class="provider-status">
              <span v-if="currentApiProvider === key" class="provider-badge current">使用中</span>
              <span v-else-if="provider.failCount >= 3" class="provider-badge failed">暫停</span>
              <span v-else-if="!provider.apiKey && provider.requiresKey && !useProxy" class="provider-badge no-key">未設定</span>
              <span v-else class="provider-badge ready">可用</span>
            </div>
          </div>
        </div>
        <div class="provider-panel-footer">
          <button @click="resetAllProviders" class="reset-btn">重置所有來源狀態</button>
        </div>
      </div>
    </transition>

    <!-- Finnhub Settings Modal -->
    <FinnhubSettingsModal
      :visible="showSettingsModal"
      :api-key="finnhubApiKey"
      @close="showSettingsModal = false"
      @save="saveFinnhubKey"
      @clear="clearFinnhubKey"
    />

    <!-- Header -->
    <header class="header">
      <div class="header-top">
        <h1 class="app-title">StockView</h1>

        <div class="search-area">
          <div class="search-box">
            <svg class="search-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/>
            </svg>
            <input 
              type="text" 
              v-model="searchQuery" 
              @input="handleSearchInput"
              @keyup.enter="updateStockSymbol" 
              @keydown.down="navigateSuggestions('down')"
              @keydown.up="navigateSuggestions('up')"
              @blur="hideSuggestions"
              @focus="showSuggestionsIfAvailable"
              placeholder="搜尋股票代號或名稱..."
              class="search-input"
              autocomplete="off"
            />
            <button @click="updateStockSymbol" class="search-submit" :disabled="isLoading">
              <span v-if="!isLoading">&rarr;</span>
              <span v-else class="btn-loading"></span>
            </button>

            <!-- Suggestions Dropdown -->
            <div v-if="showSuggestions && suggestions.length > 0" class="suggestions-dropdown">
              <div 
                v-for="(suggestion, index) in suggestions" 
                :key="suggestion.symbol"
                :class="['suggestion-item', { 'highlighted': index === highlightedIndex }]"
              @mousedown.prevent="selectSuggestion(suggestion)"
              @click.stop="selectSuggestion(suggestion)"
                @mouseenter="highlightedIndex = index"
              >
                <span class="suggestion-symbol">{{ suggestion.symbol }}</span>
                <span class="suggestion-name">{{ suggestion.name }}</span>
              </div>
            </div>
            <div v-else-if="noResults && !isLoadingSuggestions && searchQuery.trim().length > 0" class="suggestions-dropdown">
              <div class="suggestion-item no-results">
                找不到 "{{ searchQuery.toUpperCase() }}"
              </div>
            </div>
          </div>
        </div>

        <div class="header-meta">
          <div class="quick-stocks">
            <button 
              v-for="stock in popularStocks" 
              :key="stock"
              @click="quickSelectStock(stock)"
              :class="['quick-btn', { 'active': stockSymbol === stock }]"
            >
              {{ stock }}
            </button>
          </div>
          <div class="api-status" :class="apiStatusClass" @click="showProviderPanel = !showProviderPanel">
            <span class="api-status-dot"></span>
            <span class="api-status-text">{{ apiStatusText }}</span>
            <span v-if="failoverCount > 0" class="api-fallback-badge">fallback x{{ failoverCount }}</span>
          </div>
          <button
            type="button"
            class="settings-btn"
            :class="{ configured: hasFinnhubKey }"
            @click="showSettingsModal = true"
            title="設定 Finnhub API Key（即時報價）"
            aria-label="設定 Finnhub API Key"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="3"/>
              <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/>
            </svg>
            <span class="settings-label">{{ hasFinnhubKey ? 'Finnhub' : '設定 Key' }}</span>
            <span v-if="hasFinnhubKey" class="settings-dot"></span>
          </button>
        </div>
      </div>

      <div class="header-info">
        <div class="stock-summary">
          <span class="stock-symbol-display">{{ stockSymbol }}</span>
          <span class="stock-name-display">{{ stockName }}</span>
          <span class="stock-price">${{ displayPrice }}</span>
          <span class="stock-change" :class="priceChangeClass">{{ priceChange }}</span>
          <div class="change-periods">
            <button 
              v-for="period in changePeriods" 
              :key="period.value"
              :class="['period-btn', { 'active': selectedChangePeriod === period.value }]"
              @click="selectedChangePeriod = period.value"
            >
              {{ period.label }}
            </button>
          </div>
        </div>
        <div class="date-controls">
          <div class="date-presets">
            <button @click="setDateRange('1M')" :class="['preset-btn', { active: activeDateRange === '1M' }]">1M</button>
            <button @click="setDateRange('3M')" :class="['preset-btn', { active: activeDateRange === '3M' }]">3M</button>
            <button @click="setDateRange('6M')" :class="['preset-btn', { active: activeDateRange === '6M' }]">6M</button>
            <button @click="setDateRange('1Y')" :class="['preset-btn', { active: activeDateRange === '1Y' }]">1Y</button>
            <button @click="setDateRange('YTD')" :class="['preset-btn', { active: activeDateRange === 'YTD' }]">YTD</button>
          </div>
          <div class="date-inputs">
            <input type="date" v-model="startDate" @change="activeDateRange = ''; fetchStockData()" class="date-input">
            <span class="date-sep">—</span>
            <input type="date" v-model="endDate" @change="activeDateRange = ''; fetchStockData()" class="date-input">
          </div>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <div class="content-wrapper">
      <main class="main-content">
        <LiveQuoteBar
          :symbol="stockSymbol"
          :quote="liveQuote"
          :has-key="hasFinnhubKey"
          :is-fetching="isFetchingQuote"
          :error="liveQuoteError"
          :last-updated="liveQuoteUpdatedAt"
          :stream-status="streamStatus"
          @refresh="restartQuoteStream"
          @open-settings="showSettingsModal = true"
        />
        <div class="chart-container" ref="chartContainer">
          <LineChart
            :data="ohlcv"
            :width="chartWidth"
            :height="chartHeight"
          />
        </div>
        <div class="volume-bar" v-if="latestVolume">
          <span class="vol-item">
            <span class="vol-label">Vol</span>
            <span class="vol-value">{{ formatVolume(latestVolume) }}</span>
          </span>
          <span class="vol-item">
            <span class="vol-label">High</span>
            <span class="vol-value up">${{ latestHigh }}</span>
          </span>
          <span class="vol-item">
            <span class="vol-label">Low</span>
            <span class="vol-value down">${{ latestLow }}</span>
          </span>
        </div>
      </main>

      <aside class="sidebar">
        <InvestmentAdvisor 
          :rsi="rsi"
          :ma50="ma50"
          :current-price="displayPrice"
          :macd="macd"
          :signal-line="signalLine"
        />
        <div class="stats-card">
          <h4 class="stats-title">統計數據</h4>
          <div class="stats-grid">
            <div class="stat-item">
              <span class="stat-label">52W High</span>
              <span class="stat-value">${{ week52High || '--' }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">52W Low</span>
              <span class="stat-value">${{ week52Low || '--' }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">Avg Volume</span>
              <span class="stat-value">{{ formatVolume(avgVolume) || '--' }}</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">數據天數</span>
              <span class="stat-value">{{ ohlcv.length }}d</span>
            </div>
          </div>
        </div>
      </aside>
    </div>

    <!-- Error Toast -->
    <transition name="slide-up">
      <div v-if="errorMessage" class="error-toast">
        {{ errorMessage }}
        <button @click="errorMessage = ''" class="error-close">&times;</button>
      </div>
    </transition>
  </div>
</template>

<script>
import axios from 'axios';
import InvestmentAdvisor from '@/components/InvestmentAdvisor.vue';
import LineChart from '@/components/LineChart.vue';
import FinnhubSettingsModal from '@/components/FinnhubSettingsModal.vue';
import LiveQuoteBar from '@/components/LiveQuoteBar.vue';
import { COMMON_TICKERS } from '@/data/tickers.js';

const ENV = import.meta.env || {};
const IS_DEV = ENV.DEV === true;
const ENV_USE_PROXY = ENV.VITE_USE_PROXY;
const FINNHUB_KEY_STORAGE = 'stockvue_finnhub_api_key';
const MAX_STREAM_SYMBOLS = 50;

export default {
  name: 'HomeView',
  components: { InvestmentAdvisor, LineChart, FinnhubSettingsModal, LiveQuoteBar },
  data() {
    const today = new Date();
    const lastYear = new Date(today.getFullYear() - 1, today.getMonth(), today.getDate());
    return {
      useProxy: ENV_USE_PROXY === 'true' || (IS_DEV && ENV_USE_PROXY !== 'false'),
      isDev: IS_DEV,
      apiProxyBase: ENV.VITE_API_PROXY_BASE || '/api',
      chartWidth: window.innerWidth - (window.innerWidth > 1200 ? 360 : (window.innerWidth > 992 ? 320 : 0)) - 2,
      chartHeight: window.innerWidth <= 768
        ? Math.min(window.innerWidth * 0.6, 320)
        : window.innerHeight - 200,
      stockName: 'Apple Inc.',
      currentPrice: 0,
      ohlcv: [],
      startDate: lastYear.toISOString().split('T')[0],
      endDate: today.toISOString().split('T')[0],
      stockSymbol: 'AAPL',
      searchQuery: 'AAPL',
      activeDateRange: '1Y',
      rsi: null,
      ma50: null,
      macd: null, 
      signalLine: null,
      suggestions: [],
      showSuggestions: false,
      isLoadingSuggestions: false,
      highlightedIndex: -1,
      searchTimeout: null,
      searchRequestId: 0,
      noResults: false,
      selectedChangePeriod: 1,
      changePeriods: [
        { label: '1天', value: 1 },
        { label: '5天', value: 5 },
        { label: '1月', value: 30 },
        { label: '6月', value: 180 }
      ],
      // New state variables
      isLoading: false,
      errorMessage: '',
      apiStatus: 'ok', // 'ok', 'warning', 'error'
      popularStocks: ['AAPL', 'MSFT', 'GOOGL', 'NVDA', 'TSLA', 'META', 'AMZN'],
      marketSummary: [
        { symbol: 'S&P 500', price: '--', change: 0 },
        { symbol: 'NASDAQ', price: '--', change: 0 },
        { symbol: 'DOW', price: '--', change: 0 },
      ],
      // API configuration - supports multiple providers with auto-fallback
      apiProviders: {
        polygon: {
          name: 'Polygon.io',
          baseUrl: 'https://api.polygon.io',
          apiKey: ENV.VITE_POLYGON_API_KEY || '',
          rateLimit: '5 calls/min',
          requiresKey: true,
          failCount: 0,
          lastFailTime: null,
        },
        alphavantage: {
          name: 'Alpha Vantage',
          baseUrl: 'https://www.alphavantage.co',
          apiKey: ENV.VITE_ALPHA_VANTAGE_API_KEY || '',
          rateLimit: '25 calls/day',
          requiresKey: true,
          failCount: 0,
          lastFailTime: null,
        },
        twelvedata: {
          name: 'Twelve Data',
          baseUrl: 'https://api.twelvedata.com',
          apiKey: ENV.VITE_TWELVEDATA_API_KEY || '',
          rateLimit: '800 calls/day',
          requiresKey: true,
          failCount: 0,
          lastFailTime: null,
        },
        finnhub: {
          name: 'Finnhub',
          baseUrl: 'https://finnhub.io/api/v1',
          apiKey: ENV.VITE_FINNHUB_API_KEY || '',
          rateLimit: '60 calls/min',
          requiresKey: true,
          failCount: 0,
          lastFailTime: null,
        },
        stooq: {
          name: 'Stooq',
          baseUrl: 'https://stooq.com',
          apiKey: '',
          rateLimit: '無限制',
          requiresKey: false,
          failCount: 0,
          lastFailTime: null,
        },
      },
      // Provider priority order for fallback
      providerOrder: ['polygon', 'alphavantage', 'twelvedata', 'finnhub', 'stooq'],
      currentApiProvider: 'polygon',
      failoverCount: 0,
      showProviderPanel: false,
      // Cache
      dataCache: {},
      cacheTTL: 5 * 60 * 1000, // 5 分鐘快取
      searchCache: {},
      searchCacheTTL: 5 * 60 * 1000, // 5 分鐘快取
      // Finnhub live quote state (API key stored only in localStorage)
      finnhubApiKey: '',
      showSettingsModal: false,
      liveQuote: null,
      liveQuoteError: '',
      liveQuoteUpdatedAt: null,
      streamStatus: 'idle',
      quoteSocket: null,
      streamReconnectId: null,
      streamReconnectDelay: 2000,
      isFetchingQuote: false,
      quoteIntervalId: null,
      quoteRequestId: 0,
      chartResizeObserver: null,
    };
  },
  computed: {
    hasFinnhubKey() {
      return Boolean(this.finnhubApiKey && this.finnhubApiKey.trim());
    },
    displayPrice() {
      if (this.liveQuote && typeof this.liveQuote.c === 'number' && this.liveQuote.c > 0) {
        return this.liveQuote.c.toFixed(2);
      }
      return this.currentPrice;
    },
    apiUrl() {
      return this.buildApiUrl(this.currentApiProvider, this.stockSymbol, this.startDate, this.endDate);
    },
    priceChangeRaw() {
      if (!this.ohlcv || this.ohlcv.length < 2) return 0;
      
      const latestPrice = this.ohlcv[this.ohlcv.length - 1][4];
      const lookbackIndex = Math.max(0, this.ohlcv.length - 1 - this.selectedChangePeriod);
      const previousPrice = this.ohlcv[lookbackIndex][4];
      
      if (!previousPrice || previousPrice === 0) return 0;
      
      return (latestPrice - previousPrice) / previousPrice;
    },
    priceChange() {
      const change = this.priceChangeRaw;
      if (change === 0) return '0.00%';
      return `${change > 0 ? '+' : ''}${(change * 100).toFixed(2)}%`;
    },
    priceChangeClass() {
      if (this.priceChangeRaw > 0) return 'positive';
      if (this.priceChangeRaw < 0) return 'negative';
      return 'neutral';
    },
    apiStatusClass() {
      return `status-${this.apiStatus}`;
    },
    apiStatusText() {
      const provider = this.apiProviders[this.currentApiProvider];
      if (!provider) return '未知來源';
      const statusMessages = {
        ok: `${provider.name} 連線正常`,
        warning: `${provider.name} (已切換)`,
        error: `所有來源連線失敗`
      };
      return statusMessages[this.apiStatus] || provider.name;
    },
    latestVolume() {
      if (!this.ohlcv || this.ohlcv.length === 0) return 0;
      return this.ohlcv[this.ohlcv.length - 1][5];
    },
    latestHigh() {
      if (!this.ohlcv || this.ohlcv.length === 0) return '--';
      return this.ohlcv[this.ohlcv.length - 1][2].toFixed(2);
    },
    latestLow() {
      if (!this.ohlcv || this.ohlcv.length === 0) return '--';
      return this.ohlcv[this.ohlcv.length - 1][3].toFixed(2);
    },
    week52High() {
      if (!this.ohlcv || this.ohlcv.length === 0) return null;
      return Math.max(...this.ohlcv.map(d => d[2])).toFixed(2);
    },
    week52Low() {
      if (!this.ohlcv || this.ohlcv.length === 0) return null;
      return Math.min(...this.ohlcv.map(d => d[3])).toFixed(2);
    },
    avgVolume() {
      if (!this.ohlcv || this.ohlcv.length === 0) return 0;
      const sum = this.ohlcv.reduce((acc, d) => acc + d[5], 0);
      return Math.round(sum / this.ohlcv.length);
    }
  },
  watch: {
    stockSymbol(newSymbol, oldSymbol) {
      if (newSymbol && newSymbol !== oldSymbol) {
        this.resetLiveQuote();
        this.startQuoteStream();
      }
    },
  },
  methods: {
    // ====== Finnhub API Key (localStorage only) & WebSocket Live Quote Stream ======
    loadFinnhubKey() {
      try {
        const stored = window.localStorage.getItem(FINNHUB_KEY_STORAGE);
        this.finnhubApiKey = stored ? stored.trim() : '';
      } catch (e) {
        this.finnhubApiKey = '';
      }
    },
    saveFinnhubKey(key) {
      const trimmed = (key || '').trim();
      if (!trimmed) return;
      try {
        window.localStorage.setItem(FINNHUB_KEY_STORAGE, trimmed);
      } catch (e) {
        this.errorMessage = '無法寫入 localStorage，請確認瀏覽器允許儲存空間。';
      }
      this.finnhubApiKey = trimmed;
      this.showSettingsModal = false;
      this.resetLiveQuote();
      this.startQuoteStream();
      this.$nextTick(() => this.handleResize());
    },
    clearFinnhubKey() {
      try {
        window.localStorage.removeItem(FINNHUB_KEY_STORAGE);
      } catch (e) {
        // Ignore storage errors when clearing
      }
      this.finnhubApiKey = '';
      this.stopQuoteStream();
      this.resetLiveQuote();
      this.showSettingsModal = false;
      this.$nextTick(() => this.handleResize());
    },
    resetLiveQuote() {
      this.quoteRequestId++;
      this.liveQuote = null;
      this.liveQuoteError = '';
      this.liveQuoteUpdatedAt = null;
      this.isFetchingQuote = false;
    },
    restartQuoteStream() {
      this.resetLiveQuote();
      this.startQuoteStream();
    },
    startQuoteStream() {
      this.stopQuoteStream();
      if (!this.hasFinnhubKey || !this.stockSymbol) { this.streamStatus = 'idle'; return; }
      this.fetchLiveQuote();
      this.connectQuoteSocket();
    },
    connectQuoteSocket() {
      if (!this.hasFinnhubKey || !this.stockSymbol) return;
      const symbol = this.stockSymbol;
      const key = this.finnhubApiKey.trim();
      this.streamStatus = 'connecting';
      let socket;
      try {
        socket = new WebSocket(`wss://ws.finnhub.io?token=${encodeURIComponent(key)}`);
      } catch (e) {
        this.streamStatus = 'error';
        this.liveQuoteError = '無法建立 Finnhub 串流連線';
        return;
      }
      this.quoteSocket = socket;
      socket.onopen = () => {
        if (this.quoteSocket !== socket) return;
        [symbol].slice(0, MAX_STREAM_SYMBOLS).forEach(sym =>
          socket.send(JSON.stringify({ type: 'subscribe', symbol: sym })));
        this.streamStatus = 'waiting';
        this.streamReconnectDelay = 2000;
      };
      socket.onmessage = (event) => {
        if (this.quoteSocket !== socket) return;
        let msg;
        try { msg = JSON.parse(event.data); } catch (e) { return; }
        if (msg.type === 'ping') return;
        if (msg.type === 'error') {
          this.streamStatus = 'error';
          this.liveQuoteError = msg.msg ? `Finnhub 串流錯誤：${msg.msg}` : 'Finnhub 串流錯誤';
          return;
        }
        if (msg.type !== 'trade' || !Array.isArray(msg.data)) return;
        const trades = msg.data.filter(t => t && t.s === symbol && typeof t.p === 'number' && isFinite(t.p) && t.p > 0);
        if (!trades.length) return;
        const last = trades[trades.length - 1];
        const prev = this.liveQuote || {};
        const pc = typeof prev.pc === 'number' && prev.pc > 0 ? prev.pc : 0;
        const prices = trades.map(t => t.p);
        this.liveQuote = {
          c: last.p,
          d: pc > 0 ? last.p - pc : (prev.d || 0),
          dp: pc > 0 ? ((last.p - pc) / pc) * 100 : (prev.dp || 0),
          h: Math.max(typeof prev.h === 'number' && prev.h > 0 ? prev.h : last.p, ...prices),
          l: Math.min(typeof prev.l === 'number' && prev.l > 0 ? prev.l : last.p, ...prices),
          o: typeof prev.o === 'number' && prev.o > 0 ? prev.o : last.p,
          pc,
          t: last.t ? Math.floor(last.t / 1000) : Math.floor(Date.now() / 1000),
        };
        this.liveQuoteUpdatedAt = new Date();
        this.liveQuoteError = '';
        this.streamStatus = 'streaming';
      };
      socket.onerror = () => {
        if (this.quoteSocket === socket) this.streamStatus = 'error';
      };
      socket.onclose = () => {
        if (this.quoteSocket !== socket) return;
        this.quoteSocket = null;
        if (!this.hasFinnhubKey || symbol !== this.stockSymbol) { this.streamStatus = 'closed'; return; }
        this.streamStatus = 'connecting';
        const delay = this.streamReconnectDelay;
        this.streamReconnectDelay = Math.min(this.streamReconnectDelay * 2, 30000);
        this.streamReconnectId = setTimeout(() => this.connectQuoteSocket(), delay);
      };
    },
    stopQuoteStream() {
      if (this.streamReconnectId) {
        clearTimeout(this.streamReconnectId);
        this.streamReconnectId = null;
      }
      if (this.quoteSocket) {
        const socket = this.quoteSocket;
        this.quoteSocket = null;
        try {
          if (socket.readyState === WebSocket.OPEN && this.stockSymbol) {
            socket.send(JSON.stringify({ type: 'unsubscribe', symbol: this.stockSymbol }));
          }
          socket.close();
        } catch (e) { /* ignore */ }
      }
      this.streamStatus = 'idle';
    },
    async fetchLiveQuote() {
      if (!this.hasFinnhubKey || !this.stockSymbol) return;
      const symbol = this.stockSymbol;
      const key = this.finnhubApiKey.trim();
      const requestId = ++this.quoteRequestId;
      this.isFetchingQuote = true;

      try {
        const url = `https://finnhub.io/api/v1/quote?symbol=${encodeURIComponent(symbol)}&token=${encodeURIComponent(key)}`;
        const res = await axios.get(url, { timeout: 8000 });
        if (requestId !== this.quoteRequestId || symbol !== this.stockSymbol) return;

        const data = res && res.data ? res.data : null;
        if (data && data.error) {
          this.liveQuote = null;
          this.liveQuoteError = `Finnhub 錯誤：${data.error}`;
          return;
        }
        if (!data || typeof data.c !== 'number' || !isFinite(data.c) || data.c <= 0) {
          this.liveQuote = null;
          this.liveQuoteError = `找不到 ${symbol} 的即時報價`;
          return;
        }

        const pc = typeof data.pc === 'number' && isFinite(data.pc) ? data.pc : 0;
        const d = typeof data.d === 'number' && isFinite(data.d)
          ? data.d
          : (pc > 0 ? data.c - pc : 0);
        const dp = typeof data.dp === 'number' && isFinite(data.dp)
          ? data.dp
          : (pc > 0 ? ((data.c - pc) / pc) * 100 : 0);

        this.liveQuote = {
          c: data.c,
          d,
          dp,
          h: typeof data.h === 'number' && isFinite(data.h) ? data.h : data.c,
          l: typeof data.l === 'number' && isFinite(data.l) ? data.l : data.c,
          o: typeof data.o === 'number' && isFinite(data.o) ? data.o : data.c,
          pc,
          t: data.t || 0,
        };
        this.liveQuoteUpdatedAt = new Date();
        this.liveQuoteError = '';
      } catch (err) {
        if (requestId !== this.quoteRequestId || symbol !== this.stockSymbol) return;
        const status = err && err.response ? err.response.status : null;
        if (status === 401) {
          this.liveQuote = null;
          this.liveQuoteError = 'Finnhub API Key 無效 (401)';
        } else if (status === 403) {
          this.liveQuote = null;
          this.liveQuoteError = 'Finnhub API 拒絕存取 (403)';
        } else if (status === 429) {
          this.liveQuoteError = 'Finnhub API 請求次數達上限 (429)';
        } else {
          this.liveQuoteError = '無法連線至 Finnhub 即時報價';
        }
      } finally {
        if (requestId === this.quoteRequestId) {
          this.isFetchingQuote = false;
          this.$nextTick(() => this.handleResize());
        }
      }
    },
    formatVolume(volume) {
      if (!volume) return '--';
      if (volume >= 1e9) return (volume / 1e9).toFixed(2) + 'B';
      if (volume >= 1e6) return (volume / 1e6).toFixed(2) + 'M';
      if (volume >= 1e3) return (volume / 1e3).toFixed(2) + 'K';
      return volume.toString();
    },
    setDateRange(range) {
      const today = new Date();
      let startDate = new Date();
      
      switch (range) {
        case '1M':
          startDate.setMonth(today.getMonth() - 1);
          break;
        case '3M':
          startDate.setMonth(today.getMonth() - 3);
          break;
        case '6M':
          startDate.setMonth(today.getMonth() - 6);
          break;
        case '1Y':
          startDate.setFullYear(today.getFullYear() - 1);
          break;
        case 'YTD':
          startDate = new Date(today.getFullYear(), 0, 1);
          break;
      }
      
      this.startDate = startDate.toISOString().split('T')[0];
      this.endDate = today.toISOString().split('T')[0];
      this.activeDateRange = range;
      this.fetchStockData();
    },
    quickSelectStock(symbol) {
      this.searchQuery = symbol;
      this.updateStockSymbol();
    },
    calculateIndicators() {
      if (!this.ohlcv || this.ohlcv.length === 0) {
        this.rsi = this.ma50 = this.macd = this.signalLine = null;
        return;
      }

      const closePrices = this.ohlcv.map(d => d[4]);

      // 50-day Moving Average
      if (closePrices.length >= 50) {
        const sum = closePrices.slice(-50).reduce((a, b) => a + b, 0);
        this.ma50 = (sum / 50).toFixed(2);
      } else {
        this.ma50 = null;
      }

      // 14-day RSI
      if (closePrices.length >= 15) {
        const changes = [];
        for (let i = 1; i < closePrices.length; i++) {
          changes.push(closePrices[i] - closePrices[i - 1]);
        }
        
        const last14Changes = changes.slice(-14);
        const gains = last14Changes.filter(c => c > 0).reduce((a, b) => a + b, 0);
        const losses = Math.abs(last14Changes.filter(c => c < 0).reduce((a, b) => a + b, 0));

        const avgGain = gains / 14;
        const avgLoss = losses / 14;

        if (avgLoss === 0) {
          this.rsi = 100;
        } else {
          const rs = avgGain / avgLoss;
          this.rsi = (100 - (100 / (1 + rs))).toFixed(2);
        }
      } else {
        this.rsi = null;
      }

      // MACD
      if (closePrices.length < 35) {
        this.macd = null;
        this.signalLine = null;
        return;
      }

      const getEmaSeries = (data, period) => {
        const k = 2 / (period + 1);
        const emas = [data.slice(0, period).reduce((a, b) => a + b, 0) / period];
        for (let i = period; i < data.length; i++) {
          emas.push(data[i] * k + emas[emas.length - 1] * (1 - k));
        }
        return emas;
      };

      const ema12Series = getEmaSeries(closePrices, 12);
      const ema26Series = getEmaSeries(closePrices, 26);
      
      const macdLineSeries = ema26Series.map((ema26Value, index) => {
        const ema12 = ema12Series[index + (ema12Series.length - ema26Series.length)];
        return ema12 - ema26Value;
      });

      if (macdLineSeries.length >= 9) {
        const signalLineSeries = getEmaSeries(macdLineSeries, 9);
        this.macd = macdLineSeries[macdLineSeries.length - 1].toFixed(2);
        this.signalLine = signalLineSeries[signalLineSeries.length - 1].toFixed(2);
      } else {
        this.macd = null;
        this.signalLine = null;
      }
    },
    // ====== API URL Builder ======
    buildApiUrl(providerKey, symbol, startDate, endDate) {
      const provider = this.apiProviders[providerKey];
      if (!provider) return '';
      const baseUrl = this.getProviderBaseUrl(providerKey);
      const useProxy = this.useProxy;

      switch (providerKey) {
        case 'polygon':
          return `${baseUrl}/v2/aggs/ticker/${symbol}/range/1/day/${startDate}/${endDate}?adjusted=true&sort=asc${useProxy ? '' : `&apiKey=${provider.apiKey}`}`;

        case 'alphavantage':
          return `${baseUrl}/query?function=TIME_SERIES_DAILY&symbol=${symbol}&outputsize=full${useProxy ? '' : `&apikey=${provider.apiKey}`}`;

        case 'twelvedata':
          return `${baseUrl}/time_series?symbol=${symbol}&interval=1day&start_date=${startDate}&end_date=${endDate}${useProxy ? '' : `&apikey=${provider.apiKey}`}`;

        case 'finnhub': {
          const from = Math.floor(new Date(startDate).getTime() / 1000);
          const to = Math.floor(new Date(endDate).getTime() / 1000);
          return `${baseUrl}/stock/candle?symbol=${symbol}&resolution=D&from=${from}&to=${to}${useProxy ? '' : `&token=${provider.apiKey}`}`;
        }

        case 'stooq':
          return `${baseUrl}/q/d/l/?s=${symbol}.US&d1=${startDate.replace(/-/g, '')}&d2=${endDate.replace(/-/g, '')}&i=d`;

        default:
          return '';
      }
    },

    // ====== Response Parser - normalize to OHLCV ======
    parseResponse(providerKey, data) {
      switch (providerKey) {
        case 'polygon':
          if (data && data.results && data.results.length > 0) {
            return data.results.map(item => [item.t, item.o, item.h, item.l, item.c, item.v]);
          }
          return null;

        case 'alphavantage': {
          const timeSeries = data['Time Series (Daily)'];
          if (!timeSeries) return null;
          const entries = Object.entries(timeSeries)
            .map(([date, values]) => [
              new Date(date).getTime(),
              parseFloat(values['1. open']),
              parseFloat(values['2. high']),
              parseFloat(values['3. low']),
              parseFloat(values['4. close']),
              parseInt(values['5. volume']),
            ])
            .filter(item => {
              const d = new Date(item[0]);
              return d >= new Date(this.startDate) && d <= new Date(this.endDate);
            })
            .sort((a, b) => a[0] - b[0]);
          return entries.length > 0 ? entries : null;
        }

        case 'twelvedata': {
          if (!data || !data.values || data.values.length === 0) return null;
          if (data.status === 'error') return null;
          return data.values
            .map(item => [
              new Date(item.datetime).getTime(),
              parseFloat(item.open),
              parseFloat(item.high),
              parseFloat(item.low),
              parseFloat(item.close),
              parseInt(item.volume),
            ])
            .sort((a, b) => a[0] - b[0]);
        }

        case 'finnhub': {
          if (!data || data.s !== 'ok' || !data.t || data.t.length === 0) return null;
          return data.t.map((time, i) => [
            time * 1000,
            data.o[i],
            data.h[i],
            data.l[i],
            data.c[i],
            data.v[i],
          ]);
        }

        case 'stooq': {
          // Stooq returns CSV data
          if (!data || typeof data !== 'string') return null;
          const lines = data.trim().split('\n');
          if (lines.length < 2) return null;
          // Header: Date,Open,High,Low,Close,Volume
          return lines.slice(1)
            .map(line => {
              const parts = line.split(',');
              if (parts.length < 6) return null;
              return [
                new Date(parts[0]).getTime(),
                parseFloat(parts[1]),
                parseFloat(parts[2]),
                parseFloat(parts[3]),
                parseFloat(parts[4]),
                parseInt(parts[5]) || 0,
              ];
            })
            .filter(item => item !== null && !isNaN(item[0]))
            .sort((a, b) => a[0] - b[0]);
        }

        default:
          return null;
      }
    },

    // ====== Check if a provider is available ======
    isProviderAvailable(providerKey) {
      const provider = this.apiProviders[providerKey];
      if (!provider) return false;
      
      // 需要 key 但沒有設定
      if (provider.requiresKey && !provider.apiKey && !this.useProxy) return false;
      
      // 失敗次數過多，冷卻 2 分鐘
      if (provider.failCount >= 3) {
        const cooldown = 2 * 60 * 1000;
        if (provider.lastFailTime && (Date.now() - provider.lastFailTime) < cooldown) {
          return false;
        }
        // 冷卻結束，重置 failCount
        provider.failCount = 0;
      }
      
      return true;
    },

    getProviderBaseUrl(providerKey) {
      const provider = this.apiProviders[providerKey];
      if (!provider) return '';
      if (!this.useProxy) return provider.baseUrl;
      return `${this.apiProxyBase}/${providerKey}`;
    },

    // ====== Search helpers ======
    buildSearchUrl(providerKey, query) {
      const provider = this.apiProviders[providerKey];
      if (!provider) return '';
      const baseUrl = this.getProviderBaseUrl(providerKey);
      const useProxy = this.useProxy;
      const encoded = encodeURIComponent(query);

      switch (providerKey) {
        case 'alphavantage':
          return `${baseUrl}/query?function=SYMBOL_SEARCH&keywords=${encoded}${useProxy ? '' : `&apikey=${provider.apiKey}`}`;
        case 'twelvedata':
          return `${baseUrl}/symbol_search?symbol=${encoded}${useProxy ? '' : `&apikey=${provider.apiKey}`}`;
        case 'finnhub':
          return `${baseUrl}/search?q=${encoded}${useProxy ? '' : `&token=${provider.apiKey}`}`;
        case 'polygon':
          return `${baseUrl}/v3/reference/tickers?search=${encoded}&active=true&limit=20${useProxy ? '' : `&apiKey=${provider.apiKey}`}`;
        default:
          return '';
      }
    },

    parseSearchResponse(providerKey, data) {
      switch (providerKey) {
        case 'alphavantage': {
          const matches = data && data.bestMatches ? data.bestMatches : [];
          return matches.map(item => ({
            symbol: item['1. symbol'],
            name: item['2. name'],
          })).filter(item => item.symbol && item.name);
        }
        case 'twelvedata': {
          const values = data && data.data ? data.data : [];
          return values.map(item => ({
            symbol: item.symbol,
            name: item.instrument_name || item.name || item.symbol,
          })).filter(item => item.symbol);
        }
        case 'finnhub': {
          const results = data && data.result ? data.result : [];
          return results.map(item => ({
            symbol: item.symbol,
            name: item.description || item.symbol,
          })).filter(item => item.symbol);
        }
        case 'polygon': {
          const results = data && data.results ? data.results : [];
          return results.map(item => ({
            symbol: item.ticker,
            name: item.name || item.ticker,
          })).filter(item => item.symbol);
        }
        default:
          return [];
      }
    },

    getSearchCacheKey(query) {
      return `${query.toLowerCase()}`;
    },

    getSearchCachedData(query) {
      const key = this.getSearchCacheKey(query);
      const cached = this.searchCache[key];
      if (cached && (Date.now() - cached.timestamp) < this.searchCacheTTL) {
        return cached.data;
      }
      return null;
    },

    setSearchCachedData(query, data) {
      const key = this.getSearchCacheKey(query);
      this.searchCache[key] = { data, timestamp: Date.now() };
    },

    async fetchSearchFromProvider(providerKey, query) {
      const url = this.buildSearchUrl(providerKey, query);
      if (!url) throw new Error('Invalid search URL');

      const res = await axios.get(url, { timeout: 8000 });
      const parsed = this.parseSearchResponse(providerKey, res.data);
      if (!parsed || parsed.length === 0) {
        throw new Error('No search results');
      }
      return parsed;
    },

    getSearchProviders() {
      return this.providerOrder.filter(key => {
        if (key === 'stooq') return false;
        return this.isProviderAvailable(key);
      });
    },

    localSearch(query) {
      const raw = query.trim();
      if (!raw) return [];
      const upper = raw.toUpperCase();
      const lower = raw.toLowerCase();

      const prefix = COMMON_TICKERS.filter(t => t.symbol.startsWith(upper));
      const symbolContains = COMMON_TICKERS.filter(t =>
        !t.symbol.startsWith(upper) && t.symbol.includes(upper));
      const nameLower = COMMON_TICKERS.filter(t =>
        !t.symbol.startsWith(upper) &&
        !t.symbol.includes(upper) &&
        t.name.toLowerCase().includes(lower));

      return [...prefix, ...symbolContains, ...nameLower].slice(0, 20);
    },

    // ====== Get available providers in priority order ======
    getAvailableProviders() {
      return this.providerOrder.filter(key => this.isProviderAvailable(key));
    },

    // ====== Cache helpers ======
    getCacheKey(provider, symbol) {
      return `${provider}:${symbol}:${this.startDate}:${this.endDate}`;
    },

    getCachedData(provider, symbol) {
      const key = this.getCacheKey(provider, symbol);
      const cached = this.dataCache[key];
      if (cached && (Date.now() - cached.timestamp) < this.cacheTTL) {
        return cached.data;
      }
      return null;
    },

    setCachedData(provider, symbol, data) {
      const key = this.getCacheKey(provider, symbol);
      this.dataCache[key] = { data, timestamp: Date.now() };
    },

    // ====== Single provider fetch with timeout ======
    async fetchFromProvider(providerKey) {
      const url = this.buildApiUrl(providerKey, this.stockSymbol, this.startDate, this.endDate);
      if (!url) throw new Error('Invalid URL');

      // Stooq returns CSV, others return JSON
      const isCSV = providerKey === 'stooq';

      try {
        const res = await axios.get(url, {
          timeout: 10000, // 10 秒超時
          responseType: isCSV ? 'text' : 'json',
        });

        const parsed = this.parseResponse(providerKey, res.data);
        if (!parsed || parsed.length === 0) {
          throw new Error('No data returned');
        }

        return parsed;
      } catch (err) {
        // GitHub Pages 等靜態部署沒有後端代理，外部 API 會被 CORS 擋下；
        // 改用隨網站一起部署的靜態資料（public/data/<symbol>.json）
        const local = await this.fetchLocalData();
        if (local && local.length > 0) return local;
        throw err;
      }
    },

    async fetchLocalData() {
      try {
        const base = import.meta.env.BASE_URL || '/';
        const res = await axios.get(`${base}data/${this.stockSymbol}.json`, { timeout: 10000 });
        const rows = Array.isArray(res.data) ? res.data : null;
        if (!rows || rows.length === 0) return null;
        const start = new Date(this.startDate).getTime();
        const end = new Date(this.endDate).getTime() + 24 * 60 * 60 * 1000;
        const filtered = rows.filter(row => row[0] >= start && row[0] <= end);
        return filtered.length > 0 ? filtered : rows;
      } catch (e) {
        return null;
      }
    },

    // ====== Validate API config on startup ======
    validateApiConfig() {
      const hasKey = Object.values(this.apiProviders).some(
        (provider) => provider.requiresKey && provider.apiKey
      );

      if (!hasKey && this.apiProviders.stooq) {
        this.currentApiProvider = 'stooq';
      }

      if (this.useProxy && !this.isDev) {
        this.apiStatus = 'warning';
        this.errorMessage = '目前為正式版模式，若無後端代理，請關閉 VITE_USE_PROXY 或提供 /api 代理。';
        setTimeout(() => { this.errorMessage = ''; }, 7000);
        return;
      }

      if (!this.useProxy && !hasKey) {
        this.apiStatus = 'warning';
        this.errorMessage = '未設定 API Key，已改用 Stooq。建議設定 .env 或啟用代理以避免 CORS。';
        setTimeout(() => { this.errorMessage = ''; }, 7000);
      }
    },

    // ====== Main fetch with auto-fallback ======
    async fetchStockData() {
      if (!this.stockSymbol) return;
      
      this.isLoading = true;
      this.errorMessage = '';
      this.failoverCount = 0;

      // 1. 先嘗試快取
      const cachedData = this.getCachedData(this.currentApiProvider, this.stockSymbol);
      if (cachedData) {
        this.ohlcv = cachedData;
        this.updateStockInfoFromOhlcv();
        this.stockName = this.getStockFullName(this.stockSymbol);
        this.calculateIndicators();
        this.apiStatus = 'ok';
        this.isLoading = false;
        return;
      }

      // 2. 取得可用的 providers
      const providers = this.getAvailableProviders();
      if (providers.length === 0) {
        this.handleFetchFailure('所有 API 來源目前都不可用，請稍後再試');
        return;
      }

      // 3. 確保目前 provider 排在最前面
      const orderedProviders = [
        ...providers.filter(p => p === this.currentApiProvider),
        ...providers.filter(p => p !== this.currentApiProvider),
      ];

      // 4. 逐一嘗試每個 provider
      for (let i = 0; i < orderedProviders.length; i++) {
        const providerKey = orderedProviders[i];
        
        try {
          console.log(`[StockView] 嘗試 ${this.apiProviders[providerKey].name}...`);
          const ohlcvData = await this.fetchFromProvider(providerKey);
          
          // 成功！
          this.ohlcv = ohlcvData;
          this.setCachedData(providerKey, this.stockSymbol, ohlcvData);
          this.updateStockInfoFromOhlcv();
          this.stockName = this.getStockFullName(this.stockSymbol);
          this.calculateIndicators();
          
          // 重置該 provider 的失敗計數
          this.apiProviders[providerKey].failCount = 0;
          
          // 如果 fallback 成功
          if (i > 0) {
            this.failoverCount = i;
            this.currentApiProvider = providerKey;
            this.apiStatus = 'warning';
            this.errorMessage = `已自動切換至 ${this.apiProviders[providerKey].name} (原始來源不可用)`;
            // 5 秒後清除提示
            setTimeout(() => { this.errorMessage = ''; }, 5000);
          } else {
            this.apiStatus = 'ok';
          }
          
          this.isLoading = false;
          return;
          
        } catch (error) {
          console.warn(`[StockView] ${this.apiProviders[providerKey].name} 失敗:`, error.message);
          
          // 記錄失敗
          this.apiProviders[providerKey].failCount++;
          this.apiProviders[providerKey].lastFailTime = Date.now();
          
          // 如果還有下一個 provider，繼續嘗試
          if (i < orderedProviders.length - 1) {
            this.failoverCount = i + 1;
            continue;
          }
        }
      }

      // 5. 所有 provider 都失敗了
      this.handleFetchFailure('所有 API 來源都無法取得資料，請稍後再試或檢查網路連線');
    },

    // ====== Handle complete failure ======
    handleFetchFailure(message) {
      this.ohlcv = [];
      this.stockName = `${this.stockSymbol} (載入失敗)`;
      this.currentPrice = 0;
      this.rsi = null;
      this.ma50 = null;
      this.macd = null;
      this.signalLine = null;
      this.apiStatus = 'error';
      this.errorMessage = message;
      this.isLoading = false;
    },

    // ====== Update stock info from OHLCV data ======
    updateStockInfoFromOhlcv() {
      if (this.ohlcv && this.ohlcv.length > 0) {
        const latest = this.ohlcv[this.ohlcv.length - 1];
        this.currentPrice = latest[4].toFixed(2);
      } else {
        this.currentPrice = 0;
      }
    },

    // ====== Switch provider manually ======
    switchProvider(providerKey) {
      if (!this.isProviderAvailable(providerKey)) return;
      this.currentApiProvider = providerKey;
      this.showProviderPanel = false;
      this.fetchStockData();
    },

    // ====== Reset all provider states ======
    resetAllProviders() {
      Object.keys(this.apiProviders).forEach(key => {
        this.apiProviders[key].failCount = 0;
        this.apiProviders[key].lastFailTime = null;
      });
      this.currentApiProvider = this.providerOrder[0];
      this.failoverCount = 0;
      this.dataCache = {};
      this.showProviderPanel = false;
      this.fetchStockData();
    },
    getStockFullName(symbol) {
      const ticker = COMMON_TICKERS.find(t => t.symbol === symbol);
      return ticker ? ticker.name : symbol;
    },
    updateStockInfo(data) {
      // Legacy method kept for compatibility
      if (data.length >= 1) {
        const latestData = data[data.length - 1];
        this.currentPrice = latestData.c ? latestData.c.toFixed(2) : 0;
      }
    },
    updateStockSymbol() {
      this.stockSymbol = this.searchQuery.toUpperCase();
      this.showSuggestions = false;
      this.suggestions = [];
      this.noResults = false;
      this.highlightedIndex = -1;
      // Blur the input so the dropdown won't reappear on focus
      if (document.activeElement && document.activeElement.classList.contains('search-input')) {
        document.activeElement.blur();
      }
      this.fetchStockData();
    },
    handleResize() {
      const w = window.innerWidth;
      const container = this.$refs.chartContainer;
      if (container && container.clientWidth > 0) {
        this.chartWidth = Math.max(container.clientWidth, 120);
        if (w <= 768) {
          this.chartHeight = Math.min(Math.max(container.clientWidth * 0.65, 220), 320);
        } else {
          this.chartHeight = Math.max(container.clientHeight, 220);
        }
        return;
      }
      const sidebarWidth = w > 1200 ? 360 : (w > 992 ? 320 : 0);
      this.chartWidth = w - sidebarWidth - 2;
      this.chartHeight = w <= 768
        ? Math.min(w * 0.6, 320)
        : Math.max(window.innerHeight - 250, 220);
    },
    handleSearchInput() {
      const raw = this.searchQuery.trim();
      const query = raw.toUpperCase();

      if (this.searchTimeout) clearTimeout(this.searchTimeout);

      if (raw.length === 0) {
        this.suggestions = [];
        this.showSuggestions = false;
        this.noResults = false;
        return;
      }

      this.searchTimeout = setTimeout(async () => {
        const requestId = ++this.searchRequestId;
        this.isLoadingSuggestions = true;

        // 1) Cache
        const cached = this.getSearchCachedData(raw);
        if (cached) {
          if (requestId !== this.searchRequestId) return;
          this.suggestions = cached;
          this.showSuggestions = cached.length > 0;
          this.noResults = cached.length === 0;
          this.highlightedIndex = -1;
          this.isLoadingSuggestions = false;
          return;
        }

        // 2) Try API providers in order
        const providers = this.getSearchProviders();
        for (let i = 0; i < providers.length; i++) {
          const providerKey = providers[i];
          try {
            const results = await this.fetchSearchFromProvider(providerKey, raw);
            if (requestId !== this.searchRequestId) return;
            const merged = results.slice(0, 20);
            this.setSearchCachedData(raw, merged);
            this.suggestions = merged;
            this.showSuggestions = merged.length > 0;
            this.noResults = merged.length === 0;
            this.highlightedIndex = -1;
            this.isLoadingSuggestions = false;
            return;
          } catch (error) {
            if (i < providers.length - 1) continue;
          }
        }

        // 3) Fallback to local search if API fails
        if (requestId !== this.searchRequestId) return;
        const localResults = this.localSearch(raw);
        this.suggestions = localResults;
        this.showSuggestions = localResults.length > 0;
        this.noResults = localResults.length === 0;
        this.highlightedIndex = -1;
        this.isLoadingSuggestions = false;
      }, 150);
    },
    selectSuggestion(suggestion) {
      this.searchQuery = suggestion.symbol;
      this.showSuggestions = false;
      this.suggestions = [];
      this.highlightedIndex = -1;
      this.noResults = false;
      this.stockSymbol = suggestion.symbol;
      // Blur input so dropdown stays closed
      if (document.activeElement && document.activeElement.classList.contains('search-input')) {
        document.activeElement.blur();
      }
      this.fetchStockData();
    },
    navigateSuggestions(direction) {
      if (!this.showSuggestions || this.suggestions.length === 0) return;
      
      if (direction === 'down') {
        this.highlightedIndex = Math.min(this.highlightedIndex + 1, this.suggestions.length - 1);
      } else if (direction === 'up') {
        this.highlightedIndex = Math.max(this.highlightedIndex - 1, -1);
      }
      
      if (this.highlightedIndex >= 0) {
        this.searchQuery = this.suggestions[this.highlightedIndex].symbol;
      }
    },
    hideSuggestions() {
      setTimeout(() => {
        this.showSuggestions = false;
        this.noResults = false;
        this.highlightedIndex = -1;
      }, 200);
    },
    showSuggestionsIfAvailable() {
      if (this.suggestions.length > 0) {
        this.showSuggestions = true;
      }
    }
  },
  created() {
    this.loadFinnhubKey();
    this.validateApiConfig();
    this.fetchStockData();
    this.startQuoteStream();
    window.addEventListener('resize', this.handleResize);
  },
  mounted() {
    this.$nextTick(() => {
      this.handleResize();
      if (typeof ResizeObserver !== 'undefined' && this.$refs.chartContainer) {
        this.chartResizeObserver = new ResizeObserver(() => {
          this.handleResize();
        });
        this.chartResizeObserver.observe(this.$refs.chartContainer);
      }
    });
  },
  beforeDestroy() {
    this.stopQuoteStream();
    if (this.chartResizeObserver) {
      this.chartResizeObserver.disconnect();
      this.chartResizeObserver = null;
    }
    window.removeEventListener('resize', this.handleResize);
  },
};
</script>

<style scoped>
/* ========== MINIMAL DESIGN SYSTEM ========== */

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Transitions */
.fade-enter-active, .fade-leave-active { transition: opacity 0.2s ease; }
.fade-enter, .fade-leave-to { opacity: 0; }
.slide-up-enter-active, .slide-up-leave-active { transition: all 0.2s ease; }
.slide-up-enter, .slide-up-leave-to { opacity: 0; transform: translateY(12px); }
.slide-down-enter-active, .slide-down-leave-active { transition: all 0.2s ease; }
.slide-down-enter, .slide-down-leave-to { opacity: 0; transform: translateY(-8px); }

/* ========== LAYOUT ========== */
.stock-view {
  display: flex;
  flex-direction: column;
  height: 100vh;
  color: #c8c8c8;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  overflow: hidden;
}

/* ========== LOADING ========== */
.loading-overlay {
  position: fixed;
  inset: 0;
  background: rgba(10, 14, 30, 0.85);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}

.loading-spinner {
  width: 28px;
  height: 28px;
  border: 2px solid rgba(255,255,255,0.1);
  border-top-color: rgba(255,255,255,0.6);
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}

/* ========== API STATUS ========== */
.api-status {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.7rem;
  font-weight: 500;
  cursor: pointer;
  user-select: none;
  transition: opacity 0.2s;
  white-space: nowrap;
}
.api-status:hover { opacity: 0.8; }

.api-status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.status-ok { background: rgba(76,175,80,0.1); border: 1px solid rgba(76,175,80,0.2); color: #66bb6a; }
.status-ok .api-status-dot { background: #66bb6a; }
.status-warning { background: rgba(255,152,0,0.1); border: 1px solid rgba(255,152,0,0.2); color: #ffa726; }
.status-warning .api-status-dot { background: #ffa726; }
.status-error { background: rgba(244,67,54,0.1); border: 1px solid rgba(244,67,54,0.2); color: #ef5350; }
.status-error .api-status-dot { background: #ef5350; }

.api-fallback-badge {
  font-size: 0.6rem;
  background: rgba(255,152,0,0.15);
  color: #ffa726;
  padding: 1px 5px;
  border-radius: 4px;
  font-weight: 600;
}

/* ========== SETTINGS BUTTON ========== */
.settings-btn {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 4px 9px;
  border-radius: 6px;
  border: 1px solid rgba(255,255,255,0.1);
  background: rgba(255,255,255,0.04);
  color: #b0b6c8;
  font-size: 0.7rem;
  font-weight: 500;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.15s;
}
.settings-btn:hover {
  background: rgba(255,255,255,0.08);
  color: #e8e8e8;
}
.settings-btn svg {
  width: 13px;
  height: 13px;
  flex-shrink: 0;
}
.settings-btn.configured {
  border-color: rgba(102,187,106,0.3);
  background: rgba(102,187,106,0.08);
  color: #81c784;
}
.settings-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #66bb6a;
}

/* ========== PROVIDER PANEL ========== */
.provider-panel {
  position: fixed;
  top: 44px;
  right: 16px;
  width: 300px;
  background: #1a1a2e;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 8px;
  z-index: 200;
  box-shadow: 0 8px 30px rgba(0,0,0,0.5);
  overflow: hidden;
}

.provider-panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid rgba(255,255,255,0.06);
}
.provider-panel-header h4 { margin: 0; font-size: 0.8rem; color: #aaa; font-weight: 600; }

.panel-close {
  background: none;
  border: none;
  color: #666;
  font-size: 1rem;
  cursor: pointer;
  padding: 0;
  line-height: 1;
}
.panel-close:hover { color: #aaa; }

.provider-list { padding: 6px; }

.provider-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 12px;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.15s;
}
.provider-item:hover { background: rgba(255,255,255,0.04); }
.provider-item.active { background: rgba(255,255,255,0.06); }
.provider-item.disabled { opacity: 0.4; cursor: not-allowed; }

.provider-info { display: flex; flex-direction: column; gap: 2px; }
.provider-name { font-size: 0.8rem; font-weight: 600; color: #ccc; }
.provider-rate { font-size: 0.65rem; color: #666; }

.provider-badge {
  font-size: 0.6rem;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: 600;
  letter-spacing: 0.3px;
}
.provider-badge.current { background: rgba(255,255,255,0.08); color: #aaa; }
.provider-badge.ready { background: rgba(76,175,80,0.1); color: #66bb6a; }
.provider-badge.failed { background: rgba(244,67,54,0.1); color: #ef5350; }
.provider-badge.no-key { background: rgba(158,158,158,0.1); color: #888; }

.provider-panel-footer {
  padding: 10px 12px;
  border-top: 1px solid rgba(255,255,255,0.06);
}

.reset-btn {
  width: 100%;
  padding: 8px;
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 6px;
  background: transparent;
  color: #888;
  font-size: 0.75rem;
  cursor: pointer;
  transition: all 0.15s;
}
.reset-btn:hover { background: rgba(255,255,255,0.04); color: #aaa; }

/* ========== HEADER ========== */
.header {
  padding: 0 20px;
  background: rgba(18, 18, 32, 0.9);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(255,255,255,0.06);
  position: relative;
  z-index: 50;
  flex-shrink: 0;
}

.header-top {
  display: flex;
  align-items: center;
  gap: 20px;
  height: 48px;
}

.app-title {
  font-size: 1rem;
  font-weight: 700;
  color: #e0e0e0;
  margin: 0;
  letter-spacing: -0.3px;
  white-space: nowrap;
}

/* ========== SEARCH ========== */
.search-area {
  flex: 1;
  max-width: 420px;
}

.search-box {
  position: relative;
  display: flex;
  align-items: center;
}

.search-icon {
  position: absolute;
  left: 10px;
  width: 15px;
  height: 15px;
  color: #555;
  pointer-events: none;
}

.search-input {
  width: 100%;
  padding: 7px 36px 7px 32px;
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 6px;
  color: #d0d0d0;
  font-size: 0.8rem;
  outline: none;
  transition: border-color 0.15s, background 0.15s;
}
.search-input:focus {
  border-color: rgba(255,255,255,0.15);
  background: rgba(255,255,255,0.07);
}
.search-input::placeholder { color: #555; }

.search-submit {
  position: absolute;
  right: 4px;
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 4px;
  background: rgba(255,255,255,0.08);
  color: #aaa;
  font-size: 0.85rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
}
.search-submit:hover:not(:disabled) { background: rgba(255,255,255,0.12); }
.search-submit:disabled { opacity: 0.4; cursor: not-allowed; }

.btn-loading {
  width: 12px;
  height: 12px;
  border: 1.5px solid rgba(255,255,255,0.2);
  border-top-color: #aaa;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
  display: inline-block;
}

/* Suggestions */
.suggestions-dropdown {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
  right: 0;
  background: #1a1a2e;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 6px;
  max-height: 320px;
  overflow-y: auto;
  z-index: 9999;
  box-shadow: 0 8px 24px rgba(0,0,0,0.4);
}

.suggestion-item {
  padding: 8px 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 10px;
  transition: background 0.1s;
  border-bottom: 1px solid rgba(255,255,255,0.03);
}
.suggestion-item:last-child { border-bottom: none; }
.suggestion-item:hover,
.suggestion-item.highlighted { background: rgba(255,255,255,0.05); }

.suggestion-symbol {
  font-weight: 600;
  font-size: 0.8rem;
  color: #e0e0e0;
  min-width: 60px;
}
.suggestion-name {
  font-size: 0.75rem;
  color: #666;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.suggestion-item.no-results {
  cursor: default;
  color: #555;
  font-size: 0.75rem;
}

/* ========== HEADER META (Quick stocks) ========== */
.header-meta {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 10px;
}

.quick-stocks {
  display: flex;
  gap: 4px;
}

.quick-btn {
  padding: 4px 8px;
  font-size: 0.7rem;
  font-weight: 600;
  border: none;
  border-radius: 4px;
  background: transparent;
  color: #666;
  cursor: pointer;
  transition: all 0.15s;
}
.quick-btn:hover { color: #aaa; background: rgba(255,255,255,0.05); }
.quick-btn.active { color: #e0e0e0; background: rgba(255,255,255,0.1); }

/* ========== HEADER INFO BAR ========== */
.header-info {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 0;
  border-top: 1px solid rgba(255,255,255,0.04);
}

.stock-summary {
  display: flex;
  align-items: baseline;
  gap: 12px;
}

.stock-symbol-display {
  font-size: 1.1rem;
  font-weight: 700;
  color: #e0e0e0;
  letter-spacing: -0.3px;
}

.stock-name-display {
  font-size: 0.75rem;
  color: #666;
}

.stock-price {
  font-size: 1.1rem;
  font-weight: 700;
  color: #e0e0e0;
  font-variant-numeric: tabular-nums;
}

.stock-change {
  font-size: 0.85rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.positive { color: #66bb6a; }
.negative { color: #ef5350; }
.neutral { color: #888; }

.change-periods {
  display: flex;
  gap: 2px;
  margin-left: 4px;
}

.period-btn {
  padding: 2px 6px;
  font-size: 0.65rem;
  font-weight: 600;
  border: none;
  border-radius: 3px;
  background: transparent;
  color: #555;
  cursor: pointer;
  transition: all 0.15s;
}
.period-btn:hover { color: #aaa; }
.period-btn.active { background: rgba(255,255,255,0.1); color: #ccc; }

/* Date Controls */
.date-controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.date-presets {
  display: flex;
  gap: 2px;
}

.preset-btn {
  padding: 3px 8px;
  font-size: 0.7rem;
  font-weight: 600;
  border: none;
  border-radius: 4px;
  background: transparent;
  color: #555;
  cursor: pointer;
  transition: all 0.15s;
}
.preset-btn:hover { color: #aaa; background: rgba(255,255,255,0.05); }
.preset-btn.active { color: #e0e0e0; background: rgba(255,255,255,0.1); }

.date-inputs {
  display: flex;
  align-items: center;
  gap: 6px;
}

.date-sep { color: #444; font-size: 0.75rem; }

.date-input {
  background: rgba(255,255,255,0.04);
  color: #aaa;
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 4px;
  padding: 3px 6px;
  font-size: 0.7rem;
  outline: none;
  transition: border-color 0.15s;
}
.date-input:focus { border-color: rgba(255,255,255,0.15); }
.date-input::-webkit-calendar-picker-indicator { filter: invert(0.6); cursor: pointer; }

/* ========== MAIN CONTENT ========== */
.content-wrapper {
  display: grid;
  grid-template-columns: 1fr 360px;
  flex-grow: 1;
  overflow: hidden;
  gap: 1px;
  background: rgba(255,255,255,0.04);
  position: relative;
  z-index: 1;
}

.main-content {
  overflow: hidden;
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
  background: rgba(18, 18, 32, 0.6);
  position: relative;
}

.chart-container {
  flex: 1;
  min-height: 0;
  overflow: hidden;
}

/* Volume Bar */
.volume-bar {
  display: flex;
  gap: 20px;
  padding: 8px 16px;
  border-top: 1px solid rgba(255,255,255,0.04);
  font-size: 0.75rem;
}

.vol-item {
  display: flex;
  align-items: center;
  gap: 6px;
}

.vol-label { color: #555; font-weight: 500; }
.vol-value { color: #aaa; font-weight: 600; font-variant-numeric: tabular-nums; }
.vol-value.up { color: #66bb6a; }
.vol-value.down { color: #ef5350; }

/* ========== SIDEBAR ========== */
.sidebar {
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  background: rgba(18, 18, 32, 0.6);
  padding: 12px;
  gap: 12px;
}

/* Stats Card */
.stats-card {
  background: rgba(255,255,255,0.03);
  border-radius: 8px;
  padding: 16px;
  border: 1px solid rgba(255,255,255,0.05);
}

.stats-title {
  color: #888;
  font-size: 0.75rem;
  font-weight: 600;
  margin: 0 0 12px 0;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

.stat-item {
  padding: 8px;
  border-radius: 6px;
  background: rgba(255,255,255,0.02);
}

.stat-label {
  display: block;
  font-size: 0.65rem;
  color: #555;
  text-transform: uppercase;
  letter-spacing: 0.3px;
  margin-bottom: 4px;
}

.stat-value {
  display: block;
  font-size: 0.85rem;
  font-weight: 700;
  color: #ccc;
  font-variant-numeric: tabular-nums;
}

/* ========== ERROR TOAST ========== */
.error-toast {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: #2a1a1a;
  border: 1px solid rgba(239,83,80,0.3);
  color: #ef5350;
  padding: 10px 16px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.8rem;
  z-index: 1000;
  max-width: 90%;
}

.error-close {
  background: none;
  border: none;
  color: #ef5350;
  cursor: pointer;
  font-size: 1rem;
  padding: 0;
  margin-left: 8px;
  opacity: 0.6;
}
.error-close:hover { opacity: 1; }

/* ========== RESPONSIVE ========== */
@media (max-width: 1200px) {
  .content-wrapper { grid-template-columns: 1fr 320px; }
  .quick-stocks { display: none; }
}

@media (max-width: 992px) {
  .content-wrapper {
    grid-template-columns: 1fr;
    grid-template-rows: 1fr auto;
  }
  .sidebar {
    max-height: 260px;
    flex-direction: row;
    overflow-x: auto;
    padding: 8px;
    gap: 8px;
    -webkit-overflow-scrolling: touch;
  }
  .sidebar > * { min-width: 260px; flex-shrink: 0; }
}

@media (max-width: 768px) {
  .stock-view {
    height: auto;
    min-height: 100vh;
    width: 100%;
    max-width: 100%;
    font-size: 16px;
    overflow-y: visible;
    overflow-x: hidden;
  }

  .header {
    padding: 0 14px;
  }

  .header-top {
    flex-wrap: wrap;
    height: auto;
    padding: 12px 0 10px;
    gap: 10px;
  }

  .app-title {
    font-size: 22px;
    line-height: 1.2;
  }

  .search-area {
    max-width: 100%;
    order: 2;
    flex-basis: 100%;
  }

  .search-icon {
    left: 14px;
    width: 18px;
    height: 18px;
  }

  .search-input {
    font-size: 16px;
    min-height: 48px;
    padding: 12px 56px 12px 42px;
    border-radius: 10px;
  }

  .search-submit {
    right: 4px;
    width: 44px;
    height: 44px;
    font-size: 18px;
    border-radius: 8px;
  }

  .btn-loading {
    width: 16px;
    height: 16px;
  }

  .suggestions-dropdown {
    max-height: 280px;
    border-radius: 10px;
  }

  .suggestion-item {
    min-height: 48px;
    padding: 12px 14px;
    gap: 12px;
  }

  .suggestion-symbol {
    font-size: 16px;
    min-width: 64px;
  }

  .suggestion-name {
    font-size: 15px;
    color: #9aa0b2;
  }

  .suggestion-item.no-results {
    font-size: 15px;
    color: #8c92a4;
  }

  .header-meta {
    display: flex;
    order: 3;
    width: 100%;
    margin-left: 0;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
  }

  .quick-stocks {
    display: flex;
    width: 100%;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    gap: 8px;
    padding-bottom: 2px;
    scrollbar-width: none;
  }

  .quick-stocks::-webkit-scrollbar {
    display: none;
  }

  .quick-btn {
    flex-shrink: 0;
    min-height: 44px;
    padding: 10px 14px;
    font-size: 15px;
    color: #b4bacb;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 8px;
  }

  .quick-btn.active {
    color: #ffffff;
    background: rgba(102,187,106,0.16);
    border-color: rgba(102,187,106,0.4);
  }

  .api-status {
    flex: 1 1 auto;
    min-width: 0;
    min-height: 44px;
    margin: 0;
    padding: 10px 12px;
    font-size: 15px;
    justify-content: center;
    border-radius: 8px;
  }

  .api-status-dot {
    width: 8px;
    height: 8px;
    flex-shrink: 0;
  }

  .api-status-text {
    max-width: none;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .api-fallback-badge {
    font-size: 13px;
    padding: 2px 6px;
  }

  .settings-btn {
    flex: 0 0 auto;
    min-height: 44px;
    font-size: 15px;
    padding: 10px 14px;
    gap: 8px;
    border-radius: 8px;
  }

  .settings-btn svg {
    width: 18px;
    height: 18px;
  }

  .header-info {
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
    padding: 12px 0 14px;
  }

  .stock-summary {
    flex-wrap: wrap;
    align-items: baseline;
    gap: 6px 12px;
    width: 100%;
  }

  .stock-symbol-display {
    font-size: 24px;
  }

  .stock-name-display {
    font-size: 15px;
    color: #8c92a4;
    width: 100%;
    order: 3;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .stock-price {
    font-size: 24px;
  }

  .stock-change {
    font-size: 16px;
  }

  .change-periods {
    order: 4;
    width: 100%;
    margin-left: 0;
    margin-top: 4px;
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 6px;
  }

  .period-btn {
    min-height: 44px;
    padding: 10px 6px;
    font-size: 15px;
    color: #9aa0b2;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 8px;
  }

  .period-btn.active {
    color: #f0f2f8;
    background: rgba(255,255,255,0.12);
    border-color: rgba(255,255,255,0.2);
  }

  .date-controls {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
    width: 100%;
  }

  .date-presets {
    display: grid;
    grid-template-columns: repeat(5, minmax(0, 1fr));
    gap: 6px;
    width: 100%;
  }

  .preset-btn {
    min-height: 44px;
    padding: 10px 4px;
    font-size: 15px;
    color: #9aa0b2;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 8px;
  }

  .preset-btn.active {
    color: #f0f2f8;
    background: rgba(255,255,255,0.12);
    border-color: rgba(255,255,255,0.2);
  }

  .date-inputs {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    width: 100%;
  }

  .date-sep {
    display: none;
  }

  .date-input {
    flex: 1 1 165px;
    min-width: 0;
    width: 100%;
    min-height: 44px;
    padding: 10px 12px;
    font-size: 16px;
    color: #e0e0e0;
    border-radius: 8px;
  }

  .content-wrapper {
    display: flex;
    flex-direction: column;
    flex-grow: 1;
    width: 100%;
    max-width: 100%;
    overflow: visible;
  }

  .main-content {
    min-height: 0;
    width: 100%;
    overflow: visible;
  }

  .chart-container {
    flex: none;
    width: 100%;
    overflow: hidden;
  }

  .volume-bar {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 8px;
    padding: 12px 14px;
    font-size: 15px;
  }

  .vol-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 2px;
    min-width: 0;
  }

  .vol-label {
    font-size: 15px;
    color: #82889b;
  }

  .vol-value {
    font-size: 16px;
    color: #e0e4f0;
    word-break: break-word;
  }

  .sidebar {
    max-height: none;
    flex-direction: column;
    overflow: visible;
    padding: 14px;
    gap: 14px;
  }

  .sidebar > * {
    min-width: 0;
  }

  .stats-card {
    padding: 16px;
    border-radius: 10px;
  }

  .stats-title {
    font-size: 16px;
    color: #b8becf;
    margin-bottom: 14px;
  }

  .stats-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
  }

  .stat-item {
    padding: 12px;
    border-radius: 8px;
    min-width: 0;
  }

  .stat-label {
    font-size: 15px;
    color: #8c92a4;
    text-transform: none;
    letter-spacing: 0;
    margin-bottom: 6px;
  }

  .stat-value {
    font-size: 18px;
    color: #e8ebf4;
    word-break: break-word;
  }

  .provider-panel {
    top: auto;
    bottom: 0;
    left: 0;
    right: 0;
    width: 100%;
    border-radius: 14px 14px 0 0;
    max-height: 75vh;
    overflow-y: auto;
  }

  .provider-panel-header {
    padding: 14px 16px;
  }

  .provider-panel-header h4 {
    font-size: 18px;
    color: #e8e8e8;
  }

  .panel-close {
    min-width: 44px;
    min-height: 44px;
    font-size: 26px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }

  .provider-item {
    min-height: 52px;
    padding: 12px 14px;
  }

  .provider-name {
    font-size: 16px;
  }

  .provider-rate {
    font-size: 15px;
    color: #8c92a4;
  }

  .provider-badge {
    font-size: 14px;
    padding: 4px 10px;
    border-radius: 6px;
  }

  .reset-btn {
    min-height: 44px;
    padding: 12px;
    font-size: 16px;
    color: #c8cddc;
  }

  .error-toast {
    left: 14px;
    right: 14px;
    bottom: 14px;
    transform: none;
    max-width: none;
    padding: 12px 14px;
    font-size: 15px;
    border-radius: 10px;
  }

  .error-close {
    min-width: 44px;
    min-height: 44px;
    font-size: 22px;
    margin-left: auto;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
}

@media (max-width: 480px) {
  .header {
    padding: 0 12px;
  }

  .change-periods {
    display: none;
  }

  .date-inputs {
    flex-direction: column;
    align-items: stretch;
  }

  .date-input {
    flex: none;
    width: 100%;
  }

  .stock-summary {
    gap: 6px 10px;
  }
}
</style>

<template>
  <div class="live-quote-bar" :class="barStateClass">
    <!-- State 1: Live quote available -->
    <template v-if="quote">
      <div class="quote-primary">
        <span class="live-badge" :class="{ stale: Boolean(error) }" :title="error || badgeTitle">
          <span class="live-dot"></span>
          {{ badgeText }}
        </span>
        <span class="quote-price">${{ formatPrice(quote.c) }}</span>
        <span class="quote-change" :class="changeClass">
          {{ formattedChange }} ({{ formattedPercent }})
        </span>
      </div>

      <div class="quote-metrics">
        <div class="metric-item">
          <span class="metric-label">Open</span>
          <span class="metric-val">${{ formatPrice(quote.o) }}</span>
        </div>
        <div class="metric-item">
          <span class="metric-label">High</span>
          <span class="metric-val up">${{ formatPrice(quote.h) }}</span>
        </div>
        <div class="metric-item">
          <span class="metric-label">Low</span>
          <span class="metric-val down">${{ formatPrice(quote.l) }}</span>
        </div>
        <div class="metric-item">
          <span class="metric-label">Prev Close</span>
          <span class="metric-val">${{ formatPrice(quote.pc) }}</span>
        </div>
      </div>

      <div class="quote-meta">
        <span v-if="error" class="quote-inline-error" :title="error">
          更新失敗
        </span>
        <span v-if="streamStatus === 'waiting'" class="quote-updated">串流已連線，等待新成交（休市時維持最後報價）・</span>
        <span class="quote-updated">
          更新：{{ formattedTime }}
        </span>
        <button
          type="button"
          class="quote-icon-btn"
          :class="{ spinning: isFetching }"
          @click="$emit('refresh')"
          :disabled="isFetching"
          title="立即重新取得即時報價"
          aria-label="立即重新取得即時報價"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M23 4v6h-6"/>
            <path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/>
          </svg>
        </button>
      </div>
    </template>

    <!-- State 2: No API key configured -->
    <template v-else-if="!hasKey">
      <div class="quote-hint">
        <span class="hint-dot"></span>
        <span class="hint-text">
          目前使用靜態歷史資料。輸入免費的 <strong>Finnhub API Key</strong> 即可啟用即時報價（WebSocket 串流更新）。
        </span>
      </div>
      <div class="hint-actions">
        <button type="button" class="hint-btn primary" @click="$emit('open-settings')">
          設定 API Key
        </button>
      </div>
    </template>

    <!-- State 3: Key present, loading first quote -->
    <template v-else-if="isFetching">
      <div class="quote-hint">
        <span class="mini-spinner"></span>
        <span class="hint-text">正在從 Finnhub 取得 <strong>{{ symbol }}</strong> 即時報價...</span>
      </div>
    </template>

    <!-- State 4: Key present, fetch failed (no quote yet) -->
    <template v-else-if="error">
      <div class="quote-hint error">
        <span class="hint-dot error"></span>
        <span class="hint-text">
          {{ error }} — 目前維持顯示靜態資料；請確認或重新輸入免費 Finnhub API Key。
        </span>
      </div>
      <div class="hint-actions">
        <button type="button" class="hint-btn" @click="$emit('refresh')">重試</button>
        <button type="button" class="hint-btn primary" @click="$emit('open-settings')">設定 Key</button>
      </div>
    </template>
  </div>
</template>

<script>
export default {
  name: 'LiveQuoteBar',
  props: {
    symbol: { type: String, default: '' },
    quote: { type: Object, default: null },
    hasKey: { type: Boolean, default: false },
    isFetching: { type: Boolean, default: false },
    error: { type: String, default: '' },
    lastUpdated: { type: Date, default: null },
    streamStatus: { type: String, default: 'idle' },
  },
  computed: {
    badgeText() {
      if (this.error) return '延遲';
      if (this.streamStatus === 'streaming') return 'LIVE 串流中';
      if (this.streamStatus === 'waiting') return '已連線・等待成交';
      if (this.streamStatus === 'connecting') return '連線中';
      if (this.streamStatus === 'error') return '串流錯誤';
      return 'LIVE';
    },
    badgeTitle() {
      if (this.streamStatus === 'waiting') return 'Finnhub 串流已連線，休市或暫無成交時不會有新價格';
      return 'Finnhub 即時報價，WebSocket 串流更新';
    },
    barStateClass() {
      if (this.quote) return this.error ? 'state-stale' : 'state-live';
      if (!this.hasKey) return 'state-hint';
      if (this.error) return 'state-error';
      return 'state-loading';
    },
    changeVal() {
      if (!this.quote) return 0;
      if (typeof this.quote.d === 'number' && isFinite(this.quote.d)) return this.quote.d;
      if (typeof this.quote.c === 'number' && typeof this.quote.pc === 'number') {
        return this.quote.c - this.quote.pc;
      }
      return 0;
    },
    percentVal() {
      if (!this.quote) return 0;
      if (typeof this.quote.dp === 'number' && isFinite(this.quote.dp)) return this.quote.dp;
      if (this.quote.pc && this.quote.pc > 0) {
        return ((this.quote.c - this.quote.pc) / this.quote.pc) * 100;
      }
      return 0;
    },
    changeClass() {
      if (this.changeVal > 0) return 'positive';
      if (this.changeVal < 0) return 'negative';
      return 'neutral';
    },
    formattedChange() {
      const sign = this.changeVal > 0 ? '+' : this.changeVal < 0 ? '-' : '';
      return `${sign}$${Math.abs(this.changeVal).toFixed(2)}`;
    },
    formattedPercent() {
      const sign = this.percentVal > 0 ? '+' : '';
      return `${sign}${this.percentVal.toFixed(2)}%`;
    },
    formattedTime() {
      if (!this.lastUpdated) return '--:--:--';
      try {
        return this.lastUpdated.toLocaleTimeString([], {
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit',
          hour12: false,
        });
      } catch (e) {
        return this.lastUpdated.toTimeString().slice(0, 8);
      }
    },
  },
  methods: {
    formatPrice(val) {
      if (typeof val !== 'number' || !isFinite(val)) return '--';
      return val.toFixed(2);
    },
  },
};
</script>

<style scoped>
@keyframes pulse-live {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.45; transform: scale(0.85); }
}

@keyframes spin-slow {
  to { transform: rotate(360deg); }
}

.live-quote-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px 16px;
  padding: 9px 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  background: rgba(16, 20, 36, 0.72);
  font-size: 0.76rem;
  flex-shrink: 0;
}

.live-quote-bar.state-live {
  border-bottom-color: rgba(102, 187, 106, 0.16);
}

.live-quote-bar.state-stale,
.live-quote-bar.state-error {
  border-bottom-color: rgba(255, 167, 38, 0.22);
  background: rgba(34, 24, 18, 0.5);
}

.quote-primary {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.live-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 2px 7px;
  border-radius: 4px;
  background: rgba(76, 175, 80, 0.14);
  border: 1px solid rgba(76, 175, 80, 0.32);
  color: #66bb6a;
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.6px;
}

.live-badge .live-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #66bb6a;
  animation: pulse-live 1.8s ease-in-out infinite;
}

.live-badge.stale {
  background: rgba(255, 152, 0, 0.14);
  border-color: rgba(255, 152, 0, 0.32);
  color: #ffa726;
}
.live-badge.stale .live-dot {
  background: #ffa726;
  animation: none;
}

.quote-price {
  font-size: 1.2rem;
  font-weight: 700;
  color: #f0f2f8;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.3px;
}

.quote-change {
  font-size: 0.8rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}
.quote-change.positive { color: #66bb6a; }
.quote-change.negative { color: #ef5350; }
.quote-change.neutral { color: #9aa0b2; }

.quote-metrics {
  display: flex;
  align-items: center;
  gap: 14px;
  flex-wrap: wrap;
}

.metric-item {
  display: flex;
  align-items: baseline;
  gap: 5px;
}

.metric-label {
  font-size: 0.66rem;
  color: #6e7488;
  text-transform: uppercase;
  letter-spacing: 0.3px;
  font-weight: 500;
}

.metric-val {
  font-size: 0.78rem;
  font-weight: 600;
  color: #d2d6e4;
  font-variant-numeric: tabular-nums;
}
.metric-val.up { color: #66bb6a; }
.metric-val.down { color: #ef5350; }

.quote-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: auto;
}

.quote-inline-error {
  font-size: 0.66rem;
  font-weight: 600;
  color: #ffa726;
  padding: 1px 6px;
  border-radius: 3px;
  background: rgba(255, 152, 0, 0.14);
}

.quote-updated {
  font-size: 0.68rem;
  color: #7c8296;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.quote-icon-btn {
  width: 24px;
  height: 24px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.04);
  color: #9aa0b2;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.15s;
}
.quote-icon-btn:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.09);
  color: #e0e0e0;
}
.quote-icon-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.quote-icon-btn svg {
  width: 12px;
  height: 12px;
}
.quote-icon-btn.spinning svg {
  animation: spin-slow 0.8s linear infinite;
}

/* Hint / Error states */
.quote-hint {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
  min-width: 0;
}

.hint-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #ffa726;
  flex-shrink: 0;
}
.hint-dot.error {
  background: #ef5350;
}

.hint-text {
  font-size: 0.74rem;
  color: #a8afc2;
  line-height: 1.4;
}
.hint-text strong {
  color: #e2e6f0;
  font-weight: 600;
}

.hint-actions {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}

.hint-btn {
  padding: 4px 10px;
  border-radius: 5px;
  font-size: 0.7rem;
  font-weight: 600;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: rgba(255, 255, 255, 0.05);
  color: #c8cddc;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.15s;
}
.hint-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}
.hint-btn.primary {
  background: rgba(102, 187, 106, 0.16);
  border-color: rgba(102, 187, 106, 0.4);
  color: #81c784;
}
.hint-btn.primary:hover {
  background: rgba(102, 187, 106, 0.25);
  color: #a5d6a7;
}

.mini-spinner {
  width: 12px;
  height: 12px;
  border: 1.5px solid rgba(255, 255, 255, 0.15);
  border-top-color: #66bb6a;
  border-radius: 50%;
  animation: spin-slow 0.7s linear infinite;
  flex-shrink: 0;
}

@media (max-width: 768px) {
  .live-quote-bar {
    padding: 14px;
    gap: 12px;
    font-size: 16px;
  }

  .quote-primary {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px 12px;
  }

  .live-badge {
    font-size: 14px;
    padding: 4px 10px;
    border-radius: 6px;
    gap: 6px;
  }

  .live-badge .live-dot {
    width: 8px;
    height: 8px;
  }

  .quote-price {
    font-size: 32px;
    line-height: 1.1;
    font-weight: 700;
    letter-spacing: -0.5px;
  }

  .quote-change {
    font-size: 17px;
    font-weight: 600;
    line-height: 1.3;
  }

  .quote-metrics {
    width: 100%;
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 8px;
  }

  .metric-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
    padding: 10px 12px;
    border-radius: 8px;
    background: rgba(255, 255, 255, 0.04);
    min-width: 0;
  }

  .metric-label {
    font-size: 15px;
    color: #8c92a4;
    text-transform: none;
    letter-spacing: 0;
  }

  .metric-val {
    font-size: 17px;
    color: #e8ebf4;
  }

  .quote-meta {
    width: 100%;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    margin-left: 0;
    gap: 8px;
  }

  .quote-inline-error {
    font-size: 14px;
    padding: 4px 8px;
  }

  .quote-updated {
    font-size: 15px;
    color: #9aa0b2;
  }

  .quote-icon-btn {
    width: 44px;
    height: 44px;
    border-radius: 8px;
    flex-shrink: 0;
  }

  .quote-icon-btn svg {
    width: 18px;
    height: 18px;
  }

  .quote-hint {
    width: 100%;
    align-items: flex-start;
    gap: 10px;
  }

  .hint-dot {
    margin-top: 8px;
    width: 8px;
    height: 8px;
  }

  .hint-text {
    font-size: 15px;
    line-height: 1.5;
    color: #b8becf;
  }

  .hint-actions {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    justify-content: stretch;
  }

  .hint-btn {
    flex: 1 1 auto;
    min-height: 44px;
    padding: 10px 16px;
    font-size: 16px;
    border-radius: 8px;
  }

  .mini-spinner {
    width: 16px;
    height: 16px;
    margin-top: 4px;
  }
}

@media (max-width: 480px) {
  .quote-change {
    flex-basis: 100%;
  }

  .quote-metrics {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>

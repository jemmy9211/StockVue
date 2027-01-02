<template>
  <transition name="modal-fade">
    <div
      v-if="visible"
      class="modal-backdrop"
      @click.self="$emit('close')"
      role="dialog"
      aria-modal="true"
      aria-labelledby="finnhub-settings-title"
    >
      <div class="modal-card">
        <div class="modal-header">
          <div class="modal-title-group">
            <svg class="modal-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/>
            </svg>
            <h3 id="finnhub-settings-title" class="modal-title">Finnhub 即時報價設定</h3>
          </div>
          <button
            type="button"
            class="modal-close"
            @click="$emit('close')"
            aria-label="關閉設定視窗"
          >&times;</button>
        </div>

        <div class="modal-body">
          <p class="modal-desc">
            輸入您自己的免費 Finnhub API Key 以啟用即時報價（WebSocket 即時串流）。
            尚未擁有金鑰？
            <a
              href="https://finnhub.io/register"
              target="_blank"
              rel="noopener noreferrer"
              class="modal-link"
            >前往 Finnhub 免費申請 &rarr;</a>
          </p>

          <label for="finnhub-key-input" class="input-label">API Key</label>
          <div class="key-input-wrap">
            <input
              id="finnhub-key-input"
              ref="keyInput"
              v-model="draftKey"
              :type="showKey ? 'text' : 'password'"
              class="key-input"
              placeholder="輸入 Finnhub API Key..."
              autocomplete="off"
              spellcheck="false"
              @keyup.enter="handleSave"
            />
            <button
              type="button"
              class="toggle-vis-btn"
              @click="showKey = !showKey"
              :aria-label="showKey ? '隱藏金鑰' : '顯示金鑰'"
              :title="showKey ? '隱藏金鑰' : '顯示金鑰'"
            >
              <svg v-if="!showKey" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/>
                <circle cx="12" cy="12" r="3"/>
              </svg>
              <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94"/>
                <path d="M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19"/>
                <path d="M14.12 14.12a3 3 0 1 1-4.24-4.24"/>
                <line x1="1" y1="1" x2="23" y2="23"/>
              </svg>
            </button>
          </div>

          <div class="storage-notice">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
            </svg>
            <span>金鑰僅儲存在本機瀏覽器的 <code>localStorage</code>，不會上傳或寫入程式碼。僅在查詢報價時直接傳送至 <code>finnhub.io</code>。</span>
          </div>

          <div v-if="statusText" class="modal-status" :class="statusType">
            {{ statusText }}
          </div>
        </div>

        <div class="modal-footer">
          <button
            v-if="hasSavedKey"
            type="button"
            class="btn btn-danger"
            @click="handleClear"
          >清除金鑰</button>
          <div class="footer-right">
            <button type="button" class="btn btn-secondary" @click="$emit('close')">取消</button>
            <button type="button" class="btn btn-primary" @click="handleSave">儲存並啟用</button>
          </div>
        </div>
      </div>
    </div>
  </transition>
</template>

<script>
export default {
  name: 'FinnhubSettingsModal',
  props: {
    visible: { type: Boolean, default: false },
    apiKey: { type: String, default: '' },
  },
  data() {
    return {
      draftKey: '',
      showKey: false,
      statusText: '',
      statusType: 'info',
    };
  },
  computed: {
    hasSavedKey() {
      return Boolean(this.apiKey && this.apiKey.trim());
    },
  },
  watch: {
    visible(isOpen) {
      if (isOpen) {
        this.draftKey = this.apiKey || '';
        this.showKey = false;
        this.statusText = '';
        this.$nextTick(() => {
          if (this.$refs.keyInput) this.$refs.keyInput.focus();
        });
        window.addEventListener('keydown', this.handleKeydown);
      } else {
        window.removeEventListener('keydown', this.handleKeydown);
      }
    },
  },
  beforeDestroy() {
    window.removeEventListener('keydown', this.handleKeydown);
  },
  methods: {
    handleKeydown(e) {
      if (e.key === 'Escape') {
        this.$emit('close');
      }
    },
    handleSave() {
      const trimmed = this.draftKey.trim();
      if (!trimmed) {
        this.statusType = 'warn';
        this.statusText = '請輸入有效的 Finnhub API Key，或點選「清除金鑰」。';
        return;
      }
      this.$emit('save', trimmed);
    },
    handleClear() {
      this.draftKey = '';
      this.statusText = '';
      this.$emit('clear');
    },
  },
};
</script>

<style scoped>
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.2s ease;
}
.modal-fade-enter,
.modal-fade-leave-to {
  opacity: 0;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(6, 8, 18, 0.72);
  backdrop-filter: blur(6px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  z-index: 1200;
}

.modal-card {
  width: 100%;
  max-width: 440px;
  background: #16192c;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6);
  overflow: hidden;
  color: #d0d0d0;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 18px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}

.modal-title-group {
  display: flex;
  align-items: center;
  gap: 8px;
}

.modal-icon {
  width: 16px;
  height: 16px;
  color: #66bb6a;
  flex-shrink: 0;
}

.modal-title {
  font-size: 0.9rem;
  font-weight: 600;
  color: #e8e8e8;
  margin: 0;
}

.modal-close {
  background: none;
  border: none;
  color: #777;
  font-size: 1.3rem;
  line-height: 1;
  padding: 2px 4px;
  cursor: pointer;
}
.modal-close:hover {
  color: #ddd;
}

.modal-body {
  padding: 16px 18px;
}

.modal-desc {
  font-size: 0.78rem;
  line-height: 1.55;
  color: #9aa0b2;
  margin-bottom: 14px;
}

.modal-link {
  color: #66bb6a;
  font-weight: 500;
  white-space: nowrap;
}
.modal-link:hover {
  color: #81c784;
  text-decoration: underline;
}

.input-label {
  display: block;
  font-size: 0.72rem;
  font-weight: 600;
  color: #9aa0b2;
  margin-bottom: 6px;
  letter-spacing: 0.3px;
}

.key-input-wrap {
  position: relative;
  display: flex;
  align-items: center;
}

.key-input {
  width: 100%;
  padding: 9px 38px 9px 12px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 6px;
  color: #f0f0f0;
  font-size: 0.85rem;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  transition: border-color 0.15s, background 0.15s;
}
.key-input:focus {
  border-color: rgba(102, 187, 106, 0.55);
  background: rgba(255, 255, 255, 0.07);
}
.key-input::placeholder {
  color: #5a6072;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
}

.toggle-vis-btn {
  position: absolute;
  right: 6px;
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 4px;
  background: transparent;
  color: #777;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.toggle-vis-btn:hover {
  color: #ccc;
  background: rgba(255, 255, 255, 0.06);
}
.toggle-vis-btn svg {
  width: 15px;
  height: 15px;
}

.storage-notice {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin-top: 12px;
  padding: 9px 11px;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  font-size: 0.7rem;
  line-height: 1.45;
  color: #82889b;
}
.storage-notice svg {
  width: 14px;
  height: 14px;
  flex-shrink: 0;
  margin-top: 2px;
  color: #66bb6a;
}
.storage-notice code {
  background: rgba(255, 255, 255, 0.07);
  padding: 1px 4px;
  border-radius: 3px;
  font-size: 0.68rem;
  color: #c8cddc;
}

.modal-status {
  margin-top: 10px;
  padding: 7px 10px;
  border-radius: 5px;
  font-size: 0.73rem;
}
.modal-status.warn {
  background: rgba(255, 167, 38, 0.12);
  border: 1px solid rgba(255, 167, 38, 0.25);
  color: #ffb74d;
}
.modal-status.info {
  background: rgba(102, 187, 106, 0.1);
  border: 1px solid rgba(102, 187, 106, 0.25);
  color: #81c784;
}

.modal-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 12px 18px;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  background: rgba(0, 0, 0, 0.15);
}

.footer-right {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: auto;
}

.btn {
  padding: 7px 14px;
  border-radius: 6px;
  font-size: 0.76rem;
  font-weight: 600;
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 0.15s;
}

.btn-primary {
  background: rgba(102, 187, 106, 0.2);
  border-color: rgba(102, 187, 106, 0.45);
  color: #81c784;
}
.btn-primary:hover {
  background: rgba(102, 187, 106, 0.3);
  color: #a5d6a7;
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.1);
  color: #aaa;
}
.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.09);
  color: #ddd;
}

.btn-danger {
  background: rgba(239, 83, 80, 0.1);
  border-color: rgba(239, 83, 80, 0.28);
  color: #ef5350;
}
.btn-danger:hover {
  background: rgba(239, 83, 80, 0.2);
}

@media (max-width: 768px) {
  .modal-backdrop {
    align-items: flex-end;
    padding: 0;
  }
  .modal-card {
    max-width: 100%;
    border-radius: 16px 16px 0 0;
    border-bottom: none;
    max-height: 92vh;
    overflow-y: auto;
  }
  .modal-header {
    padding: 14px 16px;
  }
  .modal-icon {
    width: 20px;
    height: 20px;
  }
  .modal-title {
    font-size: 18px;
  }
  .modal-close {
    min-width: 44px;
    min-height: 44px;
    font-size: 26px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }
  .modal-body {
    padding: 16px;
  }
  .modal-desc {
    font-size: 16px;
    line-height: 1.55;
    margin-bottom: 16px;
    color: #b4bacb;
  }
  .input-label {
    font-size: 15px;
    margin-bottom: 8px;
    color: #c0c6d6;
  }
  .key-input {
    min-height: 48px;
    padding: 12px 52px 12px 14px;
    font-size: 16px;
    border-radius: 8px;
  }
  .toggle-vis-btn {
    right: 2px;
    width: 44px;
    height: 44px;
  }
  .toggle-vis-btn svg {
    width: 20px;
    height: 20px;
  }
  .storage-notice {
    font-size: 15px;
    line-height: 1.5;
    padding: 12px;
    gap: 10px;
  }
  .storage-notice svg {
    width: 18px;
    height: 18px;
  }
  .storage-notice code {
    font-size: 14px;
  }
  .modal-status {
    font-size: 15px;
    padding: 10px 12px;
  }
  .modal-footer {
    padding: 14px 16px;
    flex-wrap: wrap;
    gap: 10px;
  }
  .footer-right {
    width: 100%;
    display: flex;
    gap: 10px;
  }
  .btn {
    min-height: 46px;
    padding: 12px 16px;
    font-size: 16px;
    border-radius: 8px;
  }
  .footer-right .btn {
    flex: 1;
  }
  .btn-danger {
    width: 100%;
  }
}
</style>

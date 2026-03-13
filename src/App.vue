<template>
  <div>
    <div class="topbar">
      <div class="topbar-logo">
        <div class="logo-mark">XG</div>
        Xplor Growth
      </div>
      <div class="topbar-sep"></div>
      <div class="topbar-title">Sentence Builder</div>
      <div class="topbar-right">
        <button class="btn btn-outline" type="button" @click="goToGallery">Saved conditions</button>
        <button class="btn btn-outline" type="button" @click="clearAll">Clear</button>
        <button class="btn btn-outline" type="button" @click="loadExample">Load example</button>
        <button class="btn btn-primary" type="button" @click="openSaveModal">Save condition</button>
      </div>
    </div>

    <div v-if="currentView === 'builder'" class="layout">
      <ComponentPalette />
      <div class="canvas">
        <SentenceCanvas
          :tokens="tokens"
          @remove="removeToken"
          @change="updateOutput"
          @num-change="onNumChange"
          @date-change="onDateChange"
          @insert="insertToken"
          @reorder="reorderToken"
        />
        <OutputPanel
          :human-text="sentenceString"
          :json-text="jsonConfig"
          @copy="copyOutput"
        />
      </div>
    </div>

    <div v-else class="gallery-layout">
      <div class="gallery-header">
        <div>
          <div class="gallery-title">Saved conditions</div>
          <div class="gallery-subtitle">
            {{ savedConditions.length ? 'Select a condition to review its details.' : 'You have no saved conditions yet.' }}
          </div>
        </div>
        <button class="btn btn-outline" type="button" @click="goToBuilder">
          Back to builder
        </button>
      </div>

      <div class="conditions-gallery">
        <div v-if="!savedConditions.length" class="conditions-empty">
          <div class="conditions-empty-icon">✶</div>
          <div class="conditions-empty-text">
            Build a condition and click “Save condition” to see it appear here.
          </div>
        </div>
        <div v-else class="conditions-grid">
          <div
            v-for="condition in savedConditions"
            :key="condition.id"
            class="condition-card"
          >
            <div class="condition-card-header">
              <div class="condition-pill">{{ condition.category || 'Uncategorised' }}</div>
              <div class="condition-name">{{ condition.name || 'Untitled condition' }}</div>
            </div>
            <div class="condition-body">
              <div class="condition-sentence">
                {{ condition.sentence || 'No preview sentence.' }}
              </div>
              <pre class="condition-json-preview">{{ condition.json }}</pre>
            </div>
            <div class="condition-meta">
              Saved {{ new Date(condition.createdAt).toLocaleString() }}
            </div>
          </div>
        </div>
      </div>
    </div>

    <div v-if="showSaveModal" class="modal-backdrop">
      <div class="modal-dialog">
        <div class="modal-title">Save condition</div>
        <div class="modal-body">
          <label class="modal-field">
            <span class="modal-label">Category</span>
            <input
              v-model="newConditionCategory"
              type="text"
              class="modal-input"
              placeholder="e.g. Lifecycle, Billing, Engagement"
            />
          </label>
          <label class="modal-field">
            <span class="modal-label">Condition name</span>
            <input
              v-model="newConditionName"
              type="text"
              class="modal-input"
              placeholder="e.g. High value active members"
            />
          </label>
        </div>
        <div class="modal-actions">
          <button class="btn btn-outline" type="button" @click="cancelSave">
            Cancel
          </button>
          <button
            class="btn btn-primary"
            type="button"
            :disabled="!newConditionName.trim()"
            @click="confirmSave"
          >
            Save
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, computed, onMounted } from 'vue';
import ComponentPalette from './components/ComponentPalette.vue';
import SentenceCanvas from './components/SentenceCanvas.vue';
import OutputPanel from './components/OutputPanel.vue';

const tokens = reactive([]);
let idCounter = 0;

const currentView = ref('builder');
const showSaveModal = ref(false);
const newConditionCategory = ref('');
const newConditionName = ref('');
const savedConditions = ref([]);

const STORAGE_KEY = 'xg-sentence-conditions';

function addToken(type) {
  const id = ++idCounter;
  tokens.push({ id, type });
  updateOutput();
}

function insertToken(type, index) {
  const id = ++idCounter;
  tokens.splice(index, 0, { id, type });
  updateOutput();
}

function reorderToken(fromIndex, toIndex) {
  const item = tokens[fromIndex];
  tokens.splice(fromIndex, 1);
  const adjustedTo = fromIndex < toIndex ? toIndex - 1 : toIndex;
  tokens.splice(adjustedTo, 0, item);
  updateOutput();
}

function removeToken(id) {
  const idx = tokens.findIndex((t) => t.id === id);
  if (idx !== -1) {
    tokens.splice(idx, 1);
  }
  updateOutput();
}

function g(id) {
  const el = document.getElementById(id);
  return el ? el.value : '';
}

function getSentenceString() {
  if (!tokens.length) return '';
  return tokens
    .map((t) => {
      if (t.type === 'attribute') return g(`attr-${t.id}`);
      if (t.type === 'boolean') return g(`bool-${t.id}`);
      if (t.type === 'number') {
        const op = g(`numop-${t.id}`);
        const a = g(`numa-${t.id}`) || '…';
        if (op === 'between') return `between ${a} and ${g(`numb-${t.id}`) || '…'}`;
        const labels = {
          'less than': 'less than',
          lte: 'less than or equal to',
          exactly: 'exactly',
          'greater than': 'greater than',
          gte: 'greater than or equal to'
        };
        return `${labels[op] || op} ${a}`;
      }
      if (t.type === 'datepicker') {
        const opEl = document.getElementById(`dateop-${t.id}`);
        if (!opEl) return '';
        const op = opEl.value;
        const label = opEl.options[opEl.selectedIndex]?.text || op;
        if (op === 'alltime') return 'all time';
        if (op === 'today') return 'today';
        if (['lte', 'exactly', 'gte'].includes(op)) {
          const n = g(`datenum-${t.id}`) || '…';
          const unit = g(`dateunit-${t.id}`) || 'days';
          const rel = g(`daterel-${t.id}`) || 'ago';
          return `${label} ${n} ${unit} ${rel}`;
        }
        if (['specific', 'after', 'before'].includes(op))
          return `${label} ${g(`datecala-${t.id}`) || '…'}`;
        if (op === 'between')
          return `between ${g(`datecala-${t.id}`) || '…'} and ${g(`datecalb-${t.id}`) || '…'}`;
      }
      return '';
    })
    .join(' ');
}

function getJsonConfig() {
  const components = tokens.map((t) => {
    if (t.type === 'attribute') return { type: 'attribute', value: g(`attr-${t.id}`) };
    if (t.type === 'boolean') return { type: 'boolean', value: g(`bool-${t.id}`) };
    if (t.type === 'number') {
      const op = g(`numop-${t.id}`);
      const obj = {
        type: 'choose_number',
        operator: op,
        value: Number(g(`numa-${t.id}`)) || null
      };
      if (op === 'between') obj.value_b = Number(g(`numb-${t.id}`)) || null;
      return obj;
    }
    if (t.type === 'datepicker') {
      const op = g(`dateop-${t.id}`);
      const obj = { type: 'date_picker', operator: op };
      if (['lte', 'exactly', 'gte'].includes(op)) {
        obj.value = g(`datenum-${t.id}`) || null;
        obj.unit = g(`dateunit-${t.id}`);
        obj.relative = g(`daterel-${t.id}`);
      }
      if (['specific', 'after', 'before'].includes(op)) obj.date = g(`datecala-${t.id}`);
      if (op === 'between') {
        obj.date_from = g(`datecala-${t.id}`);
        obj.date_to = g(`datecalb-${t.id}`);
      }
      return obj;
    }
    return null;
  });
  return JSON.stringify({ components }, null, 2);
}

const sentenceString = computed(() => getSentenceString());
const jsonConfig = computed(() => getJsonConfig());

function updateOutput() {
  // Kept for compatibility with original logic entry points.
}

function openSaveModal() {
  newConditionCategory.value = '';
  newConditionName.value = '';
  showSaveModal.value = true;
}

function cancelSave() {
  showSaveModal.value = false;
}

function confirmSave() {
  const name = newConditionName.value.trim();
  const category = newConditionCategory.value.trim();
  if (!name) return;

  const condition = {
    id: Date.now(),
    category,
    name,
    sentence: sentenceString.value,
    json: jsonConfig.value,
    createdAt: new Date().toISOString()
  };

  savedConditions.value.unshift(condition);
  try {
    window.localStorage.setItem(STORAGE_KEY, JSON.stringify(savedConditions.value));
  } catch (e) {
    // ignore storage errors
  }

  showSaveModal.value = false;
  currentView.value = 'gallery';
}

function goToGallery() {
  currentView.value = 'gallery';
}

function goToBuilder() {
  currentView.value = 'builder';
}

function onNumChange(id) {
  const op = document.getElementById(`numop-${id}`)?.value;
  const isBetween = op === 'between';
  const andEl = document.getElementById(`numand-${id}`);
  const bEl = document.getElementById(`numb-${id}`);
  if (andEl) andEl.style.display = isBetween ? 'flex' : 'none';
  if (bEl) bEl.style.display = isBetween ? 'inline-block' : 'none';
}

function onDateChange(id) {
  const opEl = document.getElementById(`dateop-${id}`);
  if (!opEl) return;
  const op = opEl.value;
  const isRel = ['lte', 'exactly', 'gte'].includes(op);
  const isCal = ['specific', 'after', 'before'].includes(op);
  const isBetween = op === 'between';

  const show = (domId, vis) => {
    const el = document.getElementById(domId);
    if (el) el.style.display = vis ? (el.tagName === 'INPUT' ? 'inline-block' : 'flex') : 'none';
  };

  show(`datenum-${id}`, isRel);
  show(`dateunitwrap-${id}`, isRel);
  show(`daterelwrap-${id}`, isRel);
  show(`datecala-${id}`, isCal || isBetween);
  show(`dateand-${id}`, isBetween);
  show(`datecalb-${id}`, isBetween);
}

async function copyOutput(which) {
  const text =
    which === 'human'
      ? document.getElementById('outputHuman')?.textContent || ''
      : document.getElementById('outputJson')?.textContent || '';
  try {
    await navigator.clipboard.writeText(text);
  } catch (e) {
    // ignore
  }
  const btn = document.getElementById(which === 'human' ? 'copyHuman' : 'copyJson');
  if (btn) {
    btn.textContent = '✓ copied';
    btn.classList.add('ok');
    setTimeout(() => {
      btn.textContent = 'copy';
      btn.classList.remove('ok');
    }, 1800);
  }
}

function clearAll() {
  tokens.splice(0, tokens.length);
  idCounter = 0;
}

function loadExample() {
  clearAll();
  ['attribute', 'boolean', 'datepicker', 'number'].forEach((t) => addToken(t));
  setTimeout(() => {
    const a = document.getElementById(`attr-${1}`);
    if (a) a.value = 'Membership Package';
    const b = document.getElementById(`bool-${2}`);
    if (b) b.value = 'has';
    const dop = document.getElementById(`dateop-${3}`);
    if (dop) {
      dop.value = 'lte';
      onDateChange(3);
    }
    const dn = document.getElementById(`datenum-${3}`);
    if (dn) dn.value = '30';
    const nop = document.getElementById(`numop-${4}`);
    if (nop) nop.value = 'greater than';
    const na = document.getElementById(`numa-${4}`);
    if (na) na.value = '5';
  }, 30);
}

onMounted(() => {
  try {
    const raw = window.localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (Array.isArray(parsed)) {
        savedConditions.value = parsed;
      }
    }
  } catch (e) {
    // ignore load errors
  }
});
</script>


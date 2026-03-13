<template>
  <div class="sentence-canvas-container">
    <div class="sentence-area">
      <div class="sentence-toolbar">
        <div class="sentence-toolbar-label">Condition</div>
      </div>
      <div
        ref="sentenceBodyRef"
        class="sentence-body"
        :class="{ 'drag-over': isDragOver }"
        @dragover.prevent="onDragOver"
        @dragenter.prevent="onDragEnter"
        @dragleave="onDragLeave"
        @drop.prevent="onDrop"
      >
        <div
          v-if="!tokens.length"
          class="empty-state"
          id="emptyState"
        >
          <div class="empty-icon">⟶</div>
          <div>Drag components from the left to build your sentence</div>
        </div>

        <div
          v-for="(element, index) in tokens"
          :key="element.id"
          class="token-drag-wrapper"
          draggable="true"
          @dragstart="onTokenDragStart($event, element, index)"
          @dragend="onTokenDragEnd($event)"
        >
          <TokenComponent
            :token="element"
            @remove="onRemoveAnimated"
            @change="onChange"
            @num-change="onNumChange"
            @date-change="onDateChange"
          />
        </div>

        <div ref="insertLineRef" class="insert-line"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue';
import { gsap } from 'gsap';
import TokenComponent from './TokenComponent.vue';

const props = defineProps({
  tokens: {
    type: Array,
    required: true
  }
});

const emit = defineEmits(['remove', 'change', 'num-change', 'date-change', 'insert', 'reorder']);

const sentenceBodyRef = ref(null);
const insertLineRef = ref(null);
const isDragOver = ref(false);
const draggingTokenIndex = ref(-1);
let currentInsertIndex = 0;

function getInsertIndex(event) {
  const body = sentenceBodyRef.value;
  if (!body) return 0;
  const wrappers = [...body.querySelectorAll('.token-drag-wrapper')];
  if (!wrappers.length) return 0;
  const cursorX = event.clientX;
  for (let i = 0; i < wrappers.length; i++) {
    const rect = wrappers[i].getBoundingClientRect();
    if (cursorX < rect.left + rect.width / 2) return i;
  }
  return wrappers.length;
}

function updateInsertLine(index) {
  const body = sentenceBodyRef.value;
  const line = insertLineRef.value;
  if (!body || !line) return;

  const bodyRect = body.getBoundingClientRect();
  const wrappers = [...body.querySelectorAll('.token-drag-wrapper')];

  let xPos;
  if (!wrappers.length) {
    xPos = 16;
  } else if (index <= 0) {
    xPos = wrappers[0].getBoundingClientRect().left - bodyRect.left - 4;
  } else if (index >= wrappers.length) {
    const last = wrappers[wrappers.length - 1].getBoundingClientRect();
    xPos = last.right - bodyRect.left + 4;
  } else {
    const prev = wrappers[index - 1].getBoundingClientRect();
    const curr = wrappers[index].getBoundingClientRect();
    xPos = (prev.right + curr.left) / 2 - bodyRect.left;
  }

  gsap.set(line, { left: xPos, display: 'block' });
  gsap.to(line, { opacity: 1, duration: 0.1 });
}

function hideInsertLine() {
  const line = insertLineRef.value;
  if (!line) return;
  gsap.to(line, {
    opacity: 0,
    duration: 0.1,
    onComplete: () => {
      if (line) gsap.set(line, { display: 'none' });
    }
  });
}

function onDragEnter() {
  isDragOver.value = true;
}

function onDragLeave(event) {
  const body = sentenceBodyRef.value;
  if (body && !body.contains(event.relatedTarget)) {
    isDragOver.value = false;
    hideInsertLine();
  }
}

function onDragOver(event) {
  const isReorder = event.dataTransfer.types.includes('tokenindex');
  event.dataTransfer.dropEffect = isReorder ? 'move' : 'copy';
  currentInsertIndex = getInsertIndex(event);
  updateInsertLine(currentInsertIndex);
}

function onDrop(event) {
  isDragOver.value = false;
  hideInsertLine();

  const componentType = event.dataTransfer.getData('componentType');
  const tokenIndexStr = event.dataTransfer.getData('tokenIndex');

  if (componentType) {
    const idx = currentInsertIndex;
    emit('insert', componentType, idx);
    nextTick(() => {
      const body = sentenceBodyRef.value;
      if (!body) return;
      const wrappers = [...body.querySelectorAll('.token-drag-wrapper')];
      const target = wrappers[idx]?.querySelector('.token-component');
      if (target) {
        gsap.from(target, { scale: 0.9, opacity: 0, duration: 0.3, ease: 'back.out(1.7)' });
      }
    });
  } else if (tokenIndexStr !== '') {
    const fromIndex = parseInt(tokenIndexStr);
    const toIndex = currentInsertIndex;
    if (!isNaN(fromIndex) && fromIndex !== toIndex && fromIndex !== toIndex - 1) {
      emit('reorder', fromIndex, toIndex);
      nextTick(() => {
        const body = sentenceBodyRef.value;
        if (!body) return;
        const adjustedTo = fromIndex < toIndex ? toIndex - 1 : toIndex;
        const wrappers = [...body.querySelectorAll('.token-drag-wrapper')];
        const target = wrappers[adjustedTo]?.querySelector('.token-component');
        if (target) {
          gsap.from(target, { scale: 0.9, opacity: 0, duration: 0.3, ease: 'back.out(1.7)' });
        }
      });
    }
  }

  draggingTokenIndex.value = -1;
}

function onTokenDragStart(event, element, index) {
  event.dataTransfer.effectAllowed = 'move';
  event.dataTransfer.setData('tokenIndex', String(index));
  event.dataTransfer.setData('tokenId', String(element.id));
  draggingTokenIndex.value = index;

  const wrapper = event.currentTarget;
  gsap.to(wrapper, { scale: 1.05, duration: 0.15, ease: 'power2.out' });
}

function onTokenDragEnd(event) {
  draggingTokenIndex.value = -1;
  const wrapper = event.currentTarget;
  gsap.killTweensOf(wrapper);
  gsap.to(wrapper, { scale: 1, duration: 0.2, ease: 'power2.out' });
  hideInsertLine();
  isDragOver.value = false;
}

function onRemoveAnimated(id) {
  const el = document.getElementById(`token-${id}`);
  if (el) {
    gsap.to(el, {
      scale: 0.85,
      opacity: 0,
      duration: 0.2,
      onComplete: () => emit('remove', id)
    });
  } else {
    emit('remove', id);
  }
}

function onChange() {
  emit('change');
}

function onNumChange(id) {
  emit('num-change', id);
}

function onDateChange(id) {
  emit('date-change', id);
}
</script>

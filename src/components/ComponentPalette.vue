<template>
  <div class="sidebar">
    <div class="sidebar-label">Components</div>
    <div
      v-for="element in paletteItems"
      :key="element.type"
      class="comp-chip"
      :data-type="element.type"
      draggable="true"
      @dragstart="onDragStart($event, element)"
      @dragend="onDragEnd($event)"
    >
      <div
        class="comp-icon"
        :class="element.iconClass"
        :style="element.iconStyle"
      >
        {{ element.icon }}
      </div>
      <div class="comp-info">
        <div class="comp-name">{{ element.name }}</div>
        <div class="comp-hint">{{ element.hint }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { gsap } from 'gsap';

const paletteItems = ref([
  {
    type: 'attribute',
    name: 'Attribute',
    hint: '1 dropdown',
    icon: 'A',
    iconClass: 'icon-attr',
    iconStyle: null
  },
  {
    type: 'datepicker',
    name: 'Date Picker',
    hint: 'conditional fields',
    icon: '◫',
    iconClass: 'icon-date',
    iconStyle: 'font-size:15px;'
  },
  {
    type: 'boolean',
    name: 'Boolean',
    hint: '2-option toggle',
    icon: 'B',
    iconClass: 'icon-bool',
    iconStyle: null
  },
  {
    type: 'number',
    name: 'Choose Number',
    hint: 'operator + value',
    icon: '#',
    iconClass: 'icon-num',
    iconStyle: null
  }
]);

function onDragStart(event, element) {
  event.dataTransfer.effectAllowed = 'copy';
  event.dataTransfer.setData('componentType', element.type);

  const chip = event.currentTarget;
  chip.classList.add('dragging');
  gsap.to(chip, {
    scale: 1.05,
    boxShadow: '0 8px 24px rgba(0,0,0,0.18)',
    duration: 0.15,
    ease: 'power2.out'
  });
}

function onDragEnd(event) {
  const chip = event.currentTarget;
  chip.classList.remove('dragging');
  gsap.to(chip, {
    scale: 1,
    boxShadow: '0 0 0 rgba(0,0,0,0)',
    duration: 0.2,
    ease: 'power2.out'
  });
}
</script>


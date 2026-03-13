<template>
  <div
    class="token-component"
    :id="`token-${token.id}`"
    v-motion="{
      initial: { scale: 0.93, opacity: 0 },
      enter: { scale: 1, opacity: 1 },
      transition: { type: 'spring', stiffness: 260, damping: 20 }
    }"
  >
    <span
      class="token-label"
      :class="labelClass"
    >
      {{ labelText }}
    </span>
    <div
      class="token-fields"
      :id="`fields-${token.id}`"
    >
      <template v-if="token.type === 'attribute'">
        <div class="select-wrapper">
          <select
            class="field-select"
            :id="`attr-${token.id}`"
            @change="onChange"
          >
            <option>Credit Package</option>
            <option>Membership Package</option>
            <option>Instructor</option>
            <option>Class Type</option>
            <option>Location</option>
            <option>User Tag</option>
          </select>
          <span class="select-arrow">▾</span>
        </div>
      </template>

      <template v-else-if="token.type === 'boolean'">
        <div class="select-wrapper">
          <select
            class="field-select"
            :id="`bool-${token.id}`"
            @change="onChange"
          >
            <option>is</option>
            <option>is not</option>
            <option>has</option>
            <option>has not</option>
            <option>any of the following</option>
            <option>any except the following</option>
          </select>
          <span class="select-arrow">▾</span>
        </div>
      </template>

      <template v-else-if="token.type === 'number'">
        <div class="select-wrapper">
          <select
            class="field-select"
            :id="`numop-${token.id}`"
            @change="onNumChangeInternal"
          >
            <option value="less than">less than</option>
            <option value="lte">less than or equal to</option>
            <option value="exactly">exactly</option>
            <option value="greater than">greater than</option>
            <option value="gte">greater than or equal to</option>
            <option value="between">between</option>
          </select>
          <span class="select-arrow">▾</span>
        </div>

        <input
          class="field-input"
          type="number"
          :id="`numa-${token.id}`"
          placeholder="0"
          @input="onChange"
        />

        <span
          class="field-static"
          :id="`numand-${token.id}`"
          style="display:none;"
        >
          and
        </span>

        <input
          class="field-input"
          type="number"
          :id="`numb-${token.id}`"
          placeholder="0"
          style="display:none;"
          @input="onChange"
        />
      </template>

      <template v-else-if="token.type === 'datepicker'">
        <div class="select-wrapper">
          <select
            class="field-select"
            :id="`dateop-${token.id}`"
            @change="onDateChangeInternal"
          >
            <option value="alltime">All time</option>
            <option value="lte">Less than or equal to</option>
            <option value="exactly">Exactly</option>
            <option value="gte">Greater than or equal to</option>
            <option value="today">Today</option>
            <option value="specific">On a specific date</option>
            <option value="after">After a specific date</option>
            <option value="before">Before a specific date</option>
            <option value="between">Between two dates</option>
          </select>
          <span class="select-arrow">▾</span>
        </div>

        <input
          class="field-input"
          type="number"
          :id="`datenum-${token.id}`"
          placeholder="0"
          style="display:none;"
          @input="onChange"
        />

        <div
          class="select-wrapper"
          :id="`dateunitwrap-${token.id}`"
          style="display:none;"
        >
          <select
            class="field-select"
            :id="`dateunit-${token.id}`"
            @change="onChange"
          >
            <option>days</option>
            <option>months</option>
            <option>quarters</option>
            <option>years</option>
          </select>
          <span class="select-arrow">▾</span>
        </div>

        <div
          class="select-wrapper"
          :id="`daterelwrap-${token.id}`"
          style="display:none;"
        >
          <select
            class="field-select"
            :id="`daterel-${token.id}`"
            @change="onChange"
          >
            <option>ago</option>
            <option>from now</option>
          </select>
          <span class="select-arrow">▾</span>
        </div>

        <input
          class="field-input"
          type="date"
          :id="`datecala-${token.id}`"
          style="display:none;width:130px;"
          @input="onChange"
        />

        <span
          class="field-static"
          :id="`dateand-${token.id}`"
          style="display:none;"
        >
          and
        </span>

        <input
          class="field-input"
          type="date"
          :id="`datecalb-${token.id}`"
          style="display:none;width:130px;"
          @input="onChange"
        />
      </template>
    </div>
    <button
      class="token-remove"
      type="button"
      @click="onRemove"
    >
      ×
    </button>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  token: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['remove', 'change', 'num-change', 'date-change']);

const labelClass = computed(() => {
  if (props.token.type === 'attribute') return 'label-attr';
  if (props.token.type === 'boolean') return 'label-bool';
  if (props.token.type === 'number') return 'label-num';
  if (props.token.type === 'datepicker') return 'label-date';
  return '';
});

const labelText = computed(() => {
  if (props.token.type === 'attribute') return 'Attr';
  if (props.token.type === 'boolean') return 'Bool';
  if (props.token.type === 'number') return 'Num';
  if (props.token.type === 'datepicker') return 'Date';
  return '';
});

function onRemove() {
  emit('remove', props.token.id);
}

function onChange() {
  emit('change');
}

function onNumChangeInternal() {
  emit('num-change', props.token.id);
}

function onDateChangeInternal() {
  emit('date-change', props.token.id);
}
</script>


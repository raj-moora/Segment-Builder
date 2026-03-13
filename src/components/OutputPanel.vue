<template>
  <div class="output-area">
    <div class="output-box">
      <div class="output-header">
        Human-readable
        <button
          class="copy-btn"
          id="copyHuman"
          type="button"
          @click="onCopyHuman"
        >
          copy
        </button>
      </div>
      <div
        class="output-body"
        id="outputHuman"
        :style="humanStyle"
      >
        {{ humanTextDisplay }}
      </div>
    </div>
    <div class="output-box">
      <div class="output-header">
        JSON Config
        <button
          class="copy-btn"
          id="copyJson"
          type="button"
          @click="onCopyJson"
        >
          copy
        </button>
      </div>
      <div
        class="output-body"
        id="outputJson"
        v-html="jsonHighlighted"
      ></div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  humanText: {
    type: String,
    required: true
  },
  jsonText: {
    type: String,
    required: true
  }
});

const emit = defineEmits(['copy']);

const humanTextDisplay = computed(() =>
  props.humanText && props.humanText.length
    ? props.humanText
    : 'Sentence will appear here…'
);

const humanStyle = computed(() => {
  if (props.humanText && props.humanText.length) {
    return {
      fontFamily: 'var(--font-sans)',
      fontStyle: 'normal',
      color: 'var(--text)',
      fontSize: '13px'
    };
  }
  return {
    fontFamily: 'var(--font-sans)',
    fontStyle: 'italic',
    color: 'var(--text3)'
  };
});

function syntaxHighlight(json) {
  return json
    .replace(
      /("type"|"value"|"operator"|"unit"|"relative"|"date"|"date_from"|"date_to"|"value_b"|"components")/g,
      '<span class="k">$1</span>'
    )
    .replace(/: "([^"]+)"/g, ': <span class="s">"$1"</span>')
    .replace(/: (\d+)/g, ': <span class="n">$1</span>');
}

const jsonHighlighted = computed(() => syntaxHighlight(props.jsonText));

function onCopyHuman() {
  emit('copy', 'human');
}

function onCopyJson() {
  emit('copy', 'json');
}
</script>


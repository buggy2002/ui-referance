<script setup>
const props = defineProps({
  variant: {
    type: Number,
    default: 1,
  },
});
</script>

<template>
  <button :class="['button', `button-${props.variant}`]" type="button">
    <slot>click me</slot>
  </button>
</template>

<style scoped>
.button {
  padding: 0.7em 1.7em;
  font-size: 18px;
  border-radius: 0.5em;
  cursor: pointer;
  transition: all 0.3s;
}

.button-1 {
  color: var(--button-light-text);
  background: var(--button-light-bg);
  border: 1px solid var(--button-light-border);
  box-shadow: var(--button-light-shadow);
}

.button-1:active {
  color: var(--button-light-text-active);
  box-shadow: var(--button-light-shadow-inset);
}

.button-2 {
  color: var(--button-light-text);
  background: var(--button-light-bg);
  border: 1px solid var(--button-light-border);
  box-shadow: var(--button-light-shadow);
}

.button-2:active {
  color: var(--button-light-text-active);
  box-shadow:
    0 0 0 transparent,
    0 0 0 transparent,
    var(--button-light-shadow-inset);
}

.button-3 {
  color: var(--button-dark-text);
  background: var(--button-dark-bg);
  border: 1px solid var(--button-dark-border);
  box-shadow: var(--button-dark-shadow);
}

.button-3:active {
  color: var(--button-light-text-active);
  box-shadow: var(--button-dark-shadow-inset);
}
</style>

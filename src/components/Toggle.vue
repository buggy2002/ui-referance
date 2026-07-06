<script setup>
const model = defineModel({
  type: Boolean,
  default: false,
})

defineProps({
  onLabel: {
    type: String,
    default: 't',
  },
  offLabel: {
    type: String,
    default: 't',
  },
  ariaLabel: {
    type: String,
    default: 'Toggle',
  },
})
</script>

<template>
  <label class="toggle">
    <input v-model="model" :aria-label="ariaLabel" type="checkbox" />
    <span class="track">
      <span class="thumb">{{ model ? onLabel : offLabel }}</span>
    </span>
  </label>
</template>

<style scoped>
.toggle {
  display: inline-flex;
  cursor: pointer;
}

.toggle input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.track {
  width: 74px;
  height: 42px;
  padding: 4px;
  border-radius: 999px;
  background: var(--toggle-track-bg);
  box-shadow: var(--toggle-track-shadow);
  display: flex;
  align-items: center;
  transition: background 0.3s ease, box-shadow 0.3s ease;
}

.thumb {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-weight: 700;
  font-size: 15px;
  color: var(--toggle-thumb-text);
  background: var(--toggle-thumb-bg);
  box-shadow: var(--toggle-thumb-shadow);
  transition: transform 0.3s ease, color 0.3s ease, background 0.3s ease;
}

.toggle input:checked + .track {
  background: var(--toggle-track-active-bg);
  box-shadow: var(--toggle-track-active-shadow);
}

.toggle input:checked + .track .thumb {
  transform: translateX(32px);
  color: var(--toggle-thumb-active-text);
  background: var(--toggle-thumb-active-bg);
  box-shadow: var(--toggle-thumb-active-shadow);
}
</style>

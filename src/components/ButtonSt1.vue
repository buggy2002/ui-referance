<script setup>
import Button from './Button.vue'
import Toggle from './Toggle.vue'

const showcaseItems = [
  {
    id: 'hello-button',
    title: 'Hello Button',
    description: 'Animated neumorphic letter button.',
    type: 'hello',
  },
  {
    id: 'classic-button-toggle',
    title: 'Classic Pair',
    description: 'Original button and toggle style kept in the same collection.',
    type: 'pair',
  },
]
</script>

<template>
  <div class="button-st1">
    <article
      v-for="item in showcaseItems"
      :key="item.id"
      class="showcase-card"
    >
      <div class="card-header">
        <h2>{{ item.title }}</h2>
        <p>{{ item.description }}</p>
      </div>

      <div v-if="item.type === 'hello'" class="hello-preview">
        <button class="hello-button" type="button" aria-label="HELLO button">
          <span>H</span>
          <span>E</span>
          <span>L</span>
          <span>L</span>
          <span>O</span>
        </button>
      </div>

      <div v-else class="pair-preview">
        <div class="pair-head">Button</div>
        <div class="pair-head">Toggle</div>

        <div class="pair-cell">
          <Button :variant="1">click me</Button>
        </div>
        <div class="pair-cell">
          <Toggle />
        </div>
      </div>
    </article>
  </div>
</template>

<style scoped>
.button-st1 {
  display: grid;
  gap: 24px;
}

.showcase-card {
  padding: 24px;
  border-radius: 24px;
  background: var(--panel-bg);
  box-shadow: var(--panel-shadow);
}

.card-header {
  margin-bottom: 18px;
}

.card-header h2 {
  margin: 0 0 6px;
  font-size: 22px;
  color: var(--app-text);
}

.card-header p {
  margin: 0;
  color: var(--app-text-soft);
}

.hello-preview {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 220px;
}

.hello-button {
  cursor: pointer;
  padding: 12px 18px;
  border-radius: 30px;
  border: none;
  display: inline-block;
  overflow: hidden;
  background: #ffffff;
  box-shadow:
    inset 6px 6px 12px rgba(0, 0, 0, 0.1),
    inset -6px -6px 12px rgba(255, 255, 255, 0.7),
    6px 6px 12px rgba(0, 0, 0, 0.1),
    -6px -6px 12px rgba(255, 255, 255, 0.7);
  transition:
    box-shadow 0.3s ease,
    transform 0.1s ease;
}

.hello-button span {
  font-family: Arial, sans-serif;
  font-weight: 900;
  font-size: 24px;
  color: #777777;
  text-shadow:
    2px 2px 3px rgba(0, 0, 0, 0.2),
    -2px -2px 3px rgba(255, 255, 255, 0.8);
  position: relative;
  display: inline-block;
  transition:
    transform 0.3s ease-out,
    color 0.3s ease-out,
    text-shadow 0.3s ease-out;
  z-index: 1;
  padding: 0 4px;
}

.hello-button span:hover {
  transform: translateY(-7px);
  color: #444444;
  text-shadow:
    2px 2px 5px rgba(0, 0, 0, 0.3),
    -2px -2px 5px rgba(255, 255, 255, 0.9);
}

.hello-button:hover {
  box-shadow:
    inset 3px 3px 6px rgba(0, 0, 0, 0.1),
    inset -3px -3px 6px rgba(255, 255, 255, 0.9),
    4px 4px 10px rgba(0, 0, 0, 0.1),
    -4px -4px 10px rgba(255, 255, 255, 0.9);
}

.hello-button:active {
  box-shadow:
    inset 2px 2px 4px rgba(0, 0, 0, 0.2),
    inset -2px -2px 4px rgba(255, 255, 255, 0.8);
  transform: scale(0.98);
}

.pair-preview {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 140px;
  gap: 18px 24px;
  align-items: center;
}

.pair-head {
  font-size: 18px;
  font-weight: 700;
  color: var(--app-text-soft);
}

.pair-cell {
  display: flex;
  align-items: center;
}

:global(:root[data-theme='dark']) .hello-button {
  background: #2b2b2b;
  box-shadow:
    inset 6px 6px 12px rgba(0, 0, 0, 0.45),
    inset -6px -6px 12px rgba(255, 255, 255, 0.05),
    6px 6px 12px rgba(0, 0, 0, 0.35),
    -6px -6px 12px rgba(255, 255, 255, 0.04);
}

:global(:root[data-theme='dark']) .hello-button span {
  color: #c6c6c6;
  text-shadow:
    2px 2px 3px rgba(0, 0, 0, 0.45),
    -1px -1px 2px rgba(255, 255, 255, 0.05);
}

:global(:root[data-theme='dark']) .hello-button span:hover {
  color: #f1f1f1;
  text-shadow:
    2px 2px 5px rgba(0, 0, 0, 0.55),
    -1px -1px 3px rgba(255, 255, 255, 0.08);
}

:global(:root[data-theme='dark']) .hello-button:hover {
  box-shadow:
    inset 3px 3px 6px rgba(0, 0, 0, 0.35),
    inset -3px -3px 6px rgba(255, 255, 255, 0.06),
    4px 4px 10px rgba(0, 0, 0, 0.35),
    -4px -4px 10px rgba(255, 255, 255, 0.05);
}

:global(:root[data-theme='dark']) .hello-button:active {
  box-shadow:
    inset 2px 2px 4px rgba(0, 0, 0, 0.5),
    inset -2px -2px 4px rgba(255, 255, 255, 0.05);
}

@media (max-width: 640px) {
  .showcase-card {
    padding: 20px 18px;
  }

  .pair-preview {
    grid-template-columns: 1fr;
  }
}
</style>

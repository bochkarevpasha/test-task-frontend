<script setup lang="ts">
import type { Item } from "../types";

interface Props {
  title: string;
  items: Item[];
  isActive: (item: Item) => boolean;
}

defineProps<Props>();

const emit = defineEmits<{
  select: [item: Item];
}>();

const handleSelect = (item: Item) => {
  emit("select", item);
};
</script>

<template>
  <div class="bottom-block">
    <div class="bottom-block__title">{{ title }}</div>
    <div class="bottom-block__items">
      <button
        v-for="item in items"
        :key="item.id"
        class="item-box"
        :class="{ 'item-box--active': isActive(item) }"
        type="button"
        @click="handleSelect(item)"
      >
        {{ item.name }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.bottom-block {
  flex: 1;
  border: 2px solid #222;
  padding: 16px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
}

.bottom-block__title {
  margin-bottom: 12px;
  font-weight: 600;
}

.bottom-block__items {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.item-box {
  border: 2px solid #222;
  padding: 8px 12px;
  background: #fff;
  cursor: pointer;
  font-size: 13px;
  white-space: nowrap;
  transition:
    background-color 0.15s ease,
    color 0.15s ease;
}

.item-box--active {
  background: #222;
  color: #fff;
}

button.item-box {
  outline: none;
}

button.item-box:focus-visible {
  box-shadow: 0 0 0 2px #2684ff;
}
</style>

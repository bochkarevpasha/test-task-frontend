<script setup lang="ts">
import { computed, ref } from "vue";
import BottomBlock from "../components/BottomBlock.vue";
import type { Item } from "../types";

const leftItems = ref<Item[]>([
  { id: 1, name: "Shoes 1" },
  { id: 2, name: "Shoes 2" },
  { id: 3, name: "Shoes 3" },
  { id: 4, name: "Shoes 4" },
  { id: 5, name: "T-shirt 1" },
  { id: 6, name: "T-shirt 2" },
  { id: 7, name: "T-shirt 3" },
  { id: 8, name: "T-shirt 4" },
]);

const rightItems = ref<Item[]>([
  { id: 11, name: "Jacket 1" },
  { id: 12, name: "Jacket 2" },
  { id: 13, name: "Jacket 3" },
  { id: 14, name: "Jacket 4" },
  { id: 15, name: "Hoodie 1" },
  { id: 16, name: "Hoodie 2" },
  { id: 17, name: "Hoodie 3" },
  { id: 18, name: "Hoodie 4" },
]);


const selectedLeftItems = ref<Item[]>([]);
const selectedRightItem = ref<Item | null>(null);

const maxLeftSelection = 6;

const leftSelectionInfo = computed(() => {
  return `${selectedLeftItems.value.length} / ${maxLeftSelection}`;
});

const isLeftSelected = (item: Item) =>
  selectedLeftItems.value.some((selected) => selected.id === item.id);

const isRightSelected = (item: Item) => selectedRightItem.value?.id === item.id;

const toggleLeftItem = (item: Item) => {
  const existsIndex = selectedLeftItems.value.findIndex(
    (selected) => selected.id === item.id,
  );

  if (existsIndex !== -1) {
    selectedLeftItems.value.splice(existsIndex, 1);
    return;
  }

  if (selectedLeftItems.value.length >= maxLeftSelection) {
    return;
  }

  selectedLeftItems.value.push(item);
};

const selectRightItem = (item: Item) => {
  if (selectedRightItem.value?.id === item.id) {
    // позволяет снять выбор повторным кликом
    selectedRightItem.value = null;
  } else {
    selectedRightItem.value = item;
  }
};
</script>

<template>
  <div class="page">
    <div class="page__top">
      <div class="top-block top-block--left">
        <div class="top-block__header">
          <span class="top-block__title">Selected from my items</span>
          <span class="top-block__counter"
            >selected: {{ leftSelectionInfo }}</span
          >
        </div>
        <div class="top-block__items">
          <div
            v-for="item in selectedLeftItems"
            :key="item.id"
            class="item-box item-box--selected"
          >
            {{ item.name }}
          </div>
        </div>
      </div>

      <div class="top-block top-block--right">
        <div class="top-block__header">
          <span class="top-block__title">Selected item</span>
        </div>
        <div class="top-block__items top-block__items--single">
          <div v-if="selectedRightItem" class="item-box item-box--selected">
            {{ selectedRightItem.name }}
          </div>
          <div v-else class="top-block__placeholder">No item selected</div>
        </div>
      </div>
    </div>

    <div class="page__bottom">
      <BottomBlock
        title="My items"
        :items="leftItems"
        :is-active="isLeftSelected"
        @select="toggleLeftItem"
      />

      <BottomBlock
        title="Items to choose"
        :items="rightItems"
        :is-active="isRightSelected"
        @select="selectRightItem"
      />
    </div>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  padding: 24px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 24px;
  font-family:
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
}

.page__top {
  display: flex;
  gap: 24px;
}

.top-block {
  flex: 1;
  border: 2px solid #222;
  padding: 16px;
  box-sizing: border-box;
  min-height: 140px;
  display: flex;
  flex-direction: column;
}

.top-block__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  font-size: 14px;
}

.top-block__title {
  font-weight: 600;
}

.top-block__counter {
  font-style: italic;
}

.top-block__items {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.top-block__items--single {
  align-items: center;
  justify-content: center;
}

.top-block__placeholder {
  font-size: 14px;
  color: #888;
}

.page__bottom {
  display: flex;
  gap: 24px;
  flex: 1;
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

.item-box--selected {
  background: #f0f0f0;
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

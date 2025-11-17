<script setup lang="ts">
import { reactive, ref } from 'vue'

import { compact } from '../../src/helpers/common'

let index = 5

const draggable = ref(true)
const gridLayoutRef = ref<InstanceType<any> | null>(null)
const resizable = ref(true)
const colNum = ref(12)
const selectedItemId = ref<string | null>(null)
const insertCount = ref(1)

const layout = reactive([
  { x: 0, y: 0, w: 2, h: 2, i: '0', float: false },
  { x: 2, y: 0, w: 2, h: 2, i: '1', float: false },
  { x: 4, y: 0, w: 2, h: 2, i: '2', float: false },
  { x: 6, y: 0, w: 2, h: 2, i: '3', float: false },
  { x: 8, y: 0, w: 2, h: 2, i: '4', float: false },
])

function selectItem(id: string) {
  selectedItemId.value = selectedItemId.value === id ? null : id
}

function addItem() {
  if (selectedItemId.value) {
    // 在选中的组件后面插入
    const selectedIndex = layout.findIndex(item => item.i === selectedItemId.value)
    if (selectedIndex > -1) {
      const selectedItem = layout[selectedIndex]
      const insertPosition = selectedIndex + 1

      // 插入多个组件
      for (let i = 0; i < insertCount.value; i++) {
        const newItem = {
          x: (selectedItem.x + (i + 1) * 2) % (colNum.value || 12),
          y: selectedItem.y,
          w: 2,
          h: 2,
          i: `${index++}`,
          float: false,
        }
        layout.splice(insertPosition + i, 0, newItem)
      }
    }
  } else {
    // 如果没有选中组件，在末尾添加
    for (let i = 0; i < insertCount.value; i++) {
      layout.push({
        x: (layout.length * 2) % (colNum.value || 12),
        y: Math.floor(layout.length / (colNum.value || 12)) * 2, // 按行排列
        w: 2,
        h: 2,
        i: `${index++}`,
        float: false,
      })
    }
  }
}

function removeItem(id: string) {
  const itemIndex = layout.findIndex(item => item.i === id)

  if (itemIndex > -1) {
    layout.splice(itemIndex, 1)
    // 重新排列布局
  }
}

const floatItemId = ref('0')
function updateFloatItem() {
  const item = layout.find(item => item.i == floatItemId.value)
  if (item) {
    item.float = !item.float
    if (!item.float) {
      setTimeout(() => {
        gridLayoutRef.value.dragEvent('dragend', item.i, item.x, item.y, item.w, item.h)
      }, 100)
    } else {
      setTimeout(() => {
        gridLayoutRef.value.compactLayout()
      }, 100)
    }
  }
}


</script>

<template>
  <div class="controls">
    <div class="control-group">
      <label>
        插入数量:
        <input
          v-model.number="insertCount"
          type="number"
          min="1"
          max="10"
        />
      </label>
    </div>
    <div class="control-group">
      <button type="button" :disabled="insertCount < 1" @click="addItem">
        添加 {{ insertCount }} 个组件
      </button>
      <input
        v-model.number="floatItemId"
        type="number"
        min="1"
        max="10"
      />
      <button type="button" @click="updateFloatItem">
        改浮动组件
      </button>
    </div>
    <div class="control-group">
      <input v-model="draggable" type="checkbox" /> 可拖拽
      <input v-model="resizable" type="checkbox" /> 可调整大小
    </div>
    <div class="control-group">
      <label>
        列数:
        <input
          v-model.number="colNum"
          type="number"
          min="1"
          max="24"
        />
      </label>
    </div>
  </div>

  <!-- <div class="layout-json">
    <h4>布局信息 <code>[x, y, w, h]</code>:</h4>
    <div class="columns">
      <div v-for="item in layout" :key="item.i" class="layout-item">
        <b>{{ item.i }}</b>: [{{ item.x }}, {{ item.y }}, {{ item.w }}, {{ item.h }}]
      </div>
    </div>
  </div> -->

  <div class="instructions">
    <p>💡 点击组件来选择它，然后点击"添加组件"按钮在选中组件后面插入新组件</p>
  </div>

  <GridLayout
    ref="gridLayoutRef"
    v-model:layout="layout"
    :col-num="colNum"
    :row-height="30"
    :is-draggable="draggable"
    :is-resizable="resizable"
  >
    <template #item="{ item }">
      <div
        class="grid-item-content"
        :class="{ selected: selectedItemId === item.i }"
        @click="selectItem(item.i)"
      >
        <span class="text">{{ item.i }}</span>
        <span class="remove" @click.stop="removeItem(item.i)">×</span>
      </div>
    </template>
  </GridLayout>
</template>

<style scoped>
.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  padding: 15px;
  margin-bottom: 15px;
  background-color: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.control-group {
  display: flex;
  gap: 8px;
  align-items: center;
}

.control-group label {
  display: flex;
  gap: 5px;
  align-items: center;
  font-weight: 500;
}

.control-group input[type='number'] {
  width: 60px;
  padding: 4px 8px;
  border: 1px solid #ccc;
  border-radius: 3px;
}

.control-group button {
  padding: 8px 16px;
  font-weight: 500;
  color: white;
  cursor: pointer;
  background-color: #007bff;
  border: 0;
  border-radius: 4px;
}

.control-group button:hover:not(:disabled) {
  background-color: #0056b3;
}

.control-group button:disabled {
  cursor: not-allowed;
  background-color: #6c757d;
}

.vgl-layout {
  min-height: 200px;
  background-color: #eee;
}

:deep(.vgl-item:not(.vgl-item--placeholder)) {
  cursor: pointer;
  background-color: #ccc;
  border: 1px solid black;
  transition:
    transform 0.2s ease,
    background-color 0.2s ease;
}

:deep(.vgl-item:not(.vgl-item--placeholder):hover) {
  background-color: #bbb;
  transform: scale(1.02);
}

:deep(.vgl-item--resizing) {
  opacity: 90%;
}

:deep(.vgl-item--static) {
  background-color: #cce;
}

.grid-item-content {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}

.grid-item-content.selected {
  color: white;
  background-color: #007bff !important;
  box-shadow: 0 0 10px rgba(0, 123, 255, 50%);
}

.text {
  font-size: 24px;
  font-weight: bold;
  text-align: center;
  user-select: none;
}

.layout-json {
  padding: 15px;
  margin: 15px 0;
  background-color: #f8f9fa;
  border: 1px solid #dee2e6;
  border-radius: 5px;
}

.layout-json h4 {
  margin: 0 0 10px;
  color: #495057;
}

.columns {
  columns: 150px;
  column-gap: 20px;
}

.layout-item {
  break-inside: avoid;
  padding: 5px;
  margin-bottom: 5px;
  font-size: 14px;
  background-color: white;
  border-radius: 3px;
}

.remove {
  position: absolute;
  top: 5px;
  right: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  font-size: 14px;
  font-weight: bold;
  line-height: 1;
  color: white;
  cursor: pointer;
  background-color: #dc3545;
  border: 0;
  border-radius: 50%;
}

.remove:hover {
  background-color: #c82333;
}

.instructions {
  padding: 10px;
  margin-bottom: 15px;
  background-color: #e7f3ff;
  border: 1px solid #b3d9ff;
  border-radius: 5px;
}

.instructions p {
  margin: 0;
  font-size: 14px;
  color: #06c;
}
</style>

<script setup lang="ts">
import { computed, onMounted, reactive } from 'vue'

// 嵌套布局数据
const nestedLayout1 = reactive([
  { x: 0, y: 0, w: 20, h: 10, i: 'n1-1' },
  { x: 20, y: 0, w: 20, h: 10, i: 'n1-2' },
  { x: 0, y: 10, w: 40, h: 10, i: 'n1-3' },
  { x: 0, y: 20, w: 20, h: 10, i: 'n1-4' },
  { x: 20, y: 20, w: 20, h: 10, i: 'n1-5' },
  { x: 0, y: 30, w: 40, h: 10, i: 'n1-6' },
])

const nestedLayout2 = reactive([
  { x: 0, y: 0, w: 1, h: 1, i: 'n2-1' },
  { x: 1, y: 0, w: 1, h: 1, i: 'n2-2' },
  { x: 0, y: 1, w: 1, h: 1, i: 'n2-3' },
  { x: 1, y: 1, w: 1, h: 1, i: 'n2-4' },
])

const layout = reactive([
  { x: 0, y: 0, w: 20, h: 10, i: '0', static: false },
  { x: 20, y: 0, w: 20, h: 10, i: '1', static: false },
  { x: 40, y: 0, w: 20, h: 10, i: '2', static: false },
  { x: 60, y: 0, w: 20, h: 10, i: '3', static: false },
  // { x: 8, y: 0, w: 2, h: 3, i: '4', static: false },
  // { x: 10, y: 0, w: 2, h: 3, i: '5', static: false },
  // { x: 0, y: 5, w: 2, h: 5, i: '6', static: false },
  // { x: 2, y: 5, w: 2, h: 5, i: '7', static: false },
  // { x: 4, y: 5, w: 2, h: 5, i: '8', static: false },
  // { x: 6, y: 3, w: 2, h: 4, i: '9', static: true },
  // { x: 8, y: 4, w: 2, h: 4, i: '10', static: false },
  // { x: 10, y: 4, w: 2, h: 4, i: '11', static: false },
  // { x: 0, y: 10, w: 2, h: 5, i: '12', static: false },
  // { x: 2, y: 10, w: 2, h: 5, i: '13', static: false },
  // { x: 4, y: 8, w: 2, h: 4, i: '14', static: false },
  // { x: 6, y: 8, w: 2, h: 4, i: '15', static: false },
  // { x: 8, y: 10, w: 2, h: 5, i: '16', static: false },
  // { x: 10, y: 4, w: 2, h: 2, i: '17', static: false },
  // { x: 0, y: 9, w: 2, h: 3, i: '18', static: false },
  // { x: 2, y: 6, w: 2, h: 2, i: '19', static: false },
  // 添加容器元素
  {
    x: 0,
    y: 10,
    w: 20,
    h: 10,
    i: 'container1',
    static: false,
    container: true,
    nestedLayout: nestedLayout1,
  },
])

// 动态调整容器尺寸
function adjustContainerSize(containerItem: any) {}

// 初始化时调整所有容器尺寸
onMounted(() => {
  // 延迟执行，确保 DOM 已渲染
  setTimeout(() => {
    layout.forEach(item => {
      if (item.container) {
        // adjustContainerSize(item)
      }
    })
  }, 100)
})

const gridItemRowHeight = computed(() => {
  if (layout.length === 0) return 30
  const maxH = Math.max(...layout.map(item => item.h))
  // const h = defaultGridItemHeight
  return (30 * maxH + 2 * (maxH - 1) - 2 * (maxH - 1)) / maxH
})
</script>

<template>
  <GridLayout
    v-model:layout="layout"
    :row-height="gridItemRowHeight"
    :col-num="96"
    :responsive="false"
  >
    <template #item="{ item }">
      <!-- 如果是容器且有嵌套布局，渲染嵌套的 grid-layout -->
      <GridLayout
        v-if="item.container"
        :layout="nestedLayout1"
        :row-height="10"
        :col-num="96"
        :margin="[2, 2]"
        :responsive="false"
        :vertical-compact="true"
        :is-draggable="true"
        :is-resizable="true"
        class="nested-grid-layout"
        @layout-updated="() => adjustContainerSize(item)"
      >
        <template #item="{ item: nestedItem }">
          <div class="nested-item">
            <span class="nested-item-text">{{ nestedItem.i }}</span>
          </div>
        </template>
      </GridLayout>
      <!-- 否则渲染默认内容 -->
      <span v-else class="text">{{
        `${item.i}${item.static ? '- Static' : ''}${item.container ? '- Container' : ''}`
      }}</span>
    </template>
  </GridLayout>
</template>

<style scoped>
.vgl-layout {
  background-color: #eee;
}

:deep(.vgl-item:not(.vgl-item--placeholder)) {
  background-color: #ccc;
  border: 1px solid black;
}

:deep(.vgl-item--resizing) {
  opacity: 90%;
}

:deep(.vgl-item--static) {
  background-color: #cce;
}

/* 容器元素样式 */
:deep(.vgl-item[data-i='container1']),
:deep(.vgl-item[data-i='container2']) {
  position: relative;
  background-color: #f3e5f5;
  border: 2px solid #9c27b0;
  opacity: 90%;
}

/* 容器标签 */
:deep(.vgl-item[data-i='container1']::before),
:deep(.vgl-item[data-i='container2']::before) {
  position: absolute;
  top: 2px;
  left: 2px;
  z-index: 10;
  padding: 2px 4px;
  font-size: 10px;
  font-weight: bold;
  color: white;
  content: 'Container';
  background-color: #9c27b0;
  border-radius: 2px;
}

/* 嵌套布局样式 */
:deep(.nested-grid-layout) {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(255, 255, 255, 10%);
  border-radius: 4px;
}

:deep(.nested-item) {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  font-size: 12px;
  font-weight: bold;
  color: white;
  background-color: rgba(33, 150, 243, 80%);
  border: 1px solid #2196f3;
  border-radius: 2px;
}

:deep(.nested-item-text) {
  text-align: center;
}

.text {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  margin: auto;
  font-size: 24px;
  text-align: center;
}
</style>

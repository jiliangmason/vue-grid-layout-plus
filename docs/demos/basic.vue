<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'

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
  { x: 0, y: 0, w: 20, h: 10, i: 'n2-1' },
  { x: 20, y: 0, w: 20, h: 10, i: 'n2-2' },
  { x: 0, y: 10, w: 40, h: 10, i: 'n2-3' },
  { x: 0, y: 20, w: 20, h: 10, i: 'n2-4' },
  { x: 20, y: 20, w: 20, h: 10, i: 'n2-5' },
])

const layout = reactive([
  { x: 0, y: 0, w: 20, h: 10, i: '0', static: false },
  { x: 20, y: 0, w: 20, h: 10, i: '1', static: false },
  { x: 40, y: 0, w: 20, h: 10, i: '2', static: false },
  // { x: 60, y: 0, w: 20, h: 10, i: '3', static: false },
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
const selectedItemId = ref<string | null>(null)
const colNum = ref(96)
const activeTab = ref('layout1')

// 定义 tabs 和对应的布局数据
const tabConfigs = reactive([
  {
    name: 'layout1',
    label: '布局1',
    layout: nestedLayout1,
  },
  {
    name: 'layout2',
    label: '布局2',
    layout: nestedLayout2,
  },
])

// 动态调整容器尺寸
function adjustContainerSize(containerItem: any) {}

function selectItem(id: string) {
  selectedItemId.value = selectedItemId.value === id ? null : id
}

// 生成随机两位数 ID 的函数
function generateRandomId(): string {
  const id = Math.floor(Math.random() * 90) + 10 // 生成 10-99 之间的随机数
  return id.toString()
}

function addItem() {
  const currentTab = tabConfigs.find(tab => tab.name === activeTab.value)
  if (currentTab) {
    insertNewItem(currentTab.layout)
  }
}

// 添加新的 tab
function addTab() {
  const newTabName = `layout${tabConfigs.length + 1}`
  const newLayout = reactive([
    { x: 0, y: 0, w: 20, h: 10, i: `${newTabName}-1` },
  ])
  
  tabConfigs.push({
    name: newTabName,
    label: `布局${tabConfigs.length + 1}`,
    layout: newLayout,
  })
  
  // 切换到新添加的 tab
  activeTab.value = newTabName
}

// 删除 tab
function removeTab(tabName: string) {
  if (tabConfigs.length <= 1) {
    alert('至少需要保留一个布局')
    return
  }
  
  const index = tabConfigs.findIndex(tab => tab.name === tabName)
  if (index > -1) {
    tabConfigs.splice(index, 1)
    // 如果删除的是当前激活的 tab，切换到第一个 tab
    if (activeTab.value === tabName) {
      activeTab.value = tabConfigs[0].name
    }
  }
}

function insertNewItem(layoutData: any) {
  const id = generateRandomId()
  const target = layoutData.find((item: any) => item.i === selectedItemId.value)
  let currentC = {} as any
  if (target) {
    currentC = {
      x: target.x,
      y: target.y,
      w: 20,
      h: 10,
      i: id,
    }

    const overlappingCards = []
    for (const obj of layoutData) {
      if (
        obj.x < currentC.x + currentC.w &&
        obj.x + obj.w > currentC.x &&
        obj.y < currentC.y + currentC.h &&
        obj.y + obj.h > currentC.y
      ) {
        overlappingCards.push(obj)
      }
    }

    const targetOverlappingCards = overlappingCards.filter(item => item.x > target.x + target.w)
    const maxY = targetOverlappingCards.reduce((max, item) => {
      return Math.max(max, item.y + item.h)
    }, 0)

    currentC.x = target.x
    currentC.y = maxY

    layoutData.push(currentC)
  }
}

function getPositionForNewItem(newItem: any, layoutData: any) {
  //1、确定边界
  let gridMap = [] as any
  const maxX = colNum.value
  let maxY = 0
  //2、找到Y的最大值
  let allY = layoutData.map((item: any) => item.y + item.h)
  maxY = allY.length ? Math.max.apply(null, allY) : 0

  let isFind = false,
    findx = 0,
    findy = 0
  if (maxY) {
    //3、生成整个画布的方格地图
    let i, j
    for (i = 0; i < maxX; i++) {
      gridMap[i] = []
      for (j = 0; j < maxY; j++) {
        gridMap[i][j] = 0
      }
    }
    //4、标注已被占用的方格
    let a: number, b: number, axw: number, byh: number
    layoutData.forEach(({ x, y, w, h }: { x: number, y: number, w: number, h: number }) => {
      axw = x + w
      byh = y + h
      for (a = x; a < axw; a++) {
        for (b = y; b < byh; b++) {
          gridMap[a][b] = w
        }
      }
    })
    //5、根据以上标注的位置信息寻位，w表示已被占用，0表示未被占用
    let x, y, cx, cy, xw, yh
    for (y = 0; y < maxY; y++) {
      yh = y + newItem.h
      for (x = 0; x < maxX; x++) {
        if (gridMap[x] && gridMap[x][y]) {
          x = Math.min(maxX - 1, x + gridMap[x][y])
        }
        xw = x + newItem.w
        if (!gridMap[x][y] && xw < maxX && yh < maxY) {
          //在画布内未被占用，则从这个位置开始寻位，看是否能找到足够的位置放新卡片
          let isMatch = true
          for (cy = y; cy < yh; cy++) {
            for (cx = x; cx < xw; cx++) {
              if (gridMap[cx][cy]) {
                x = cx + gridMap[cx][cy] //跳过组件的x，提升性能的关键一步
                isMatch = false //进来说明已被占用，跳过x，y位置，找下一个方格
                break
              }
            }
            //被占用则退出当前寻位循环
            if (!isMatch) {
              break
            }
          }
          //寻位结束：寻位的所有方格都没被占用的，则找到位置
          if (isMatch) {
            isFind = true
            findx = x
            findy = y
            break
          }
        }
      }
      //找到则退出整个循环
      if (isFind) {
        break
      }
    }
    //遍历完没有找到合适位置，则直接放在最后一行的开始位置x=0，y = maxY+1
    if (!isFind) {
      findx = 0
      findy = maxY + 1
    }
  }
  gridMap = []
  allY = []
  return { x: findx, y: findy }
}

const gridItemRowHeight = computed(() => {
  if (layout.length === 0) return 30
  const maxH = Math.max(...layout.map(item => item.h))
  // const h = defaultGridItemHeight
  return (30 * maxH + 2 * (maxH - 1) - 2 * (maxH - 1)) / maxH
})
</script>

<template>
  <div class="control-panel">
    <button type="button" @click="addItem">
      添加组件
    </button>
    <button type="button" @click="addTab">
      添加布局
    </button>
  </div>
  <GridLayout
    v-model:layout="layout"
    :row-height="gridItemRowHeight"
    :col-num="colNum"
    :responsive="false"
  >
    <template #item="{ item }">
      <!-- 如果是容器且有嵌套布局，渲染嵌套的 grid-layout -->
      <div v-if="item.container" class="container-wrapper">
        <el-tabs
          v-model="activeTab"
          type="card"
          class="container-tabs"
          closable
        >
          <el-tab-pane
            v-for="tabConfig in tabConfigs"
            :key="tabConfig.name"
            :label="tabConfig.label"
            :name="tabConfig.name"
            :closable="tabConfigs.length > 1"
            @close="removeTab(tabConfig.name)"
          >
            <GridLayout
              :layout="tabConfig.layout"
              :row-height="10"
              :col-num="colNum"
              :margin="[2, 2]"
              :responsive="false"
              :vertical-compact="true"
              :is-draggable="true"
              :is-resizable="true"
              class="nested-grid-layout"
              @layout-updated="() => adjustContainerSize(item)"
            >
              <template #item="{ item: nestedItem }">
                <div
                  class="grid-item-content"
                  :class="{ selected: selectedItemId === nestedItem.i }"
                  @click="selectItem(nestedItem.i)"
                >
                  <span class="text">{{ nestedItem.i }}</span>
                </div>
              </template>
            </GridLayout>
          </el-tab-pane>
        </el-tabs>
      </div>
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

/* 控制面板样式 */
.control-panel {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.control-panel button {
  padding: 8px 16px;
  font-size: 14px;
  color: white;
  cursor: pointer;
  background-color: #007bff;
  border: 0;
  border-radius: 4px;
}

.control-panel button:hover {
  background-color: #0056b3;
}

/* 容器元素样式 - 为所有包含 container="true" 的 section 设置滚动条 */

/* 容器包装器样式 */
:deep(.vgl-item[container='true'] .container-wrapper) {
  position: relative;
  width: 100%;
  height: 100%;
  overflow-y: auto;
}

/* 容器内的 tabs 样式 */
:deep(.container-tabs) {
  display: flex;
  flex-direction: column;
  height: 100%;
}

:deep(.container-tabs .el-tabs__header) {
  flex-shrink: 0;
  margin: 0;
}

:deep(.container-tabs .el-tabs__content) {
  flex: 1;
  overflow: hidden;
}

:deep(.container-tabs .el-tab-pane) {
  height: 100%;
  overflow: auto;
}

/* 嵌套布局样式 */
:deep(.nested-grid-layout) {
  position: relative;
  min-width: 100%;
  min-height: 100%;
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
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  margin: auto;
  font-size: 24px;
  text-align: center;
}
</style>

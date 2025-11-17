<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref } from 'vue'

import { createEventEmitter, throttle } from '@vexip-ui/utils'
import { compact, getFirstCollision } from '../../src/helpers/common'
import { getControlPosition } from '../../src/helpers/draggable'

// 嵌套布局数据
const nestedLayout1 = [
  { x: 0, y: 0, w: 20, h: 10, i: 'n1-1' },
  { x: 20, y: 0, w: 20, h: 10, i: 'n1-2' },
  { x: 0, y: 10, w: 40, h: 10, i: 'n1-3' },
  { x: 0, y: 20, w: 20, h: 10, i: 'n1-4' },
  { x: 20, y: 20, w: 20, h: 10, i: 'n1-5' },
  { x: 0, y: 30, w: 40, h: 10, i: 'n1-6' },
]

const nestedLayout2 = reactive([
  { x: 0, y: 0, w: 20, h: 10, i: 'n2-1' },
  { x: 20, y: 0, w: 20, h: 10, i: 'n2-2' },
  { x: 0, y: 10, w: 40, h: 10, i: 'n2-3' },
  { x: 0, y: 20, w: 20, h: 10, i: 'n2-4' },
  { x: 20, y: 20, w: 20, h: 10, i: 'n2-5' },
])

let layout = reactive([
  { x: 0, y: 0, w: 20, h: 10, i: '0', static: false },
  { x: 20, y: 0, w: 20, h: 10, i: '1', static: false },
  // { x: 40, y: 0, w: 20, h: 10, i: '2', static: false },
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
    x: 60,
    y: 0,
    w: 20,
    h: 10,
    i: 'container1',
    static: false,
    container: true,
  },
])
const selectedItemId = ref<string | null>(null)
const selectedOuterItemId = ref<string | null>(null)
const colNum = ref(96)
const activeTab = ref('layout1')
const gridLayout_sub = ref<any>()

const dragItem = { x: 0, y: 0, w: 20, h: 10, i: '' }

// 拖拽相关
const wrapper = ref<HTMLElement>()
const gridLayout = ref<any>()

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

const gridItemRowHeight = computed(() => {
  return function (layoutData: any[], baseHeight = 30, margin = 2) {
    return calculateGridRowHeight(layoutData, baseHeight, margin)
  }
})


// 动态调整容器尺寸
function adjustContainerSize(containerItem: any) {}

function selectItem(id: string) {
  selectedItemId.value = selectedItemId.value === id ? null : id
}

function selectOuterItem(id: string) {
  selectedOuterItemId.value = selectedOuterItemId.value === id ? null : id
}

// 生成随机两位数 ID 的函数
function generateRandomId(): string {
  const id = Math.floor(Math.random() * 90) + 10 // 生成 10-99 之间的随机数
  return id.toString()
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
    // 如果删除的是当前激活的 tab，智能选择下一个 tab
    if (activeTab.value === tabName) {
      // 如果删除的不是最后一个，选择下一个；否则选择前一个
      if (index < tabConfigs.length) {
        activeTab.value = tabConfigs[index].name
      } else {
        activeTab.value = tabConfigs[index - 1].name
      }
    }
  }
}

function moveComponent() {
  const currentTab = tabConfigs.find(tab => tab.name === activeTab.value)
  if (currentTab) {
    layoutMove(currentTab.layout, layout)
  }
}

function layoutMove(fromlayoutData: any, toLayoutData: any) {
  if (!selectedItemId.value) {
    alert('请先选择组件')
    return
  }
  const id = selectedItemId.value
  const target = fromlayoutData.find((item: any) => item.i === selectedItemId.value)
  const targetIdx = fromlayoutData.findIndex((item: any) => item.i === selectedItemId.value)
  const parentTarget = toLayoutData.find((item: any) => item.i === 'container1') // 写死容器组件id
  let currentC = {} as any
  if (target) {
    currentC = {
      x: parentTarget.x,
      y: parentTarget.y,
      w: target.w,
      h: target.h,
      i: id,
    }

    const overlappingCards = []
    for (const obj of toLayoutData) {
      if (
        obj.x < currentC.x + currentC.w &&
        obj.x + obj.w > currentC.x &&
        obj.y < currentC.y + currentC.h &&
        obj.y + obj.h > currentC.y
      ) {
        overlappingCards.push(obj)
      }
    }

    const targetOverlappingCards = overlappingCards.filter(item => item.x > parentTarget.x + parentTarget.w)
    const maxY = targetOverlappingCards.reduce((max, item) => {
      return Math.max(max, item.y + item.h)
    }, 0)

    currentC.x = parentTarget.x
    currentC.y = maxY

    toLayoutData.push(currentC)
    fromlayoutData.splice(targetIdx, 1)
    selectedItemId.value = null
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

// 动态计算网格行高的函数
function calculateGridRowHeight(layoutData: any[], baseHeight = 30, margin = 2) {
  if (layoutData.length === 0) return baseHeight
  
  const maxH = Math.max(...layoutData.map(item => item.h))
  
  // 防止除零错误
  if (maxH <= 1) return baseHeight
  
  // 基础高度 + 平均间距
  const averageMargin = (margin * (maxH - 1)) / maxH
  const calculatedHeight = baseHeight + averageMargin
  
  // 设置合理范围
  return Math.max(15, Math.min(60, calculatedHeight))
}

// 处理 GridItem 的拖拽事件
async function handleItemMove(id: string | number, newX: number, newY: number, evt: any) {  
  // console.log('peng-drag', newX, newY)
  // 获取当前拖拽的元素
  const item = layout.find(layoutItem => layoutItem.i === id)
  if (!item || item.container) return

  item.x = newX
  item.y = newY

  const collision = getFirstCollision(layout, item) as any
  const currentTabIndex = tabConfigs.findIndex(tab => tab.name === activeTab.value)
  const parentRect = gridLayout_sub.value[currentTabIndex].wrapper.getBoundingClientRect()

  if (collision?.container && !tabConfigs[currentTabIndex].layout.find((item: any) => item.i === 'dropId')) {
    tabConfigs[currentTabIndex].layout.push({
      x: (tabConfigs[currentTabIndex].layout.length * 20) * colNum.value,
      y: tabConfigs[currentTabIndex].layout.length + colNum.value,
      w: item.w,
      h: item.h,
      i: 'dropId',
    })
  }

  const index = tabConfigs[currentTabIndex].layout.findIndex(item => item.i === 'dropId')
  if (index > -1) {
    await nextTick()
    const item_drop = gridLayout_sub.value[currentTabIndex].getItem('dropId')
    const item_parent = gridLayout.value.getItem(item.i)
    // console.log('item_drop', gridLayout_sub.value[0], item_drop)
    if (!item_drop) return
  
    try {
      item_drop.wrapper.style.display = 'none'
    } catch (e) {}
    
    const left = evt.clientX - parentRect.left
    const top = evt.clientY - parentRect.top + gridLayout_sub.value[currentTabIndex].wrapper.scrollTop
    
    Object.assign(item_drop.state, {
      top,
      left,
    })
    const newPos = item_drop.calcXY(top, left)
    // console.log('position-collision', top, left, newPos)

    if (collision) {
      gridLayout_sub.value[currentTabIndex].dragEvent('dragstart', 'dropId', newPos.x, newPos.y, item.h, item.w)
      if (item_parent.state.isDragging) {
        gridLayout.value.dragEvent('dragend', 'dropId', newPos.x, newPos.y, item.h, item.w)
      }
      dragItem.i = id.toString()
      dragItem.x = tabConfigs[currentTabIndex].layout[index].x
      dragItem.y = tabConfigs[currentTabIndex].layout[index].y
      dragItem.w = item.w
      dragItem.h = item.h
      // await nextTick()
      // compact(tabConfigs[0].layout, false)
    } else {
      gridLayout_sub.value[currentTabIndex].dragEvent('dragend', 'dropId', newPos.x, newPos.y, item.h, item.w)
      tabConfigs[currentTabIndex].layout = tabConfigs[currentTabIndex].layout.filter(item => item.i !== 'dropId')
    }
    
  }
}

// 处理 GridItem 的拖拽结束事件
function handleItemMoved(id: string | number, newX: number, newY: number) {
  console.log('Item moved end:', id, 'to', newX, newY)
  // 这里可以添加拖拽结束后的逻辑
  const item = layout.find(layoutItem => layoutItem.i === id)
  if (!item || item.container) return

  item.x = newX
  item.y = newY

  const collision = getFirstCollision(layout, item) as any
  
  if (collision) {
    const currentTabIndex = tabConfigs.findIndex(tab => tab.name === activeTab.value)
    gridLayout_sub.value[currentTabIndex].dragEvent('dragend', 'dropId', dragItem.x, dragItem.y, dragItem.h, dragItem.w)
  } else {
    return
  }
  
  const currentTabIndex = tabConfigs.findIndex(tab => tab.name === activeTab.value)
  tabConfigs[currentTabIndex].layout = tabConfigs[currentTabIndex].layout.filter(item => item.i !== 'dropId')
  tabConfigs[currentTabIndex].layout.push({
    x: dragItem.x,
    y: dragItem.y,
    w: dragItem.w,
    h: dragItem.h,
    i: dragItem.i,
  })
  // gridLayout_sub.value[currentTabIndex].layoutUpdate()

  nextTick(() => {
    gridLayout_sub.value[currentTabIndex].dragEvent('dragend', dragItem.i, dragItem.x, dragItem.y, dragItem.h, dragItem.w)
    
    const item_drop = gridLayout_sub.value[currentTabIndex].getItem('dropId')

    const index = layout.findIndex(layoutItem => layoutItem.i === id)
    layout.splice(index, 1)
    gridLayout.value.layoutUpdate()

    if (!item_drop) return
    
    try {
      item_drop.wrapper.style.display = ''
    } catch (e) {}
  })
}

const sub_dropId = 'sub_dropId'
const dragItem1 = { x: 0, y: 0, w: 20, h: 10, i: '' }

// 处理子组件的拖拽事件
async function handleSubItemMove(id: string | number, newX: number, newY: number, evt: any) {
  const { clientX, clientY } = evt
  const offsetParent = ((evt.target as HTMLElement)?.offsetParent) || document.body
  const offsetParentRect = offsetParent.getBoundingClientRect()
  const parent = wrapper.value as any
  const parentRect = parent.getBoundingClientRect()

  // 使用基础边界检测
  const isOutside = checkIfOutsideParentContainer(
    clientX,
    clientY,
    offsetParentRect.left, 
    offsetParentRect.top, 
    offsetParentRect.left + offsetParent.clientWidth, 
    offsetParentRect.top + offsetParent.clientHeight + offsetParent.scrollTop, 
    id,
  )

  const currentTabIndex = tabConfigs.findIndex(tab => tab.name === activeTab.value)
  const target = tabConfigs[currentTabIndex].layout.find(item => item.i == id.toString())
  
  if (isOutside && !layout.find(item => item.i === sub_dropId)) {
    layout.push({
      x: (layout.length * 2) % colNum.value,
      y: layout.length + colNum.value,
      w: target!.w,
      h: target!.h,
      i: sub_dropId,
      static: false,
      container: false,
    })
  }
  
  const item_drop = gridLayout_sub.value[currentTabIndex].getItem(id.toString())
  const index = layout.findIndex(item => item.i === sub_dropId)

  await nextTick()
  if (index > -1) {
    const item = gridLayout.value.getItem(sub_dropId)

    if (!item) return

    try {
      item.wrapper.style.display = 'none'
    } catch (e) {}

    const scrollTop = parent?.scrollTop || 0
    const top = clientY - parentRect.top + scrollTop
    const left = clientX - parentRect.left

    Object.assign(item.state, {
      top,
      left,
    })
    // console.log('yuan-drag111', sub_dropId, clientY, clientX)
    const newPos = item.calcXY(top, left)
    if (isOutside) {
      gridLayout.value.dragEvent('dragstart', sub_dropId, newPos.x, newPos.y, target!.h, target!.w)
      if (item_drop.state.isDragging) {
        gridLayout_sub.value[currentTabIndex].dragEvent('dragend', sub_dropId, newPos.x, newPos.y, item.h, item.w)
      }
      dragItem1.x = layout[index].x
      dragItem1.y = layout[index].y
      dragItem1.w = target!.w
      dragItem1.h = target!.h
      dragItem1.i = id.toString()      
    } else {
      gridLayout.value.dragEvent('dragend', sub_dropId, newPos.x, newPos.y, dragItem.h, dragItem.w)
      layout = layout.filter(item => item.i !== sub_dropId)
    }
  }
}

// 检查是否超出父级容器的函数
function checkIfOutsideParentContainer(
  clientX: number, 
  clientY: number, 
  parentLeft: number, 
  parentTop: number, 
  parentRight: number, 
  parentBottom: number, 
  itemId: string | number,
) {
  const isOutsideLeft = clientX <= parentLeft
  const isOutsideRight = clientX >= parentRight
  const isOutsideTop = clientY <= parentTop
  const isOutsideBottom = clientY >= parentBottom
  
  const isOutside = isOutsideLeft || isOutsideRight || isOutsideTop || isOutsideBottom
  
  // if (isOutside) {
  //   console.log(`🚨 元素 ${itemId} 超出父级容器边界:`)
    
  //   if (isOutsideLeft) {
  //     console.log(`   ❌ 超出左边界: ${clientX} < ${parentLeft} (超出 ${parentLeft - clientX}px)`)
  //   }
  //   if (isOutsideRight) {
  //     console.log(`   ❌ 超出右边界: ${clientX} > ${parentRight} (超出 ${clientX - parentRight}px)`)
  //   }
  //   if (isOutsideTop) {
  //     console.log(`   ❌ 超出上边界: ${clientY} < ${parentTop} (超出 ${parentTop - clientY}px)`)
  //   }
  //   if (isOutsideBottom) {
  //     console.log(`   ❌ 超出下边界: ${clientY} > ${parentBottom} (超出 ${clientY - parentBottom}px)`)
  //   }    
  // } else {
  //   console.log(`✅ 元素 ${itemId} 在父级容器内: (${clientX}, ${clientY}), ${parentLeft}, ${parentRight}, ${parentTop}, ${parentBottom}`)
  // }
  
  return isOutside
}

async function handleSubItemMoved(id: string | number, newX: number, newY: number, evt: any) {
  console.log('handleSubItemMoved', id, newX, newY)
  const { clientX, clientY } = evt
  const offsetParent = ((evt.target as HTMLElement)?.offsetParent as any) || document.body
  const offsetParentRect = offsetParent.getBoundingClientRect()

  // 使用基础边界检测
  const isOutside = checkIfOutsideParentContainer(
    clientX,
    clientY,
    offsetParentRect.left, 
    offsetParentRect.top, 
    offsetParentRect.left + offsetParent.clientWidth, 
    offsetParentRect.top + offsetParent.clientHeight + offsetParent.scrollTop, 
    id,
  )
  if (isOutside) {
    gridLayout.value.dragEvent('dragend', sub_dropId, dragItem1.x, dragItem1.y, dragItem1.h, dragItem1.w)
  } else {
    return
  }
    
  layout = layout.filter(item => item.i !== sub_dropId)
  await nextTick()
  layout.push({
    x: dragItem1.x,
    y: dragItem1.y,
    w: dragItem1.w,
    h: dragItem1.h,
    i: dragItem1.i,
    static: false,
    container: false,
  })
    
  gridLayout.value.dragEvent('dragend', dragItem1.i, dragItem1.x, dragItem1.y, dragItem1.h, dragItem1.w, layout)
  
  
  const currentTabIndex = tabConfigs.findIndex(tab => tab.name === activeTab.value)
  const index = tabConfigs[currentTabIndex].layout.findIndex(layoutItem => layoutItem.i == id)
  tabConfigs[currentTabIndex].layout.splice(index, 1)
  
  const item = gridLayout.value.getItem(sub_dropId)
  if (!item) return
    
  try {
    item.wrapper.style.display = ''
  } catch (e) {}

}
</script>

<template>
  <div class="control-panel">
    <div class="button-group">
      <button type="button" @click="moveComponent">
        移出组件
      </button>
      <button type="button" @click="addTab">
        添加布局
      </button>
    </div>
  </div>
  <div ref="wrapper">
    <GridLayout
      ref="gridLayout"
      :layout="layout"
      :row-height="gridItemRowHeight(layout)"
      :col-num="colNum"
      :responsive="false"
    >
      <grid-item
        v-for="item in layout"
        :key="item.i"
        :i="item.i"
        :w="item.w"
        :h="item.h"
        :x="item.x"
        :y="item.y"
        :class="{ 'nested-grid-item': item.container }"
        @move="handleItemMove"
        @moved="handleItemMoved"
      >
        <div v-if="item.container" ref="containerWrapper" class="container-wrapper">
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
                ref="gridLayout_sub"
                :layout="tabConfig.layout"
                :row-height="20"
                :col-num="colNum"
                :margin="[2, 2]"
                :responsive="false"
                :vertical-compact="true"
                :is-draggable="true"
                :is-resizable="true"
                class="nested-grid-layout"
              >
                <grid-item
                  v-for="nestedItem in tabConfig.layout"
                  :key="nestedItem.i"
                  :i="nestedItem.i"
                  :x="nestedItem.x"
                  :y="nestedItem.y"
                  :w="nestedItem.w"
                  :h="nestedItem.h"
                >
                  <div
                    class="grid-item-content"
                    :class="{ selected: selectedItemId === nestedItem.i }"
                    @click="selectItem(nestedItem.i)"
                  >
                    <span class="text">{{ nestedItem.i }}</span>
                  </div>
                </grid-item>
              </GridLayout>
            </el-tab-pane>
          </el-tabs>
        </div>
        <!-- 否则渲染默认内容 -->
        <div
          v-else
          class="outer-item"
          @click="selectOuterItem(item.i)"
        >
          <span class="text">{{
            `${item.i}${item.static ? '- Static' : ''}${item.container ? '- Container' : ''}`
          }}</span>
        </div>
      </grid-item>
      <!-- 如果是容器且有嵌套布局，渲染嵌套的 grid-layout -->
    </GridLayout>
  </div>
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
  flex-direction: column;
  gap: 15px;
  padding: 15px;
  margin-bottom: 15px;
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 8px;
}

.button-group {
  display: flex;
  gap: 10px;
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

/* 配置区域样式 */
.config-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 10px;
  background-color: white;
  border: 1px solid #dee2e6;
  border-radius: 6px;
}

.config-section h4 {
  margin: 0 0 10px;
  font-size: 14px;
  color: #495057;
}

.config-item {
  display: flex;
  gap: 10px;
  align-items: center;
}

.config-item label {
  min-width: 120px;
  font-size: 12px;
  color: #6c757d;
}

.config-item input {
  width: 80px;
  padding: 4px 8px;
  font-size: 12px;
  border: 1px solid #ced4da;
  border-radius: 4px;
}

.config-item input:focus {
  border-color: #007bff;
  outline: none;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 25%);
}

/* 容器元素样式 - 为所有包含 container="true" 的 section 设置滚动条 */

/* 容器包装器样式 */
:deep(.nested-grid-item .container-wrapper) {
  position: relative;
  width: 100%;
  height: 100%;
  overflow-y: auto;
}

/** 非常重要否则拖拽出问题 */
:deep(.nested-grid-layout) {
  position: relative;
  min-height: 100%;
  overflow: hidden;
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

/* 外部可拖拽元素样式 */
.outer-item {
  position: relative;
  width: 100%;
  height: 100%;
  cursor: grab;
  transition: background-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;
}

.outer-item:hover {
  background-color: #e3f2fd !important;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 15%);
}

.outer-item.dragging {
  cursor: grabbing;
  opacity: 50%;
  transform: rotate(5deg);
}

.outer-item.drag-over-container {
  background-color: #c8e6c9 !important;
  border: 2px dashed #4caf50 !important;
}

/* 容器拖拽目标样式 */
.container-wrapper.drag-target {
  background-color: #fff3e0 !important;
  border: 2px dashed #ff9800 !important;
}
</style>

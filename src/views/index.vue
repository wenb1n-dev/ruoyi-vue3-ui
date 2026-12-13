<template>
  <div class="app-container dashboard">
    <div class="dashboard-header">
      <div>
        <h2>数据概览</h2>
        <p>{{ today }} · 欢迎回来，系统运行状态良好</p>
      </div>
      <div class="header-actions">
        <el-tag type="success" effect="light" round>系统正常</el-tag>
        <el-button plain icon="Refresh" @click="refreshData">刷新数据</el-button>
      </div>
    </div>

    <!-- 核心指标 -->
    <el-row :gutter="16" class="kpi-row">
      <el-col :xs="24" :sm="12" :md="6" v-for="item in kpis" :key="item.label">
        <el-card class="kpi-card" shadow="never">
          <div class="kpi-top">
            <div class="kpi-icon" :style="{ background: item.bg, color: item.color }">
              <el-icon><component :is="item.icon" /></el-icon>
            </div>
            <div>
              <div class="kpi-label">{{ item.label }}</div>
              <div class="kpi-value">
                {{ item.value }}
                <span :class="['kpi-trend', item.up ? 'trend-up' : 'trend-down']">
                  {{ item.trend }}
                </span>
              </div>
            </div>
          </div>
          <div class="kpi-foot">较昨日 {{ item.up ? '增长' : '下降' }}</div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 趋势图 + 分布图 -->
    <el-row :gutter="16" class="chart-row">
      <el-col :xs="24" :lg="16">
        <el-card class="chart-card" shadow="never">
          <template #header>
            <div class="card-title">
              <span>访问趋势</span>
              <el-tag size="small" effect="plain">近 7 天</el-tag>
            </div>
          </template>
          <div ref="visitRef" class="chart"></div>
        </el-card>
      </el-col>
      <el-col :xs="24" :lg="8">
        <el-card class="chart-card" shadow="never">
          <template #header>
            <div class="card-title"><span>访问来源</span></div>
          </template>
          <div ref="sourceRef" class="chart"></div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 资源状态 + 最近动态 -->
    <el-row :gutter="16">
      <el-col :xs="24" :lg="8">
        <el-card class="panel-card" shadow="never">
          <template #header>
            <div class="card-title"><span>系统资源</span></div>
          </template>
          <div class="resource-list">
            <div class="resource-item" v-for="item in resources" :key="item.name">
              <div class="resource-meta">
                <span>{{ item.name }}</span>
                <span class="resource-value">{{ item.value }}%</span>
              </div>
              <el-progress :percentage="item.value" :stroke-width="8" :color="item.color" :show-text="false" />
            </div>
          </div>
          <div class="panel-foot">
            <el-icon><CircleCheck /></el-icon>
            所有服务运行正常 · {{ lastUpdated }}
          </div>
        </el-card>
      </el-col>

      <el-col :xs="24" :lg="16">
        <el-card class="panel-card" shadow="never">
          <template #header>
            <div class="card-title">
              <span>最近动态</span>
              <el-button link type="primary" @click="refreshData">查看全部</el-button>
            </div>
          </template>
          <el-table :data="activities" size="small" style="width: 100%">
            <el-table-column prop="user" label="操作人" width="110" />
            <el-table-column prop="action" label="操作内容" />
            <el-table-column prop="module" label="模块" width="120" />
            <el-table-column prop="time" label="时间" width="170" />
            <el-table-column label="状态" width="90">
              <template #default="scope">
                <el-tag :type="scope.row.status === '成功' ? 'success' : 'warning'" size="small" effect="light" round>
                  {{ scope.row.status }}
                </el-tag>
              </template>
            </el-table-column>
          </el-table>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup name="Index">
import * as echarts from 'echarts'
import { User, Document, DataAnalysis, CircleCheck } from '@element-plus/icons-vue'

const today = new Date().toLocaleDateString('zh-CN', {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
  weekday: 'long'
})

const lastUpdated = ref(new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' }))

const kpis = [
  { label: '今日访问', value: '12,846', trend: '+8.2%', up: true, icon: DataAnalysis, bg: '#eaf1ff', color: '#2f6fed' },
  { label: '新增用户', value: '328', trend: '+12.5%', up: true, icon: User, bg: '#e8f7ee', color: '#1a7f37' },
  { label: '业务数据', value: '9,642', trend: '+3.6%', up: true, icon: Document, bg: '#fff5e5', color: '#a86a12' },
  { label: '异常告警', value: '3', trend: '-2.1%', up: false, icon: CircleCheck, bg: '#ffecea', color: '#c92a2a' }
]

const resources = [
  { name: 'CPU 使用率', value: 32, color: '#2f6fed' },
  { name: '内存占用', value: 58, color: '#34b37e' },
  { name: '磁盘空间', value: 71, color: '#ff9500' }
]

const activities = [
  { user: 'admin', action: '登录系统', module: '系统管理', time: '2026-12-13 13:42', status: '成功' },
  { user: 'ly', action: '新增用户「test」', module: '用户管理', time: '2026-12-13 11:08', status: '成功' },
  { user: 'admin', action: '修改角色权限', module: '角色管理', time: '2026-12-13 09:35', status: '成功' },
  { user: 'system', action: '定时任务执行', module: '系统监控', time: '2026-12-13 08:00', status: '成功' },
  { user: 'ly', action: '导出数据失败', module: '系统工具', time: '2026-12-12 17:22', status: '失败' }
]

const visitRef = ref(null)
const sourceRef = ref(null)
let visitChart = null
let sourceChart = null
let resizeObserver = null

function renderCharts() {
  if (!visitRef.value || !sourceRef.value) return

  visitChart = echarts.init(visitRef.value)
  visitChart.setOption({
    grid: { left: 8, right: 16, top: 30, bottom: 4, containLabel: true },
    tooltip: { trigger: 'axis', backgroundColor: '#ffffff', borderColor: '#e6eaf1', textStyle: { color: '#303444' } },
    legend: { right: 10, top: 0, icon: 'circle', itemWidth: 8, itemHeight: 8, textStyle: { color: '#8a90a0', fontSize: 12 } },
    xAxis: {
      type: 'category',
      boundaryGap: false,
      data: ['周一', '周二', '周三', '周四', '周五', '周六', '周日'],
      axisLine: { lineStyle: { color: '#e6eaf1' } },
      axisTick: { show: false },
      axisLabel: { color: '#8a90a0' }
    },
    yAxis: {
      type: 'value',
      splitLine: { lineStyle: { color: '#f0f2f6' } },
      axisLabel: { color: '#8a90a0' }
    },
    series: [
      {
        name: '访问量',
        type: 'line',
        smooth: true,
        showSymbol: false,
        data: [1200, 1800, 1500, 2400, 2100, 2900, 2600],
        lineStyle: { width: 3, color: '#2f6fed' },
        areaStyle: { color: 'rgba(47,111,237,0.13)' }
      },
      {
        name: '新增用户',
        type: 'line',
        smooth: true,
        showSymbol: false,
        data: [80, 120, 95, 160, 140, 210, 180],
        lineStyle: { width: 2, color: '#34b37e' },
        areaStyle: { color: 'rgba(52,179,126,0.08)' }
      }
    ]
  })

  sourceChart = echarts.init(sourceRef.value)
  sourceChart.setOption({
    tooltip: { trigger: 'item', backgroundColor: '#ffffff', borderColor: '#e6eaf1', textStyle: { color: '#303444' } },
    title: {
      text: '12,846',
      subtext: '总访问量',
      left: 'center',
      top: '38%',
      textStyle: { color: '#252a38', fontSize: 22, fontWeight: 600 },
      subtextStyle: { color: '#8a90a0', fontSize: 12 }
    },
    series: [
      {
        type: 'pie',
        radius: ['62%', '82%'],
        center: ['50%', '52%'],
        avoidLabelOverlap: false,
        label: { show: false },
        labelLine: { show: false },
        itemStyle: { borderColor: '#fff', borderWidth: 3, borderRadius: 6 },
        data: [
          { value: 5840, name: '直接访问', itemStyle: { color: '#2f6fed' } },
          { value: 3210, name: '搜索引擎', itemStyle: { color: '#34b37e' } },
          { value: 2050, name: '外部链接', itemStyle: { color: '#ff9500' } },
          { value: 1746, name: '其他', itemStyle: { color: '#c8cdd8' } }
        ]
      }
    ]
  })

  resizeObserver = new ResizeObserver(() => {
    visitChart?.resize()
    sourceChart?.resize()
  })
  resizeObserver.observe(visitRef.value)
  resizeObserver.observe(sourceRef.value)
}

function refreshData() {
  lastUpdated.value = new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' })
  visitChart?.dispose()
  sourceChart?.dispose()
  renderCharts()
}

onMounted(() => {
  nextTick(renderCharts)
})

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
  visitChart?.dispose()
  sourceChart?.dispose()
})
</script>

<style scoped lang="scss">
.dashboard {
  padding-bottom: 32px;
}

.dashboard-header {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-bottom: 18px;

  h2 {
    margin: 0 0 6px;
    color: #2b3040;
    font-size: 21px;
    font-weight: 650;
  }

  p {
    margin: 0;
    color: #8a90a0;
    font-size: 13px;
  }
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.kpi-row {
  margin-bottom: 16px;
}

.kpi-card {
  border-radius: 14px !important;
}

.kpi-top {
  display: flex;
  align-items: center;
  gap: 14px;
}

.kpi-icon {
  display: flex;
  width: 44px;
  height: 44px;
  flex: 0 0 44px;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  font-size: 20px;
}

.kpi-label {
  color: #8a90a0;
  font-size: 13px;
}

.kpi-value {
  margin-top: 4px;
  color: #252a38;
  font-size: 23px;
  font-weight: 650;
  line-height: 1.2;
}

.kpi-trend {
  margin-left: 6px;
  font-size: 12px;
  font-weight: 500;
}

.trend-up {
  color: #1a7f37;
}

.trend-down {
  color: #c92a2a;
}

.kpi-foot {
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid #f0f2f6;
  color: #a0a5b2;
  font-size: 12px;
}

.chart-row {
  margin-bottom: 16px;
}

.chart-card,
.panel-card {
  border-radius: 14px !important;
}

.card-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-weight: 600;
}

.chart {
  width: 100%;
  height: 280px;
}

.resource-list {
  padding: 4px 0 8px;
}

.resource-item {
  margin-bottom: 20px;
}

.resource-meta {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  color: #646a79;
  font-size: 13px;
}

.resource-value {
  font-weight: 600;
  color: #3b4050;
}

.panel-foot {
  display: flex;
  align-items: center;
  gap: 6px;
  padding-top: 12px;
  border-top: 1px solid #f0f2f6;
  color: #9aa0ad;
  font-size: 12px;
}
</style>

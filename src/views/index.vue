<template>
  <div class="app-container dashboard" v-loading="loading">
    <div class="dashboard-header">
      <div>
        <h2>数据概览</h2>
        <p>{{ today }} · 数据实时取自系统后端</p>
      </div>
      <div class="header-actions">
        <el-tag type="success" effect="light" round>{{ systemStatus }}</el-tag>
        <el-button plain icon="Refresh" :loading="loading" @click="loadDashboard">刷新数据</el-button>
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
              <div class="kpi-value">{{ item.value }}</div>
            </div>
          </div>
          <div class="kpi-foot">{{ item.meta }}</div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 趋势图 + 分布图 -->
    <el-row :gutter="16" class="chart-row">
      <el-col :xs="24" :lg="16">
        <el-card class="chart-card" shadow="never">
          <template #header>
            <div class="card-title">
              <span>登录趋势</span>
              <el-tag size="small" effect="plain">近 7 天</el-tag>
            </div>
          </template>
          <div ref="visitRef" class="chart"></div>
        </el-card>
      </el-col>
      <el-col :xs="24" :lg="8">
        <el-card class="chart-card" shadow="never">
          <template #header>
            <div class="card-title"><span>登录浏览器分布</span></div>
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
            {{ serverSummary }}
          </div>
        </el-card>
      </el-col>

      <el-col :xs="24" :lg="16">
        <el-card class="panel-card" shadow="never">
          <template #header>
            <div class="card-title"><span>最近操作</span></div>
          </template>
          <el-table :data="activities" size="small" style="width: 100%" v-loading="loading">
            <el-table-column prop="user" label="操作人" width="110" />
            <el-table-column prop="action" label="操作内容" />
            <el-table-column prop="module" label="请求方式" width="105" />
            <el-table-column prop="time" label="时间" width="170" />
            <el-table-column label="状态" width="90">
              <template #default="scope">
                <el-tag :type="scope.row.status === '成功' ? 'success' : 'danger'" size="small" effect="light" round>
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
import { ElMessage } from 'element-plus'
import { User, Document, DataAnalysis, CircleCheck } from '@element-plus/icons-vue'
import { listUser } from '@/api/system/user'
import { listRole } from '@/api/system/role'
import { list as listOnline } from '@/api/monitor/online'
import { list as listLogininfor } from '@/api/monitor/logininfor'
import { list as listOperlog } from '@/api/monitor/operlog'
import { getServer } from '@/api/monitor/server'
import { parseTime } from '@/utils/ruoyi'

const today = new Date().toLocaleDateString('zh-CN', {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
  weekday: 'long'
})

const loading = ref(false)
const systemStatus = ref('检测中')
const lastUpdated = ref('')

const stats = reactive({
  users: 0,
  roles: 0,
  online: 0,
  todayLogin: 0,
  todaySuccess: 0,
  todayFail: 0
})

const serverInfo = ref({})
const activities = ref([])
const trendData = ref({ days: [], success: [], fail: [] })
const browserData = ref([])

const kpis = computed(() => [
  { label: '用户总数', value: stats.users, meta: '系统注册用户', icon: User, bg: '#eaf1ff', color: '#2f6fed' },
  { label: '角色总数', value: stats.roles, meta: '已配置角色', icon: Document, bg: '#e8f7ee', color: '#1a7f37' },
  { label: '在线用户', value: stats.online, meta: '当前在线会话', icon: CircleCheck, bg: '#fff5e5', color: '#a86a12' },
  {
    label: '今日登录',
    value: stats.todayLogin,
    meta: `成功 ${stats.todaySuccess} · 失败 ${stats.todayFail}`,
    icon: DataAnalysis,
    bg: '#f1f3f8',
    color: '#6366f1'
  }
])

const resources = computed(() => {
  const data = serverInfo.value
  if (!data || !data.cpu) return []
  const disk = (data.sysFiles || []).find(item => item.dirName === '/') || (data.sysFiles || [])[0]
  return [
    { name: 'CPU 使用率', value: Math.round(Number(data.cpu.used) || 0), color: '#2f6fed' },
    { name: '物理内存', value: Math.round(Number(data.mem?.usage) || 0), color: '#34b37e' },
    { name: 'JVM 内存', value: Math.round(Number(data.jvm?.usage) || 0), color: '#8b5cf6' },
    { name: '系统磁盘', value: Math.round(Number(disk?.usage) || 0), color: '#ff9500' }
  ]
})

const serverSummary = computed(() => {
  const data = serverInfo.value
  if (!data || !data.sys) return '服务状态检测中'
  return `${data.sys.osName || '未知系统'} · ${data.cpu?.cpuNum || 0} 核 CPU · 运行 ${data.jvm?.runTime || '-'}`
})

function formatDay(date) {
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  return `${y}-${m}-${d}`
}

async function safeCall(fn, fallback) {
  try {
    return await fn()
  } catch (e) {
    return fallback
  }
}

function buildTrend(rows) {
  const days = []
  const now = new Date()
  for (let i = 6; i >= 0; i--) {
    const date = new Date(now)
    date.setDate(date.getDate() - i)
    days.push(formatDay(date))
  }

  const success = days.map(() => 0)
  const fail = days.map(() => 0)
  rows.forEach(row => {
    const day = parseTime(row.loginTime, '{y}-{m}-{d}')
    const index = days.indexOf(day)
    if (index === -1) return
    if (String(row.status) === '0') success[index] += 1
    else fail[index] += 1
  })
  trendData.value = { days, success, fail }
}

function buildBrowserDistribution(rows) {
  const counter = {}
  rows.forEach(row => {
    const name = String(row.browser || '其他').split(' ')[0] || '其他'
    counter[name] = (counter[name] || 0) + 1
  })
  const colors = ['#2f6fed', '#34b37e', '#ff9500', '#8b5cf6', '#c8cdd8']
  const entries = Object.entries(counter).sort((a, b) => b[1] - a[1])
  const top = entries.slice(0, 4)
  const rest = entries.slice(4).reduce((sum, item) => sum + item[1], 0)
  if (rest > 0) top.push(['其他', rest])
  browserData.value = top.map(([name, value], index) => ({
    name,
    value,
    itemStyle: { color: colors[index % colors.length] }
  }))
}

const visitRef = ref(null)
const sourceRef = ref(null)
let visitChart = null
let sourceChart = null
let resizeObserver = null

function initCharts() {
  if (!visitRef.value || !sourceRef.value) return
  visitChart = echarts.init(visitRef.value)
  sourceChart = echarts.init(sourceRef.value)
  resizeObserver = new ResizeObserver(() => {
    visitChart?.resize()
    sourceChart?.resize()
  })
  resizeObserver.observe(visitRef.value)
  resizeObserver.observe(sourceRef.value)
  updateCharts()
}

function updateCharts() {
  if (!visitChart || !sourceChart) return

  visitChart.setOption({
    grid: { left: 8, right: 16, top: 30, bottom: 4, containLabel: true },
    tooltip: { trigger: 'axis', backgroundColor: '#ffffff', borderColor: '#e6eaf1', textStyle: { color: '#303444' } },
    legend: { right: 10, top: 0, icon: 'circle', itemWidth: 8, itemHeight: 8, textStyle: { color: '#8a90a0', fontSize: 12 } },
    xAxis: {
      type: 'category',
      boundaryGap: false,
      data: trendData.value.days,
      axisLine: { lineStyle: { color: '#e6eaf1' } },
      axisTick: { show: false },
      axisLabel: { color: '#8a90a0', fontSize: 11 }
    },
    yAxis: {
      type: 'value',
      minInterval: 1,
      splitLine: { lineStyle: { color: '#f0f2f6' } },
      axisLabel: { color: '#8a90a0' }
    },
    series: [
      {
        name: '登录成功',
        type: 'line',
        smooth: true,
        showSymbol: false,
        data: trendData.value.success,
        lineStyle: { width: 3, color: '#2f6fed' },
        areaStyle: { color: 'rgba(47,111,237,0.13)' }
      },
      {
        name: '登录失败',
        type: 'line',
        smooth: true,
        showSymbol: false,
        data: trendData.value.fail,
        lineStyle: { width: 2, color: '#c92a2a' },
        areaStyle: { color: 'rgba(201,42,42,0.06)' }
      }
    ]
  }, true)

  const total = browserData.value.reduce((sum, item) => sum + item.value, 0)
  sourceChart.setOption({
    tooltip: { trigger: 'item', backgroundColor: '#ffffff', borderColor: '#e6eaf1', textStyle: { color: '#303444' } },
    title: {
      text: String(total),
      subtext: '登录次数',
      left: 'center',
      top: '38%',
      textStyle: { color: '#252a38', fontSize: 22, fontWeight: 600 },
      subtextStyle: { color: '#8a90a0', fontSize: 12 }
    },
    legend: {
      bottom: 0,
      icon: 'circle',
      itemWidth: 8,
      itemHeight: 8,
      textStyle: { color: '#8a90a0', fontSize: 11 }
    },
    series: [
      {
        type: 'pie',
        radius: ['55%', '75%'],
        center: ['50%', '46%'],
        avoidLabelOverlap: false,
        label: { show: false },
        labelLine: { show: false },
        itemStyle: { borderColor: '#fff', borderWidth: 3, borderRadius: 6 },
        data: browserData.value
      }
    ]
  }, true)
}

async function loadDashboard() {
  loading.value = true
  try {
    const [userRes, roleRes, onlineRes, loginRes, operRes, serverRes] = await Promise.all([
      safeCall(() => listUser({ pageNum: 1, pageSize: 1 }), { total: 0 }),
      safeCall(() => listRole({ pageNum: 1, pageSize: 1 }), { total: 0 }),
      safeCall(() => listOnline({ pageNum: 1, pageSize: 1 }), { total: 0 }),
      safeCall(() => listLogininfor({ pageNum: 1, pageSize: 1000 }), { rows: [], total: 0 }),
      safeCall(() => listOperlog({ pageNum: 1, pageSize: 6 }), { rows: [] }),
      safeCall(() => getServer(), {})
    ])

    const loginRows = loginRes.rows || []
    const todayKey = formatDay(new Date())
    const todayRows = loginRows.filter(row => parseTime(row.loginTime, '{y}-{m}-{d}') === todayKey)

    stats.users = userRes.total || 0
    stats.roles = roleRes.total || 0
    stats.online = onlineRes.total || 0
    stats.todayLogin = todayRows.length
    stats.todaySuccess = todayRows.filter(row => String(row.status) === '0').length
    stats.todayFail = todayRows.filter(row => String(row.status) !== '0').length

    serverInfo.value = serverRes.data || {}
    systemStatus.value = serverRes.code === 200 ? '系统正常' : '检测中'

    activities.value = (operRes.rows || []).map(row => ({
      user: row.operName || '-',
      action: row.title || row.operUrl || '-',
      module: row.requestMethod || '-',
      time: parseTime(row.operTime),
      status: Number(row.status) === 0 ? '成功' : '失败'
    }))

    buildTrend(loginRows)
    buildBrowserDistribution(loginRows)
    updateCharts()
    lastUpdated.value = new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' })
  } catch (e) {
    ElMessage.error('数据加载失败，请稍后重试')
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  nextTick(() => {
    initCharts()
    loadDashboard()
  })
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

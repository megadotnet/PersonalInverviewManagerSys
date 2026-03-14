<script setup>
import { computed, onMounted, ref, watch } from 'vue'

const storageKey = 'interview-records-v1'
const resultOptions = [
  { value: 'pending', label: '待定' },
  { value: 'pass', label: '通过' },
  { value: 'fail', label: '未通过' }
]
const typeOptions = [
  { value: 'phone', label: '电话面试' },
  { value: 'video', label: '视频面试' },
  { value: 'onsite', label: '现场面试' },
  { value: 'hr', label: 'HR沟通' }
]
const roundOptions = ['初筛', '一面', '二面', '三面', '终面', '加面']

const emptyForm = () => ({
  company: '',
  position: '',
  date: '',
  round: '初筛',
  interviewer: '',
  type: 'video',
  result: 'pending',
  score: 3,
  notes: '',
  tagsText: ''
})

const records = ref([])
const form = ref(emptyForm())
const filters = ref({
  query: '',
  result: 'all',
  type: 'all',
  dateFrom: '',
  dateTo: ''
})
const isEditing = ref(false)
const editingId = ref(null)
const errors = ref({})

const createId = () => {
  if (typeof crypto !== 'undefined' && crypto.randomUUID) {
    return crypto.randomUUID()
  }
  return `${Date.now()}-${Math.random().toString(16).slice(2)}`
}

const normalizeTags = (text) =>
  text
    .split(',')
    .map((item) => item.trim())
    .filter(Boolean)
    .filter((value, index, arr) => arr.indexOf(value) === index)

const loadRecords = () => {
  const raw = localStorage.getItem(storageKey)
  if (raw) {
    try {
      records.value = JSON.parse(raw)
      return
    } catch (error) {
      records.value = []
    }
  }
  records.value = [
    {
      id: createId(),
      company: '星火科技',
      position: '前端工程师',
      date: new Date().toISOString().slice(0, 10),
      round: '一面',
      interviewer: '张敏',
      type: 'video',
      result: 'pending',
      score: 4,
      notes: '重点问了 Vue 组合式 API 和项目协作流程。',
      tags: ['Vue', '协作'],
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    },
    {
      id: createId(),
      company: '青岚数智',
      position: '全栈开发',
      date: new Date(Date.now() - 86400000 * 2).toISOString().slice(0, 10),
      round: '二面',
      interviewer: '刘洋',
      type: 'onsite',
      result: 'pass',
      score: 5,
      notes: '项目深挖，系统设计题表现不错。',
      tags: ['系统设计', '项目'],
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    }
  ]
}

const persistRecords = () => {
  localStorage.setItem(storageKey, JSON.stringify(records.value))
}

onMounted(loadRecords)
watch(records, persistRecords, { deep: true })

const filteredRecords = computed(() => {
  const query = filters.value.query.trim().toLowerCase()
  const start = filters.value.dateFrom ? new Date(filters.value.dateFrom) : null
  const end = filters.value.dateTo ? new Date(filters.value.dateTo) : null
  return records.value
    .filter((record) => {
      if (filters.value.result !== 'all' && record.result !== filters.value.result) {
        return false
      }
      if (filters.value.type !== 'all' && record.type !== filters.value.type) {
        return false
      }
      const recordDate = new Date(record.date)
      if (start && recordDate < start) {
        return false
      }
      if (end && recordDate > end) {
        return false
      }
      if (!query) {
        return true
      }
      const haystack = [
        record.company,
        record.position,
        record.round,
        record.interviewer,
        record.notes,
        record.tags?.join(' ')
      ]
        .filter(Boolean)
        .join(' ')
        .toLowerCase()
      return haystack.includes(query)
    })
    .sort((a, b) => new Date(b.date) - new Date(a.date))
})

const stats = computed(() => {
  const total = records.value.length
  const pending = records.value.filter((item) => item.result === 'pending').length
  const pass = records.value.filter((item) => item.result === 'pass').length
  const fail = records.value.filter((item) => item.result === 'fail').length
  const next = records.value
    .filter((item) => item.result === 'pending')
    .sort((a, b) => new Date(a.date) - new Date(b.date))[0]
  return { total, pending, pass, fail, next }
})

const resetForm = () => {
  form.value = emptyForm()
  isEditing.value = false
  editingId.value = null
  errors.value = {}
}

const validateForm = () => {
  const nextErrors = {}
  if (!form.value.company.trim()) nextErrors.company = '请输入公司名称'
  if (!form.value.position.trim()) nextErrors.position = '请输入岗位名称'
  if (!form.value.date) nextErrors.date = '请选择日期'
  errors.value = nextErrors
  return Object.keys(nextErrors).length === 0
}

const submitForm = () => {
  if (!validateForm()) return
  const payload = {
    id: editingId.value || createId(),
    company: form.value.company.trim(),
    position: form.value.position.trim(),
    date: form.value.date,
    round: form.value.round,
    interviewer: form.value.interviewer.trim(),
    type: form.value.type,
    result: form.value.result,
    score: Number(form.value.score),
    notes: form.value.notes.trim(),
    tags: normalizeTags(form.value.tagsText),
    createdAt: isEditing.value ? records.value.find((item) => item.id === editingId.value)?.createdAt : new Date().toISOString(),
    updatedAt: new Date().toISOString()
  }

  if (isEditing.value) {
    const index = records.value.findIndex((item) => item.id === editingId.value)
    if (index !== -1) records.value[index] = payload
  } else {
    records.value.unshift(payload)
  }
  resetForm()
}

const startEdit = (record) => {
  isEditing.value = true
  editingId.value = record.id
  form.value = {
    company: record.company,
    position: record.position,
    date: record.date,
    round: record.round,
    interviewer: record.interviewer,
    type: record.type,
    result: record.result,
    score: record.score,
    notes: record.notes,
    tagsText: record.tags?.join(', ') || ''
  }
  errors.value = {}
}

const removeRecord = (record) => {
  if (!window.confirm(`确定删除 ${record.company} 的面试记录吗？`)) return
  records.value = records.value.filter((item) => item.id !== record.id)
}
</script>

<template>
  <div class="app-shell">
    <header class="app-header">
      <div>
        <p class="eyebrow">面试记录管理系统</p>
        <h1>集中管理每一次面试</h1>
        <p class="subtitle">从邀约到反馈，清晰掌控进度与复盘要点。</p>
      </div>
      <div class="header-actions">
        <div class="stat-card">
          <span>总记录</span>
          <strong>{{ stats.total }}</strong>
        </div>
        <div class="stat-card">
          <span>待定</span>
          <strong>{{ stats.pending }}</strong>
        </div>
        <div class="stat-card">
          <span>通过</span>
          <strong>{{ stats.pass }}</strong>
        </div>
        <div class="stat-card">
          <span>未通过</span>
          <strong>{{ stats.fail }}</strong>
        </div>
      </div>
    </header>

    <main class="content-grid">
      <section class="panel form-panel">
        <div class="panel-header">
          <h2>{{ isEditing ? '编辑记录' : '新增面试记录' }}</h2>
          <button v-if="isEditing" class="ghost" type="button" @click="resetForm">取消编辑</button>
        </div>
        <form class="form-grid" @submit.prevent="submitForm">
          <div class="field">
            <label>公司名称</label>
            <input v-model="form.company" type="text" placeholder="例如：星火科技" />
            <span v-if="errors.company" class="error">{{ errors.company }}</span>
          </div>
          <div class="field">
            <label>岗位名称</label>
            <input v-model="form.position" type="text" placeholder="例如：前端工程师" />
            <span v-if="errors.position" class="error">{{ errors.position }}</span>
          </div>
          <div class="field">
            <label>面试日期</label>
            <input v-model="form.date" type="date" />
            <span v-if="errors.date" class="error">{{ errors.date }}</span>
          </div>
          <div class="field">
            <label>面试轮次</label>
            <select v-model="form.round">
              <option v-for="round in roundOptions" :key="round" :value="round">{{ round }}</option>
            </select>
          </div>
          <div class="field">
            <label>面试方式</label>
            <select v-model="form.type">
              <option v-for="option in typeOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </div>
          <div class="field">
            <label>结果状态</label>
            <select v-model="form.result">
              <option v-for="option in resultOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </div>
          <div class="field">
            <label>面试官</label>
            <input v-model="form.interviewer" type="text" placeholder="可选" />
          </div>
          <div class="field">
            <label>满意度（1-5）</label>
            <input v-model="form.score" type="range" min="1" max="5" step="1" />
            <div class="range-value">{{ form.score }}</div>
          </div>
          <div class="field full">
            <label>标签（逗号分隔）</label>
            <input v-model="form.tagsText" type="text" placeholder="技术栈、题型、复盘关键词" />
          </div>
          <div class="field full">
            <label>复盘笔记</label>
            <textarea v-model="form.notes" rows="3" placeholder="记录问题与改进点"></textarea>
          </div>
          <div class="form-actions full">
            <button class="primary" type="submit">{{ isEditing ? '保存修改' : '添加记录' }}</button>
            <button class="ghost" type="button" @click="resetForm">清空</button>
          </div>
        </form>
      </section>

      <section class="panel list-panel">
        <div class="panel-header">
          <h2>记录概览</h2>
          <div class="filters">
            <input v-model="filters.query" type="search" placeholder="搜索公司、岗位、标签" />
            <select v-model="filters.result">
              <option value="all">全部状态</option>
              <option v-for="option in resultOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
            <select v-model="filters.type">
              <option value="all">全部方式</option>
              <option v-for="option in typeOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
            <input v-model="filters.dateFrom" type="date" />
            <input v-model="filters.dateTo" type="date" />
          </div>
        </div>

        <div v-if="stats.next" class="next-card">
          <div>
            <span class="tag accent">最近待面试</span>
            <h3>{{ stats.next.company }} · {{ stats.next.position }}</h3>
            <p>{{ stats.next.date }} / {{ stats.next.round }} / {{ stats.next.interviewer || '未填写面试官' }}</p>
          </div>
          <button class="ghost" type="button" @click="startEdit(stats.next)">快速编辑</button>
        </div>

        <div v-if="filteredRecords.length === 0" class="empty-state">
          <h3>暂无匹配记录</h3>
          <p>调整筛选条件或新增一条面试记录。</p>
        </div>

        <div v-else class="record-list">
          <article v-for="record in filteredRecords" :key="record.id" class="record-card">
            <div class="record-main">
              <div>
                <h3>{{ record.company }}</h3>
                <p class="muted">{{ record.position }} · {{ record.round }}</p>
              </div>
              <div class="status-badge" :data-result="record.result">
                {{ resultOptions.find((option) => option.value === record.result)?.label }}
              </div>
            </div>
            <div class="record-meta">
              <span>{{ record.date }}</span>
              <span>{{ typeOptions.find((option) => option.value === record.type)?.label }}</span>
              <span>{{ record.interviewer || '未填写面试官' }}</span>
              <span>评分 {{ record.score }}</span>
            </div>
            <p v-if="record.notes" class="notes">{{ record.notes }}</p>
            <div v-if="record.tags?.length" class="tag-list">
              <span v-for="tag in record.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
            <div class="card-actions">
              <button class="ghost" type="button" @click="startEdit(record)">编辑</button>
              <button class="danger" type="button" @click="removeRecord(record)">删除</button>
            </div>
          </article>
        </div>
      </section>
    </main>
  </div>
</template>

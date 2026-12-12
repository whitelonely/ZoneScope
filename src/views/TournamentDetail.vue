<template>
  <div v-loading="loading">
    <div class="back-row">
      <el-button link @click="$emit('back')">← 返回赛事列表</el-button>
    </div>

    <div v-if="tournament" class="hero zs-card">
      <img
        v-if="tournament.image_url"
        class="hero-img"
        :src="tournament.image_url"
        :alt="tournament.name"
        @error="$event.target.style.display = 'none'"
      />
      <div class="hero-body">
        <div class="hero-title">
          <h2>{{ shortName(tournament.name) }}</h2>
          <el-tag :type="STATUS_TYPE[tournament.status] || 'info'" effect="light">
            {{ STATUS_TEXT[tournament.status] || tournament.status }}
          </el-tag>
        </div>
        <p v-if="tournament.name !== shortName(tournament.name)" class="hero-full">
          {{ tournament.name }}
        </p>
        <div class="hero-meta">
          <span class="chip">
            <svg class="chip-icon" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"><circle cx="8" cy="8" r="6.2" /><ellipse cx="8" cy="8" rx="2.6" ry="6.2" /><line x1="1.8" y1="8" x2="14.2" y2="8" /></svg>{{ cnRegion(tournament.region) }}
          </span>
          <span class="chip">
            <svg class="chip-icon" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"><circle cx="8" cy="8" r="6.2" /><path d="M9.9 5.9c-.4-.5-1.1-.8-1.9-.8-1.1 0-1.9.6-1.9 1.5s.8 1.3 1.9 1.5c1.1.2 1.9.6 1.9 1.5s-.8 1.5-1.9 1.5c-.8 0-1.5-.3-1.9-.8" /><line x1="8" y1="4" x2="8" y2="5" /><line x1="8" y1="11" x2="8" y2="12" /></svg>{{ cnPrize(tournament.prize).main }}<em
              v-if="cnPrize(tournament.prize).sub"
              class="chip-sub"
            >{{ cnPrize(tournament.prize).sub }}</em>
          </span>
          <span class="chip">
            <svg class="chip-icon" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"><path d="M8 14s4.7-4.2 4.7-7.6a4.7 4.7 0 10-9.4 0C3.3 9.8 8 14 8 14z" /><circle cx="8" cy="6.4" r="1.7" /></svg>{{ cnLocation(tournament.location) }}
          </span>
          <span class="chip">
            <svg class="chip-icon" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"><rect x="2.3" y="3.5" width="11.4" height="10.2" rx="1.6" /><line x1="2.3" y1="6.7" x2="13.7" y2="6.7" /><line x1="5.5" y1="2" x2="5.5" y2="4.3" /><line x1="10.5" y1="2" x2="10.5" y2="4.3" /></svg>{{ formatDate(tournament.started_at) }} ~ {{ formatDate(tournament.ended_at) }}
          </span>
        </div>
      </div>
    </div>

    <div v-if="groups.length" class="stage-wrap">
      <el-tabs v-model="activeGroup" @tab-change="onGroupChange">
        <el-tab-pane
          v-for="group in groups"
          :key="group.id"
          :label="cnStage(group.name, tournament?.name)"
          :name="String(group.id)"
        >
          <div class="stage-inner">
            <div v-if="group.stages.length > 1" class="stage-switch">
              <button
                v-if="isPgcSurvival(group)"
                type="button"
                class="stage-chip stage-chip--bold"
                :class="{ active: activeStage === ADVANCED_STAGE }"
                @click="selectAdvanced"
              >
                已晋级队伍
              </button>
              <button
                v-if="allowTotal(group)"
                type="button"
                class="stage-chip stage-chip--total"
                :class="{ active: activeStage === TOTAL_STAGE }"
                @click="selectTotal"
              >
                {{ totalLabel(group) }}
              </button>
              <button
                v-for="s in group.stages"
                :key="s.id"
                type="button"
                class="stage-chip"
                :class="{ active: String(s.id) === activeStage }"
                @click="selectStage(s.id)"
              >
                {{ cnStage(s.name, tournament?.name) }}
              </button>
            </div>

            <div v-loading="stageLoading">
              <template v-if="stageData">
                <div
                  v-if="
                    (showWinnerHint || isAdvancedView) &&
                    stageData.advanced &&
                    stageData.advanced.length
                  "
                  class="zs-section"
                >
                  <h3 class="zs-section-title">已晋级</h3>
                  <div class="zs-card table-wrap">
                    <StandingTable
                      :rows="stageData.advanced"
                      :rank-width="128"
                      :show-wwcd="!isAdvancedView"
                    />
                  </div>
                </div>

                <div v-if="stageData.direct && stageData.direct.length" class="zs-section">
                  <h3 class="zs-section-title">直进队伍</h3>
                  <div class="zs-card table-wrap">
                    <StandingTable
                      :rows="stageData.direct"
                      :reason-column="true"
                      :rank-width="128"
                    />
                  </div>
                </div>

                <div v-if="!isAdvancedView" class="zs-section">
                  <h3 class="zs-section-title">
                    阶段总榜
                    <span v-if="showWinnerHint" class="section-hint">（不含前四天第一名队伍）</span>
                    <span v-else-if="isSurvivalFinalView" class="section-hint">（五天总积分）</span>
                  </h3>
                  <div class="zs-card table-wrap">
                    <StandingTable
                      :rows="stageData.standings"
                      :highlight-top-count="standingsTopCount"
                      :eliminated-count="standingsEliminatedCount"
                    />
                  </div>
                </div>

                <div v-if="!isAdvancedView" class="zs-section">
                  <h3 class="zs-section-title">各局比赛</h3>
                  <el-collapse v-model="openMatches" class="match-collapse">
                    <el-collapse-item
                      v-for="match in stageData.matches"
                      :key="match.id"
                      :name="String(match.id)"
                    >
                      <template #title>
                        <div class="match-title">
                          <span class="match-name">{{ cnMatch(match.name) }}</span>
                          <el-tag size="small" effect="plain">{{ cnMap(match.map) }}</el-tag>
                          <span class="match-stat">
                            {{ match.standings.length }} 支队伍
                          </span>
                        </div>
                      </template>
                      <div v-if="openMatches.includes(String(match.id))" class="table-wrap">
                        <StandingTable :rows="match.standings" />
                      </div>
                    </el-collapse-item>
                  </el-collapse>
                </div>
              </template>

              <el-empty
                v-else-if="!stageLoading"
                description="暂无数据"
              />
            </div>
          </div>
        </el-tab-pane>
      </el-tabs>
    </div>

    <el-empty v-else-if="!loading" description="暂无数据" />
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { ElMessage } from 'element-plus'
import {
  api,
  formatDate,
  shortName,
  cnRegion,
  cnLocation,
  cnPrize,
  cnStage,
  cnMatch,
  cnMap,
  STATUS_TEXT,
  STATUS_TYPE,
} from '../api'
import StandingTable from '../components/StandingTable.vue'

const props = defineProps({
  tournamentId: { type: String, required: true },
})
defineEmits(['back'])

const loading = ref(false)
const stageLoading = ref(false)
const tournament = ref(null)
const groups = ref([])
const activeGroup = ref('')
const activeStage = ref('')
const stageData = ref(null)
const openMatches = ref([])
const stageCache = ref(null)

// 阶段被拆成好几天（或小组赛 A/B/C 组）时，用一个虚拟阶段把它们的对局合起来算总积分
const TOTAL_STAGE = '__total__'

// PGC 2026 生存赛赛制：共 5 天。
//   第 1~4 天：每天第一名直接晋级总决赛（不参与后续生存赛）
//   第 5 天   ：生存赛决赛，取前四天总积分前 16（已晋级的 4 支除外）
// 所以生存赛界面要 6 个入口：第1天 / 第2天 / 第3天 / 第4天 / 前四天总积分 / 生存赛决赛
const SURVIVAL_FINAL_NAME = '生存赛决赛'

function isPgc2026() {
  return /GLOBAL\s*CHAMPIONSHIP\s*2026/i.test(String(tournament.value?.name || ''))
}

// 生存赛本身（不含 "Survival Stage Final"）
function isPgcSurvival(group) {
  if (!isPgc2026()) return false
  const name = String(group && group.name ? group.name : '')
  return /SURVIVAL/i.test(name) && !/FINAL/i.test(name)
}

// PGC 2026 的总决赛（Grand Finals），共 3 天
function isPgcGrandFinals(group) {
  if (!isPgc2026()) return false
  return /GRAND\s*FINALS?/i.test(String(group && group.name ? group.name : ''))
}

function allowTotal(group) {
  if (isPgcSurvival(group)) return true // 前四天要累计
  if (isPgc2026() && /SURVIVAL/i.test(String(group && group.name ? group.name : ''))) return false
  return true
}

function totalLabel(group) {
  if (isPgcSurvival(group)) return '前四天总积分'
  if (isPgcGrandFinals(group)) return '决赛总积分'
  return '总积分'
}

// PGC 2026 的累计只算前四天，不把生存赛决赛算进去
function totalStages(group) {
  if (!isPgcSurvival(group)) return group.stages
  return group.stages.filter((s) => s.name !== SURVIVAL_FINAL_NAME)
}

// 把 "Survival Stage Final" 的小阶段并进「生存赛」，合并后就是第 6 个入口
function mergeSurvivalFinal(list) {
  if (!isPgc2026() || !Array.isArray(list)) return list
  const surv = list.find((g) => /^survival\s*stage$/i.test(String(g.name || '').trim()))
  const fin = list.find((g) => /^survival\s*stage\s*final$/i.test(String(g.name || '').trim()))
  if (!surv || !fin || !fin.stages || !fin.stages.length) return list
  surv.stages = [
    ...surv.stages,
    ...fin.stages.map((s) => ({ ...s, name: SURVIVAL_FINAL_NAME })),
  ]
  return list.filter((g) => g !== fin)
}

// PGC 2026 生存赛固定 6 个入口，缺的先用占位补齐（点开显示「暂无数据」）
const PGC_SURVIVAL_SLOTS = ['Day 1', 'Day 2', 'Day 3', 'Day 4', SURVIVAL_FINAL_NAME]

// PGC 2026 直进总决赛的 8 支队伍（不看生存赛成绩，凭积分/外卡直接进）
const PGC2026_DIRECT_ENTRIES = [
  { team: 'Virtus.pro', reason: 'PGS 积分第 1' },
  { team: 'Team Falcons', reason: 'AM 赛区 PGC 积分第 1' },
  { team: '17Gaming', reason: 'CN 赛区 PGC 积分第 1' },
  { team: 'Natus Vincere', reason: 'EMEA 赛区 PGC 积分第 1' },
  { team: 'DN SOOPers', reason: 'KR 赛区 PGC 积分第 1' },
  { team: 'Made in Thailand', reason: 'TH 赛区 PGC 积分第 1' },
  { team: "Anyone's Legend", reason: 'VN 赛区 PGC 积分第 1' },
  { team: 'S2G Esports', reason: '主办地区外卡战队' },
]

function fillPgcSurvivalSlots(group) {
  if (!isPgcSurvival(group) || !group || !Array.isArray(group.stages)) return group
  const byName = new Map()
  for (const s of group.stages) {
    byName.set(String(s.name || '').trim().toLowerCase(), s)
  }
  group.stages = PGC_SURVIVAL_SLOTS.map(
    (name) => byName.get(name.toLowerCase()) || { id: `pgc-slot-${name}`, name, empty: true },
  )
  return group
}

// PGC 2026 总决赛固定 3 天，缺的先用占位补齐
const PGC_GRAND_FINALS_SLOTS = ['Day 1', 'Day 2', 'Day 3']

function fillPgcGrandFinalsSlots(group) {
  if (!isPgcGrandFinals(group) || !group || !Array.isArray(group.stages)) return group
  if (!group.stages.length) {
    group.stages = PGC_GRAND_FINALS_SLOTS.map((name) => ({
      id: `pgc-gf-slot-${name}`,
      name,
      empty: true,
    }))
    return group
  }
  const byName = new Map()
  for (const s of group.stages) {
    byName.set(String(s.name || '').trim().toLowerCase(), s)
  }
  group.stages = PGC_GRAND_FINALS_SLOTS.map(
    (name) =>
      byName.get(name.toLowerCase()) || { id: `pgc-gf-slot-${name}`, name, empty: true },
  )
  return group
}

// 当天冠军（有 rank 就用 rank，没有就按当天各局总分累加取最高）
function dayChampion(data) {
  const standings = (data && data.standings) || []
  const first = standings.find((r) => Number(r.rank) === 1)
  if (first) return first.team_name
  if (standings.length) {
    let best = standings[0]
    for (const row of standings) {
      if ((row.total_score || 0) > (best.total_score || 0)) best = row
    }
    return best.team_name
  }
  const totals = new Map()
  for (const match of (data && data.matches) || []) {
    for (const row of match.standings || []) {
      totals.set(row.team_name, (totals.get(row.team_name) || 0) + (row.total_score || 0))
    }
  }
  let bestName = null
  let bestScore = -Infinity
  for (const [name, score] of totals) {
    if (score > bestScore) {
      bestScore = score
      bestName = name
    }
  }
  return bestName
}

// 只有「PGC 2026 生存赛的前四天总积分」才排除每天的第一名
const showWinnerHint = computed(() => {
  if (activeStage.value !== TOTAL_STAGE) return false
  const group = groups.value.find((g) => String(g.id) === activeGroup.value)
  return !!group && isPgcSurvival(group)
})

const currentGroup = computed(
  () => groups.value.find((g) => String(g.id) === activeGroup.value) || null,
)

const currentStage = computed(() => {
  const group = currentGroup.value
  if (!group || !group.stages) return null
  return group.stages.find((s) => String(s.id) === activeStage.value) || null
})

// PGC 2026 的「生存赛决赛」：16 支队，前 4 名进总决赛，其余淘汰
const isSurvivalFinalView = computed(() => {
  const group = currentGroup.value
  const stage = currentStage.value
  if (!group || !stage) return false
  if (!isPgcSurvival(group)) return false
  return stage.name === SURVIVAL_FINAL_NAME
})

// 生存赛决赛前 4 名用已晋级的底色
const isPgcSurvivalDayView = computed(() => {
  const group = currentGroup.value
  const stage = currentStage.value
  if (!group || !stage) return false
  if (!isPgcSurvival(group)) return false
  return /^day\s*[1-4]$/i.test(String(stage.name || '').trim())
})

// 「已晋级队伍」独立入口（8 支 = 天冠军 4 + 决赛前 4）
const ADVANCED_STAGE = '__advanced__'
const isAdvancedView = computed(() => activeStage.value === ADVANCED_STAGE)

const standingsTopCount = computed(() => {
  if (isSurvivalFinalView.value) return 4
  if (isPgcSurvivalDayView.value) return 1 // 每天的第一名直接晋级，标绿底
  return 0
})

const standingsEliminatedCount = computed(() => {
  if (isSurvivalFinalView.value) {
    const total = (stageData.value && stageData.value.standings ? stageData.value.standings.length : 0)
    return Math.max(total - 4, 0)
  }
  return showWinnerHint.value ? 4 : 0
})

async function loadStage(stageId) {
  const key = String(stageId)
  const cached = stageCache.value && stageCache.value[key]
  if (cached) return cached
  const data = await api.stage(stageId)
  if (stageCache.value) stageCache.value[key] = data
  return data
}

// championStageIds：只有这些阶段的第一名才算「已晋级」（生存赛决赛当天不算，它自己也在这张榜里）
function mergeStages(stageList, excludeChampions = false, championStageIds = null) {
  const teams = new Map()
  const matches = []
  // PGC 2026 前四天总积分：每天的第一名已直接晋级，不参与后续累计
  const champions = new Map() // 队名 -> { label, order }
  if (excludeChampions) {
    for (const data of stageList) {
      if (championStageIds && !championStageIds.has(String(data.stage.id))) continue
      const name = dayChampion(data)
      if (name && !champions.has(name)) {
        const raw = data.stage && data.stage.name ? String(data.stage.name) : ''
        const day = raw ? cnStage(raw, tournament.value?.name) : ''
        const dayNo = (/\d+/.exec(raw) || [])[0]
        champions.set(name, {
          label: day ? `${day}晋级` : '已晋级',
          order: dayNo ? Number(dayNo) : 99,
        })
      }
    }
  }
  for (const data of stageList) {
    // 总计里的每局要能看出是哪一天 / 哪一组，所以带上阶段名前缀
    const prefix =
      data.stage && data.stage.name ? cnStage(data.stage.name, tournament.value?.name) : ''
    for (const match of data.matches || []) {
      matches.push({
        ...match,
        id: `${data.stage.id}-${match.id}`,
        name: prefix ? `${prefix} · ${cnMatch(match.name)}` : cnMatch(match.name),
      })
      for (const row of match.standings || []) {
        // 所有队伍都先累加，最后再把每天的第一名单独拆出去
        const key = row.team_name
        let cur = teams.get(key)
        if (!cur) {
          cur = {
            rank: 0,
            team_name: key,
            team_image_url: row.team_image_url,
            total_score: 0,
            place_score: 0,
            kills: 0,
            wwcd: 0,
          }
          teams.set(key, cur)
        }
        cur.total_score += row.total_score || 0
        cur.place_score += row.place_score || 0
        cur.kills += row.kills || 0
        cur.wwcd += row.wwcd || 0
        if (!cur.team_image_url && row.team_image_url) cur.team_image_url = row.team_image_url
      }
    }
  }
  // 每天的第一名单独成一块（已晋级），不计入阶段总榜
  const advanced = []
  if (excludeChampions && champions.size) {
    for (const [name, info] of champions) {
      const row = teams.get(name)
      if (row) {
        row.advanced_label = info.label
        row.advanced_order = info.order
        advanced.push(row)
        teams.delete(name)
      }
    }
    // 先按晋级时间（第1天 → 第4天），同一天再按总积分从高到低
    advanced.sort(
      (a, b) =>
        (a.advanced_order || 99) - (b.advanced_order || 99) ||
        b.total_score - a.total_score ||
        b.wwcd - a.wwcd ||
        b.kills - a.kills,
    )
    advanced.forEach((row, index) => {
      row.rank = index + 1
    })
  }
  const standings = [...teams.values()].sort(
    (a, b) => b.total_score - a.total_score || b.wwcd - a.wwcd || b.kills - a.kills,
  )
  standings.forEach((row, index) => {
    row.rank = index + 1
  })
  return { standings, matches, advanced }
}

async function selectTotal() {
  const group = groups.value.find((g) => String(g.id) === activeGroup.value)
  if (!group || group.stages.length < 2) return
  activeStage.value = TOTAL_STAGE
  stageLoading.value = true
  openMatches.value = []
  try {
    // PGC 2026 的生存赛只累计前四天，生存赛决赛单独算；且剔除每天的第一名
    const stagesOfGroup = totalStages(group).filter((s) => !s.empty)
    if (!stagesOfGroup.length) {
      stageData.value = null
      return
    }
    const list = await Promise.all(stagesOfGroup.map((s) => loadStage(s.id)))
    stageData.value = mergeStages(list, isPgcSurvival(group))
  } catch (err) {
    ElMessage.error(err.message)
    stageData.value = null
  } finally {
    stageLoading.value = false
  }
}

// 「已晋级队伍」：天冠军（Day1~Day4）+ 五天总积分前 4，共 8 支
async function selectAdvanced() {
  const group = currentGroup.value
  if (!group || !isPgcSurvival(group)) return
  activeStage.value = ADVANCED_STAGE
  stageLoading.value = true
  openMatches.value = []
  try {
    const dayStages = group.stages.filter((s) => !s.empty && s.name !== SURVIVAL_FINAL_NAME)
    const allStages = group.stages.filter((s) => !s.empty)
    const dayIds = new Set(dayStages.map((s) => String(s.id)))
    const list = await Promise.all(allStages.map((s) => loadStage(s.id)))
    const merged = mergeStages(list, true, dayIds)
    const mergedByName = new Map(merged.advanced.map((row) => [row.team_name, row]))

    // 前四天的队伍只显示他们晋级那天的单天积分
    const dailyRows = []
    for (const stageItem of dayStages) {
      const data = list[allStages.findIndex((s) => String(s.id) === String(stageItem.id))]
      const champName = dayChampion(data)
      if (!champName) continue
      const raw = String(stageItem.name || '')
      const dayNo = (/\d+/.exec(raw) || [])[0]
      const dayRow = (data && data.standings ? data.standings : []).find(
        (row) => row.team_name === champName,
      )
      const row = dayRow ? { ...dayRow } : mergedByName.get(champName)
      if (!row) continue
      dailyRows.push({
        ...row,
        advanced_label: `${cnStage(raw, tournament.value?.name)}晋级`,
        advanced_order: dayNo ? Number(dayNo) : 99,
      })
    }
    dailyRows.sort(
      (a, b) =>
        (a.advanced_order || 99) - (b.advanced_order || 99) || b.total_score - a.total_score,
    )

    // 参赛 16 支的五天总积分前 4 名，也进总决赛
    const finalists = merged.standings.slice(0, 4).map((row) => ({
      ...row,
      advanced_label: '生存赛决赛晋级',
      advanced_order: 5,
    }))
    const rows = [...dailyRows, ...finalists]
    rows.forEach((row, index) => {
      row.rank = index + 1
    })
    // 直进队伍补上队标（从 index.json 的全局队标表里查）
    const logos = await api.teamLogos()
    const direct = PGC2026_DIRECT_ENTRIES.map((entry) => ({
      team_name: entry.team,
      reason: entry.reason,
      team_image_url: logos[entry.team] || '',
      // 只用于套「已晋级」的绿底，这个表格不显示徽章
      advanced_label: '直进',
    }))
    stageData.value = {
      standings: [],
      matches: [],
      advanced: rows,
      direct,
      advancedOnly: true,
    }
  } catch (err) {
    ElMessage.error(err.message)
    stageData.value = null
  } finally {
    stageLoading.value = false
  }
}

async function selectStage(stageId) {
  const group = groups.value.find((g) => String(g.id) === activeGroup.value)
  const stage = group && group.stages.find((s) => String(s.id) === String(stageId))
  if (!stage) {
    stageData.value = null
    return
  }
  // 占位入口（数据还没抓到）直接显示空状态
  if (stage.empty) {
    activeStage.value = String(stage.id)
    stageData.value = null
    openMatches.value = []
    return
  }
  activeStage.value = String(stage.id)

  // PGC 2026 的生存赛决赛：显示的是 16 支队伍五天的总积分，不是决赛单天
  if (isPgcSurvival(group) && stage.name === SURVIVAL_FINAL_NAME) {
    stageLoading.value = true
    openMatches.value = []
    try {
      // 天冠军只从 Day1~Day4 里选，决赛当天不算（它自己就在这张总榜里）
      const dayStages = group.stages.filter((s) => !s.empty && s.name !== SURVIVAL_FINAL_NAME)
      const allStages = group.stages.filter((s) => !s.empty)
      const dayIds = new Set(dayStages.map((s) => String(s.id)))
      const list = await Promise.all(allStages.map((s) => loadStage(s.id)))
      stageData.value = mergeStages(list, true, dayIds)
    } catch (err) {
      ElMessage.error(err.message)
      stageData.value = null
    } finally {
      stageLoading.value = false
    }
    return
  }

  const cached = stageCache.value && stageCache.value[String(stage.id)]
  if (cached) {
    stageData.value = cached
    // 各局比赛默认收起，想看再点开
    openMatches.value = []
    return
  }

  stageLoading.value = true
  try {
    const data = await loadStage(stage.id)
    stageData.value = data
    openMatches.value = []
  } catch (err) {
    ElMessage.error(err.message)
    stageData.value = null
  } finally {
    stageLoading.value = false
  }
}

function onGroupChange(name) {
  const group = groups.value.find((g) => String(g.id) === String(name))
  // PGC 2026 生存赛默认落在「已晋级队伍」
  if (isPgcSurvival(group)) {
    selectAdvanced()
    return
  }
  // PGC 2026 总决赛默认落在「决赛总积分」
  if (isPgcGrandFinals(group)) {
    selectTotal()
    return
  }
  if (group && group.stages.length) {
    selectStage(group.stages[0].id)
  } else {
    stageData.value = null
  }
}

async function load() {
  loading.value = true
  try {
    const data = await api.tournament(props.tournamentId)
    tournament.value = data.tournament
    // PGC 2026：把「生存赛决赛」并进「生存赛」，再给生存赛/总决赛补齐占位入口
    groups.value = (mergeSurvivalFinal(data.groups) || [])
      .map(fillPgcSurvivalSlots)
      .map(fillPgcGrandFinalsSlots)
    stageCache.value = data.stages || null
    if (groups.value.length) {
      // PGC 2026 默认落在「总决赛 → 决赛总积分」，其余赛事还是第一个大阶段
      const defaultGroup =
        groups.value.find((g) => isPgcGrandFinals(g)) || groups.value[0]
      activeGroup.value = String(defaultGroup.id)
      if (isPgcGrandFinals(defaultGroup)) {
        await selectTotal()
      } else if (isPgcSurvival(defaultGroup)) {
        await selectAdvanced()
      } else {
        await selectStage(defaultGroup.stages[0].id)
      }
    }
  } catch (err) {
    ElMessage.error(err.message)
  } finally {
    loading.value = false
  }
}

onMounted(load)
watch(() => props.tournamentId, load)
</script>

<style scoped>
.back-row {
  margin-bottom: 14px;
}

.hero {
  display: flex;
  gap: 22px;
  padding: 22px;
  margin-bottom: 22px;
  align-items: center;
}

.section-hint {
  margin-left: 6px;
  font-size: 12px;
  font-weight: 400;
  color: var(--zs-sub);
}

.hero-img {
  width: 104px;
  height: 104px;
  object-fit: contain;
  border-radius: 16px;
  background: #1e293b;
  border: 1px solid rgba(255, 255, 255, 0.12);
  padding: 8px;
  flex-shrink: 0;
}

.hero-body {
  min-width: 0;
  flex: 1;
}

.hero-title {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 14px;
}

.hero-title h2 {
  margin: 0;
  font-size: 21px;
  font-weight: 700;
}

.hero-full {
  margin: -6px 0 12px;
  font-size: 12px;
  color: var(--zs-sub);
}

.hero-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.chip-icon {
  width: 14px;
  height: 14px;
  flex-shrink: 0;
  color: inherit;
}

.chip {
  font-size: 12.5px;
  color: #374151;
  background: #f1f5f9;
  border-radius: 999px;
  padding: 6px 12px;
}

.chip-sub {
  font-style: normal;
  font-size: 11px;
  color: var(--zs-sub);
  margin-left: 5px;
}

.stage-wrap {
  background: var(--zs-card);
  border-radius: var(--zs-radius);
  box-shadow: var(--zs-shadow);
  border: 1px solid var(--zs-border);
  padding: 8px 20px 22px;
}

.stage-inner {
  padding-top: 6px;
}

.stage-switch {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  overflow-y: hidden;
  padding: 2px 2px 8px;
  margin-bottom: 12px;
  scrollbar-width: thin;
  -webkit-overflow-scrolling: touch;
}

.stage-switch::-webkit-scrollbar {
  height: 6px;
}

.stage-switch::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 3px;
}

.stage-switch::-webkit-scrollbar-track {
  background: transparent;
}

.stage-chip {
  flex: 0 0 auto;
  padding: 7px 12px;
  border-radius: 2px;
  border: 1px solid var(--zs-border);
  background: var(--zs-card);
  color: #374151;
  font-size: 13px;
  line-height: 1.2;
  white-space: nowrap;
  cursor: pointer;
  transition: border-color 0.15s, color 0.15s, background 0.15s;
}

.stage-chip:hover {
  border-color: var(--zs-primary);
  color: var(--zs-primary);
}

.stage-chip.active {
  background: var(--zs-primary);
  border-color: var(--zs-primary);
  color: #fff;
  font-weight: 600;
}

.stage-chip--total {
  margin-left: 4px;
  border-style: dashed;
  font-weight: 600;
}

.stage-chip--bold {
  font-weight: 700;
  border-width: 1.5px;
}

.stage-chip--total.active {
  border-style: solid;
}

.table-wrap {
  padding: 4px 8px;
  overflow: hidden;
}

.match-collapse {
  border-top: none;
}

.match-title {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px 10px;
  padding: 4px 0;
  min-width: 0;
  width: 100%;
}

.match-name {
  font-weight: 600;
  font-size: 14px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.match-stat {
  margin-left: auto;
  margin-right: 6px;
  font-size: 12.5px;
  color: var(--zs-sub);
  white-space: nowrap;
  flex-shrink: 0;
}

@media (max-width: 640px) {
  .match-title {
    gap: 6px 8px;
    padding: 2px 0;
  }
  .match-name {
    flex: 1 1 100%;
    font-size: 13.5px;
  }
  .match-stat {
    margin-left: auto;
    margin-right: 4px;
  }
  :deep(.el-collapse-item__header) {
    padding: 0 2px;
    height: auto;
    min-height: 48px;
    align-items: center;
  }
}

:deep(.el-tabs__header) {
  margin-bottom: 18px;
}

:deep(.el-collapse-item__header) {
  padding: 0 4px;
}

:deep(.el-collapse-item__content) {
  padding-bottom: 14px;
}

@media (max-width: 720px) {
  .hero {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  .hero-img {
    width: 80px;
    height: 80px;
  }
  .hero-title h2 {
    font-size: 18px;
  }
}
</style>

<template>
  <Transition name="ka-dialog">
    <div v-if="open" class="ka-backdrop" @mousedown.self="$emit('close')">
      <section class="ka-modal ka-modal-compact" role="dialog" aria-modal="true" aria-label="设置">
        <header class="ka-modal-head">
          <strong style="font-size: 15px; letter-spacing: -0.015em">设置</strong>
          <button type="button" class="ka-icon-btn" title="关闭" @click="$emit('close')">
            <Icon icon="lucide:x" width="15" height="15" />
          </button>
        </header>

        <div class="ka-modal-tabs-wrap">
          <SegmentedTabs
            :model-value="section"
            :options="modalTabOptions"
            variant="capsule"
            block
            aria-label="设置分类"
            @update:model-value="$emit('update:section', $event)"
          />
        </div>

        <Transition name="ka-fade" mode="out-in">
          <!-- TAB 1: API KEYS -->
          <form v-if="section === 'connections'" key="connections" class="ka-modal-main" @submit.prevent="$emit('save-connection')">
            <div v-if="connections.length" class="ka-chip-row">
              <button
                v-for="conn in connections"
                :key="conn.id"
                type="button"
                class="ka-filter-pill"
                :class="{ active: editingConnectionId === conn.id }"
                @click="$emit('select-connection', conn.id)"
              >
                <span class="ka-status-dot" :style="{ background: conn.key_configured ? 'var(--st-ok)' : 'var(--st-warn)' }"></span>
                <span>{{ conn.name }}</span>
                <span
                  v-if="conn.readonly"
                  style="font-size: 10px; line-height: 1.2; padding: 1px 5px; border-radius: 999px; background: rgba(16, 185, 129, 0.14); color: var(--st-ok); font-weight: 600"
                >内置</span>
              </button>
              <button
                type="button"
                class="ka-filter-pill"
                :class="{ active: !editingConnectionId }"
                @click="$emit('new-connection')"
              >
                + 新增密钥
              </button>
            </div>

            <div
              v-if="editingConnection?.readonly"
              style="padding: 10px 12px; border-radius: 10px; background: rgba(16, 185, 129, 0.08); border: 1px solid rgba(16, 185, 129, 0.22); font-size: 12px; line-height: 1.55; color: var(--st-text-2)"
            >
              当前为官方内置免费福利通道，真实密钥已由服务端安全托管，无需手动配置即可开箱使用。如需解锁不限速全并发或更多模型，可点击上方「<strong>+ 新增密钥</strong>」添加个人专属 API Key（系统会自动优先调用您的自有密钥）。
            </div>

            <div class="ka-field">
              <div class="ka-label">
                <span>接口地址</span>
                <a href="https://api.klong.lat/keys" target="_blank" rel="noreferrer" class="ka-link">获取密钥 ↗</a>
              </div>
              <input
                :value="connectionForm.base_url"
                class="ka-input"
                :disabled="editingConnection?.readonly"
                placeholder="https://api.klong.lat"
                @input="$emit('update-form', { base_url: ($event.target as HTMLInputElement).value })"
              />
            </div>

            <div class="ka-field">
              <label class="ka-label">
                <span>API Key</span>
              </label>
              <input
                :value="connectionForm.api_key"
                type="password"
                class="ka-input"
                :disabled="editingConnection?.readonly"
                :placeholder="editingConnection?.readonly ? '服务端安全托管（已隐藏真实密钥）' : editingConnection?.key_hint ? `已保存 (${editingConnection.key_hint})，留空保持不变` : '粘贴 sk-...'"
                autocomplete="off"
                @input="$emit('update-form', { api_key: ($event.target as HTMLInputElement).value })"
              />
            </div>

            <div class="ka-field">
              <label class="ka-label">
                <span>备注名称</span>
                <small style="font-weight: 400; color: var(--st-text-3)">可选</small>
              </label>
              <input
                :value="connectionForm.name"
                class="ka-input"
                :disabled="editingConnection?.readonly"
                placeholder="留空按分组自动命名"
                @input="$emit('update-form', { name: ($event.target as HTMLInputElement).value })"
              />
            </div>

            <label
              v-if="!editingConnection?.readonly && isCustomGateway"
              style="display: flex; align-items: center; gap: 8px; font-size: 12px; color: var(--st-text-2); cursor: pointer"
            >
              <input
                type="checkbox"
                :checked="connectionForm.m2a_protocol"
                @change="$emit('update-form', { m2a_protocol: ($event.target as HTMLInputElement).checked })"
              />
              <span>启用 Media2API 协议头</span>
            </label>

            <div style="display: flex; align-items: center; justify-content: space-between; gap: 8px; font-size: 12px; color: var(--st-text-3)">
              <span v-if="hasSyncedAny">
                已同步模型：图像 {{ syncedCounts.image }} / 视频 {{ syncedCounts.video }} / 对话 {{ syncedCounts.chat }}
              </span>
              <button
                type="button"
                class="ka-link"
                style="margin-left: auto"
                @click="$emit('update:section', 'storage')"
              >
                请求超时：{{ Math.round(requestTimeout / 60) }} 分钟 (调整)
              </button>
            </div>

            <div class="ka-modal-foot">
              <div style="display: flex; gap: 8px">
                <button
                  v-if="editingConnection && !editingConnection.readonly"
                  type="button"
                  class="ka-btn danger"
                  :disabled="savingConnection || testingConnection"
                  @click="$emit('delete-connection')"
                >
                  删除
                </button>
                <button
                  v-if="editingConnection && editingConnection.key_configured"
                  type="button"
                  class="ka-btn"
                  :disabled="testingConnection || savingConnection"
                  @click="$emit('test-connection')"
                >
                  <Icon v-if="testingConnection" icon="lucide:loader-circle" class="spin" width="13" height="13" />
                  刷新模型
                </button>
              </div>

              <button
                v-if="!editingConnection?.readonly"
                type="submit"
                class="ka-btn primary"
                style="margin-left: auto; min-width: 96px"
                :disabled="savingConnection || testingConnection || (!editingConnection && !connectionForm.api_key.trim())"
              >
                <Icon v-if="savingConnection || testingConnection" icon="lucide:loader-circle" class="spin" width="14" height="14" />
                <span>{{ savingConnection || testingConnection ? '正在同步…' : '保存' }}</span>
              </button>
            </div>
          </form>

          <!-- TAB 2: STORAGE & NETWORK -->
          <div v-else-if="section === 'storage'" key="storage" class="ka-modal-main">
            <div class="ka-storage-card">
              <div class="ka-storage-head">
                <div class="ka-storage-title-group">
                  <span class="ka-storage-icon-badge">
                    <Icon icon="lucide:hard-drive" width="16" height="16" />
                  </span>
                  <div class="ka-storage-title-text">
                    <div class="ka-storage-title-row">
                      <strong>{{ runtimeMode === 'browser' ? '浏览器本地存储' : '作品保存目录' }}</strong>
                      <span v-if="runtimeMode === 'browser'" class="ka-pill" :class="{ ok: Boolean(storageStatus.browser_persisted) }">
                        {{ storageStatus.browser_persisted ? '持久化保护中' : '本机隔离存储' }}
                      </span>
                    </div>
                    <span class="ka-storage-sub">
                      {{
                        runtimeMode === 'browser'
                          ? (storageStatus.quota_bytes > 0
                              ? `浏览器可用配额约 ${formatBytesFn(storageStatus.quota_bytes)}`
                              : 'IndexedDB 本地数据库，零服务端落盘')
                          : (storageStatus.output_dir || '本地磁盘作品文件夹')
                      }}
                    </span>
                  </div>
                </div>

                <div v-if="runtimeMode === 'browser'" class="ka-storage-actions">
                  <button
                    v-if="!storageStatus.browser_persisted"
                    type="button"
                    class="ka-btn sm"
                    :disabled="storageBusy"
                    @click="$emit('persist-browser')"
                  >
                    申请持久化
                  </button>
                  <button
                    type="button"
                    class="ka-btn sm danger"
                    :disabled="storageBusy"
                    @click="$emit('clear-browser')"
                  >
                    <Icon icon="lucide:trash-2" width="12.5" height="12.5" />
                    <span>清空作品</span>
                  </button>
                </div>
              </div>

              <div class="ka-storage-stats">
                <div class="ka-storage-stat-cell">
                  <small>已用空间</small>
                  <strong>{{ formatBytesFn(storageStatus.total_bytes || 0) }}</strong>
                </div>
                <div class="ka-storage-stat-cell">
                  <small>图片作品</small>
                  <strong>{{ storageStatus.photo_count ?? storageStatus.image_count ?? 0 }} 张</strong>
                </div>
                <div class="ka-storage-stat-cell">
                  <small>视频作品</small>
                  <strong>{{ storageStatus.video_count ?? 0 }} 段</strong>
                </div>
              </div>

              <template v-if="runtimeMode === 'local'">
                <div class="ka-storage-path-row">
                  <input
                    :value="storageDraftPath"
                    class="ka-input ka-storage-path-input"
                    :disabled="storageStatus.locked || storageBusy"
                    @input="$emit('update:storageDraftPath', ($event.target as HTMLInputElement).value)"
                  />
                  <button v-if="!storageStatus.locked" type="button" class="ka-btn sm" :disabled="storageBusy" @click="$emit('pick-folder')">浏览</button>
                  <button type="button" class="ka-btn sm" :disabled="storageBusy" @click="$emit('open-folder')">打开</button>
                </div>
                <div v-if="!storageStatus.locked" style="display: flex; justify-content: flex-end; gap: 8px">
                  <button type="button" class="ka-btn sm" :disabled="storageBusy" @click="$emit('reset-folder')">恢复默认</button>
                  <button
                    type="button"
                    class="ka-btn sm primary"
                    :disabled="storageBusy || storageDraftPath.trim() === String(storageStatus.output_dir || '').trim()"
                    @click="$emit('save-folder')"
                  >
                    保存目录
                  </button>
                </div>
              </template>
              <p v-else class="ka-storage-note">
                <Icon icon="lucide:shield-check" width="14.5" height="14.5" class="ka-storage-note-icon" />
                <span>API 密钥（AES-GCM 256 位不可导出加密）、生成作品与对话均仅保存在当前浏览器，多用户物理隔离；换设备或清理浏览器缓存前请先在「作品归档」打包备份。</span>
              </p>
            </div>

            <div class="ka-net-card">
              <div class="ka-net-block">
                <div class="ka-net-head">
                  <div class="ka-net-title">
                    <strong>请求超时上限</strong>
                    <small>单次生图、视频或长思考的最大等待时长</small>
                  </div>
                  <label class="ka-unit-capsule" title="自定义分钟数 (1-30)">
                    <input
                      type="number"
                      min="1"
                      max="30"
                      :value="Math.round(requestTimeout / 60)"
                      @change="$emit('update:requestTimeout', Math.max(60, Math.min(1800, (Number(($event.target as HTMLInputElement).value) || 10) * 60)))"
                    />
                    <span>分钟</span>
                  </label>
                </div>
                <SegmentedTabs
                  :model-value="[300, 600, 900, 1200].includes(requestTimeout) ? requestTimeout : 0"
                  :options="timeoutOptions"
                  variant="capsule"
                  size="sm"
                  block
                  aria-label="请求超时上限"
                  @update:model-value="Number($event) > 0 && $emit('update:requestTimeout', Number($event))"
                />
              </div>

              <div class="ka-net-divider"></div>

              <div class="ka-net-block">
                <div class="ka-net-head">
                  <div class="ka-net-title">
                    <strong>网络断连自动重试</strong>
                  </div>
                  <span class="ka-net-hint">仅针对连接中断与网关 5xx</span>
                </div>
                <SegmentedTabs
                  :model-value="networkRetries"
                  :options="retryOptions"
                  variant="capsule"
                  size="sm"
                  block
                  aria-label="网络断连自动重试"
                  @update:model-value="$emit('update:networkRetries', Number($event))"
                />
              </div>
            </div>
          </div>

          <!-- TAB 3: UPDATES -->
          <div v-else key="updates" class="ka-modal-main">
            <div class="ka-storage-card">
              <div class="ka-storage-head">
                <div class="ka-storage-title-group">
                  <span class="ka-storage-icon-badge">
                    <Icon icon="lucide:refresh-cw" :class="{ spin: updateStatus.checking }" width="15" height="15" />
                  </span>
                  <div class="ka-storage-title-text">
                    <div class="ka-storage-title-row">
                      <strong>小恐龙工作台 v{{ appVersion }}</strong>
                      <span class="ka-pill" :class="{ ok: !updateAvailable && !updateStatus.checking, 'warn-pill': updateAvailable }">
                        {{ updateStatus.checking ? '检查中' : updateAvailable ? `发现新版 ${updateStatus.latestVersion}` : '已是最新' }}
                      </span>
                    </div>
                    <span class="ka-storage-sub">
                      {{ runtimeMode === 'browser' ? '云端容器版随官方镜像热更新' : '支持一键拉取最新发行版并平滑热重启' }}
                    </span>
                  </div>
                </div>
                <div class="ka-storage-actions">
                  <button type="button" class="ka-btn sm" :disabled="updateStatus.checking || updatingSystem" @click="$emit('check-updates')">
                    <Icon icon="lucide:refresh-cw" :class="{ spin: updateStatus.checking }" width="12.5" height="12.5" />
                    <span>检查更新</span>
                  </button>
                  <button v-if="runtimeMode === 'local'" type="button" class="ka-btn sm primary" :disabled="updatingSystem" @click="$emit('run-update')">
                    <Icon :icon="updatingSystem ? 'lucide:loader-circle' : 'lucide:arrow-up-circle'" :class="{ spin: updatingSystem }" width="13.5" height="13.5" />
                    <span>{{ updatingSystem ? '更新中…' : '一键更新' }}</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </Transition>
      </section>
    </div>
  </Transition>
</template>

<script setup lang="ts">
import { Icon } from '@iconify/vue'
import { computed } from 'vue'
import SegmentedTabs from './SegmentedTabs.vue'

const props = defineProps<{
  open: boolean
  section: 'connections' | 'storage' | 'updates'
  runtimeMode: 'local' | 'browser'
  appVersion: string
  connections: Array<any>
  editingConnectionId: string
  editingConnection: Record<string, any> | null
  connectionForm: { name: string; base_url: string; api_key: string; default_model: string; m2a_protocol: boolean }
  testingConnection: boolean
  savingConnection: boolean
  syncedCounts: { image: number; video: number; chat: number }
  storageStatus: Record<string, any>
  storageDraftPath: string
  storageBusy: boolean
  requestTimeout: number
  networkRetries: number
  updateStatus: { latestVersion: string; checking: boolean; checked: boolean; error: string }
  updateAvailable: boolean
  updatingSystem: boolean
  formatBytesFn: (v: number) => string
}>()

defineEmits<{
  (e: 'close'): void
  (e: 'update:section', v: 'connections' | 'storage' | 'updates'): void
  (e: 'new-connection'): void
  (e: 'select-connection', id: string): void
  (e: 'delete-connection'): void
  (e: 'update-form', patch: Record<string, any>): void
  (e: 'test-connection'): void
  (e: 'save-connection'): void
  (e: 'update:storageDraftPath', v: string): void
  (e: 'pick-folder'): void
  (e: 'open-folder'): void
  (e: 'reset-folder'): void
  (e: 'save-folder'): void
  (e: 'persist-browser'): void
  (e: 'clear-browser'): void
  (e: 'update:requestTimeout', v: number): void
  (e: 'update:networkRetries', v: number): void
  (e: 'check-updates'): void
  (e: 'run-update'): void
}>()

const modalTabOptions = computed(() => [
  { value: 'connections', label: '密钥', icon: 'lucide:key-round' },
  { value: 'storage', label: '存储与网络', icon: 'lucide:hard-drive' },
  { value: 'updates', label: '更新', icon: 'lucide:refresh-cw', dot: props.updateAvailable },
])

const timeoutOptions = [
  { value: 300, label: '5 分钟' },
  { value: 600, label: '10 分钟 (默认)' },
  { value: 900, label: '15 分钟' },
  { value: 1200, label: '20 分钟' },
]

const retryOptions = [
  { value: 0, label: '不重试' },
  { value: 1, label: '重试 1 次' },
  { value: 2, label: '重试 2 次' },
]

const isCustomGateway = computed(() => {
  const url = String(props.connectionForm.base_url || '').trim().toLowerCase()
  return Boolean(url && !url.includes('klong.lat'))
})

const hasSyncedAny = computed(() => (
  props.syncedCounts.image + props.syncedCounts.video + props.syncedCounts.chat > 0
))
</script>

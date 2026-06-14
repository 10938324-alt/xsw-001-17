# 乡村旧物集市 — 数据流与状态迁移说明

## 一、项目概览

本系统是一个基于 Vue 3 + Vite 的乡村闲置物品交换平台，核心业务链路为：

```
发布物品 → 分类浏览筛选 → 发起交换（状态切换） → 完成评价
```

技术栈：Vue 3 Composition API、响应式状态管理（composable）、localStorage 持久化。

---

## 二、数据对象与字段含义

### 2.1 Villager（村民）

| 字段 | 类型 | 含义 | 来源 |
|------|------|------|------|
| `id` | string | 唯一标识，如 `v-chen` | 种子数据硬编码 |
| `name` | string | 村民姓名 | 种子数据 |
| `village` | string | 所属村庄，取值见 `VILLAGES` 常量 | 种子数据 |
| `phone` | string | 联系电话 | 种子数据 |
| `successCount` | number | 成功交换次数，初始值为种子数据设定 | 物品状态变为"已换出"时 +1 |

### 2.2 Item（物品）

| 字段 | 类型 | 含义 | 来源 |
|------|------|------|------|
| `id` | string | 唯一标识，格式 `item-{UUID}` | `addItem()` 中通过 `crypto.randomUUID()` 生成 |
| `ownerId` | string | 物品持有者，关联 `villager.id` | 表单选择"发布者" |
| `name` | string | 物品名称，最长 32 字符 | 表单输入 |
| `category` | string | 分类，取值：`农具 / 家具 / 电器 / 衣物 / 其他` | 表单选择，默认"农具" |
| `condition` | string | 新旧程度，取值：`全新 / 较新 / 有磨损` | 表单选择，默认"较新" |
| `exchangeType` | string | 交换方式，取值：`现金 / 物物交换 / 免费赠送` | 表单选择，默认"现金" |
| `expected` | string | 期望价格或交换物品，最长 60 字符 | 表单输入 |
| `contact` | string | 联系方式，最长 40 字符 | 表单输入 |
| `village` | string | 物品所在村庄 | `addItem()` 从 owner 记录复制；owner 不存在时取 `payload.village` |
| `status` | string | 物品状态，取值：`可交换 / 已换出` | 新建时为"可交换"，可通过详情面板切换 |
| `description` | string | 物品说明，最长 140 字符 | 表单输入 |
| `photo` | string | 物品照片，base64 DataURL 或外部 URL | 表单上传（经 `fileToBase64` 转换）或种子数据 URL |
| `createdAt` | string | 发布日期，格式 `YYYY-MM-DD` | `addItem()` 中取 `new Date().toISOString().slice(0, 10)` |

### 2.3 Review（评价）

| 字段 | 类型 | 含义 | 来源 |
|------|------|------|------|
| `id` | string | 唯一标识，格式 `review-{UUID}` | `addReview()` 中生成 |
| `itemId` | string | 被评价的物品，关联 `item.id` | 评价表单传入 |
| `fromVillagerId` | string | 评价人，关联 `villager.id` | 评价表单选择 |
| `toVillagerId` | string | 被评价人，关联 `villager.id` | `addReview()` 从 `item.ownerId` 推导 |
| `rating` | number | 评分，1~5 整数 | 评价表单 StarRating 组件 |
| `content` | string | 评价文字 | 评价表单输入 |
| `createdAt` | string | 评价日期，格式 `YYYY-MM-DD` | `addReview()` 中生成 |

---

## 三、主链路数据流动

### 3.1 物品发布流程

```
PublishForm.vue         App.vue               useMarketplace.js          storage.js
    │                      │                        │                        │
    │  用户填写表单         │                        │                        │
    │  form (reactive)     │                        │                        │
    │─────────────────────>│                        │                        │
    │  emit('create',{…})  │                        │                        │
    │                      │  handleCreateItem()    │                        │
    │                      │───────────────────────>│                        │
    │                      │  addItem(payload)      │                        │
    │                      │                        │  1.查找 owner          │
    │                      │                        │  2.组装 item 对象      │
    │                      │                        │    (补 id/village/     │
    │                      │                        │     status/createdAt)  │
    │                      │                        │  3.插入 items 数组头部 │
    │                      │                        │───────────────────────>│
    │                      │                        │  watch 触发 saveState  │
    │                      │                        │                        │
    │                      │  返回 created 对象     │                        │
    │                      │<───────────────────────│                        │
    │                      │  选中该物品，切换到    │                        │
    │                      │  详情面板              │                        │
```

**关键组装逻辑（[addItem](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L58-L70)）：**

1. 通过 `payload.ownerId` 在 `villagers` 中查找 owner
2. 合并 payload 与自动生成的字段：`id`（UUID）、`village`（从 owner 复制）、`status`（固定"可交换"）、`createdAt`
3. 若 owner 不存在，`village` 回退到 `payload.village`（但表单未设置此字段，将导致 `undefined`）
4. 新物品插入 `items` 数组头部

**表单数据来源（[PublishForm.vue](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/components/PublishForm.vue#L32-L44)）：**

- `ownerId`：下拉选择村民，默认第一个村民
- `category / condition / exchangeType`：下拉选择，分别由 `CATEGORIES / CONDITIONS / EXCHANGE_TYPES` 常量驱动
- `photo`：文件上传，经 [fileToBase64](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/utils/fileToBase64.js) 转为 DataURL
- 其余为文本输入

### 3.2 分类浏览与筛选流程

```
FilterPanel.vue          App.vue               useMarketplace.js
    │                      │                        │
    │  v-model(filters)    │                        │
    │<────────────────────>│                        │
    │  用户修改筛选条件     │                        │
    │                      │  filteredItems(计算)   │
    │                      │  读取 items + filters  │
    │                      │                        │
    │                      │──> ItemBoard.vue       │
    │                      │    传入 filteredItems   │
    │                      │    └> ItemCard.vue     │
    │                      │       展示每个物品      │
```

**筛选匹配逻辑（[App.vue filteredItems](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/App.vue#L29-L43)）：**

对 `items` 中每个 item 进行四重条件 AND 判断：

| 筛选维度 | 判断逻辑 |
|----------|----------|
| 分类 `category` | `filters.category === '全部'` 或 `item.category === filters.category` |
| 村庄 `village` | `filters.village === '全部'` 或 `item.village === filters.village` |
| 状态 `status` | `filters.status === '全部'` 或 `item.status === filters.status` |
| 关键词 `keyword` | 搜索文本为空，或 item 的 `name / expected / description` 任一字段包含搜索文本（忽略大小写） |

**数据传递链：**

- `FilterPanel` 通过 `v-model` 双向绑定 `filters` 对象
- `App.vue` 用 `computed` 计算 `filteredItems`
- `ItemBoard` 接收 `filteredItems` + `getOwner` + `getRating` 三个 prop
- `ItemCard` 接收单个 `item` + `owner` + `rating` 展示

### 3.3 物品状态切换流程

```
ItemDetail.vue           App.vue               useMarketplace.js
    │                      │                        │
    │  用户切换状态下拉     │                        │
    │  emit('status-change',│                       │
    │       itemId, status) │                       │
    │─────────────────────>│                        │
    │                      │  updateItemStatus()    │
    │                      │───────────────────────>│
    │                      │                        │  遍历 items:
    │                      │                        │  找到目标 item
    │                      │                        │  判断是否为
    │                      │                        │  "非已换出→已换出"
    │                      │                        │  ├── 是: incrementSuccess
    │                      │                        │  │   (owner.successCount+1)
    │                      │                        │  └── 否: 仅更新 status
    │                      │                        │
    │                      │                        │  watch 触发 → saveState
    │                      │                        │  computed 重算:
    │                      │                        │  ├── marketStats
    │                      │                        │  └── leaderboard
```

**状态迁移判断逻辑（[updateItemStatus](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L72-L82)）：**

```
if (item.status !== '已换出' && status === '已换出') {
    incrementSuccess(item.ownerId)   // 触发村民成功次数 +1
}
item.status = status                  // 无论方向，均更新状态
```

**级联影响：**

| 受影响计算属性 | 变化原因 |
|---------------|---------|
| `marketStats.available` | "可交换"数量增减 |
| `marketStats.completed` | "已换出"数量增减 |
| `leaderboard` | `successCount` 变化 → score 变化 → 排名重排 |

### 3.4 评价提交流程

```
ItemDetail.vue           App.vue               useMarketplace.js
    │                      │                        │
    │  用户填写评价表单     │                        │
    │  emit('review', {     │                       │
    │    itemId,            │                       │
    │    fromVillagerId,    │                       │
    │    rating, content }) │                       │
    │─────────────────────>│                        │
    │                      │  addReview(payload)    │
    │                      │───────────────────────>│
    │                      │                        │  1.查找 item by itemId
    │                      │                        │  2.若 item 不存在, return
    │                      │                        │  3.创建 review 对象:
    │                      │                        │    toVillagerId = item.ownerId
    │                      │                        │    (从物品持有者推导)
    │                      │                        │  4.插入 reviews 数组头部
    │                      │                        │
    │                      │                        │  watch 触发 → saveState
    │                      │                        │  computed 重算:
    │                      │                        │  ├── marketStats.reviewCount
    │                      │                        │  └── leaderboard
```

**评价人选择逻辑（[ItemDetail.vue reviewerOptions](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/components/ItemDetail.vue#L31-L34)）：**

```js
villagers.filter(v => v.id !== item.ownerId)
```

仅排除物品持有者本人，不排除已评价过的村民。

---

## 四、状态迁移总图

```
                    ┌──────────┐
          新建物品   │  可交换   │
         ──────────>│          │
                    │          │
                    │          │──── 状态切换(下拉) ────>┌──────────┐
                    │          │                         │  已换出   │
                    │          │<─── 状态切换(下拉) ────│          │
                    └──────────┘                         └──────────┘
                                                         │
                                    状态变为"已换出"时触发 │
                                                         ▼
                                                  incrementSuccess()
                                                  owner.successCount + 1
                                                         │
                                                         ▼
                                                   leaderboard 重算
                                                   score = successCount×10
                                                         + goodRate×20
                                                         + averageRating×4
```

**状态迁移触发条件与执行结果：**

| 迁移方向 | 触发方式 | 执行结果 |
|---------|---------|---------|
| 无 → 可交换 | 发布新物品（`addItem`） | 创建 item 对象，status 固定为"可交换"，插入 items 头部 |
| 可交换 → 已换出 | 详情面板状态切换（`updateItemStatus`） | 更新 item.status；调用 `incrementSuccess(ownerId)` 使村民成功次数 +1；`marketStats` / `leaderboard` 重算 |
| 已换出 → 可交换 | 详情面板状态切换（`updateItemStatus`） | 仅更新 item.status；**不调用** `decrementSuccess`；`marketStats` / `leaderboard` 重算（但 successCount 不会回退） |

---

## 五、排行榜评分计算

排行榜（[leaderboard](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L37-L56)）对每位村民计算综合得分并降序排列：

```
score = successCount × 10 + goodRate × 20 + averageRating × 4
```

| 因子 | 计算方式 | 数据来源 |
|------|---------|---------|
| `successCount` | 直接取 `villager.successCount` | 状态切换为"已换出"时累加 |
| `goodRate`（好评率） | `rating >= 4 的评价数 / 该村民收到的评价总数`，无评价时为 0 | reviews 表中 `toVillagerId === villager.id` 的记录 |
| `averageRating`（平均评分） | `该村民收到所有评价的 rating 均值`，保留 1 位小数，无评价时为 0 | 同上 |

**评分变化触发链路：**

- 物品状态变为"已换出" → `successCount` +1 → score 变化
- 提交评价 → reviews 数组变化 → `averageRating` / `goodRate` 重算 → score 变化
- 两者均导致 `leaderboard` 重排

---

## 六、持久化机制

[storage.js](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/services/storage.js) 提供两个函数：

- **`loadState(fallbackState)`**：从 `localStorage` 键 `village-swap-board` 读取 JSON，逐字段校验是否为数组，非数组或解析失败时回退到种子数据
- **`saveState(state)`**：将 `{ items, villagers, reviews }` 序列化为 JSON 写入 `localStorage`

**写入时机**：[useMarketplace.js](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L16-L26) 中通过 `watch([items, villagers, reviews], ..., { deep: true })` 监听三个响应式引用的深层变化，任何变更自动触发 `saveState`。

---

## 七、组件间数据传递关系

```
App.vue (状态中枢)
 │
 ├── filters (ref) ←──v-model──→ FilterPanel.vue
 │
 ├── filteredItems (computed)
 │     └──→ ItemBoard.vue (prop: items)
 │            └──→ ItemCard.vue (prop: item, owner, rating)
 │
 ├── selectedItem (computed)
 │     └──→ ItemDetail.vue (prop: item, owner, averageRating, villagers)
 │
 ├── villagers (ref) ──→ PublishForm.vue (prop: villagers)
 │                  ──→ ItemDetail.vue (prop: villagers)
 │
 ├── leaderboard (computed) ──→ Leaderboard.vue (prop: villagers)
 │
 └── marketStats (computed) ──→ StatsStrip.vue (prop: stats)

事件上行:
  AppHeader.vue     @publish  → showPublishPanel()
  ItemBoard.vue     @select   → selectItem(id)
  ItemDetail.vue    @status-change → updateItemStatus(id, status)
  ItemDetail.vue    @review   → addReview(payload)
  PublishForm.vue   @create   → handleCreateItem(payload)
```

---

## 八、数据不一致薄弱环节

### ⚠️ 1. 状态回退不扣减 successCount（高严重度）

**位置**：[updateItemStatus](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L72-L82)

**现象**：当物品状态从"已换出"切换回"可交换"时，仅更新 `item.status`，不调用 `decrementSuccess`。这意味着 `successCount` 只增不减，排行榜分数会被虚增。

**影响范围**：`marketStats.completed` 会正确减少，但 `villager.successCount` 和 `leaderboard.score` 不会回退，造成统计数据与实际状态不一致。

**复现步骤**：将某物品状态改为"已换出"（successCount +1），再改回"可交换"，观察该村民的成功次数未减少。

### ⚠️ 2. 评价与物品状态无关联校验（高严重度）

**位置**：[ItemDetail.vue 评价表单](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/components/ItemDetail.vue#L119-L138)

**现象**：评价表单在任何物品状态下均可见且可提交。可以对"可交换"状态的物品提交评价，逻辑上评价应在交换完成后进行。

**影响范围**：未交换的物品可能产生评价，`averageRating` / `goodRate` 被提前影响，排行榜分数失真。

### ⚠️ 3. 同一评价人可对同一物品重复评价（中严重度）

**位置**：[addReview](file:////Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L84-L97) 与 [ItemDetail.vue reviewerOptions](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/components/ItemDetail.vue#L31-L34)

**现象**：`reviewerOptions` 仅排除了物品持有者，未排除已评价过的村民。`addReview` 也无去重检查。同一评价人可对同一物品提交多条评价。

**影响范围**：`averageRating` 被重复评价拉偏，排行榜 `goodRate` / `averageRating` 失真。

### ⚠️ 4. village 字段冗余存储可能导致不一致（中严重度）

**位置**：[addItem](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L58-L70)

**现象**：`item.village` 从 `owner.village` 复制后独立存储，两者不再关联。若后续村民迁村（修改 `villager.village`），其历史物品的 `village` 不会同步更新。

**影响范围**：按村筛选时，该村民的旧物品仍出现在原村庄下，新物品出现在新村庄下，数据呈现矛盾。

### ⚠️ 5. owner 不存在时 village 为 undefined（中严重度）

**位置**：[addItem](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/composables/useMarketplace.js#L63)

**现象**：`village: owner?.village ?? payload.village`。当 `owner` 为 `undefined`（ownerId 不匹配任何村民）时，回退取 `payload.village`。但 PublishForm 的 `createEmptyForm` 未设置 `village` 字段，导致该值为 `undefined`。

**影响范围**：物品 `village` 为 `undefined`，在按村筛选时永远不匹配任何选项（除非选"全部"），成为"丢失"物品。

### ⚠️ 6. base64 照片可能超出 localStorage 容量（低严重度）

**位置**：[fileToBase64](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/utils/fileToBase64.js) → [saveState](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/services/storage.js#L22-L24)

**现象**：用户上传的照片以 base64 DataURL 形式存入 `item.photo`，再通过 `watch` 写入 `localStorage`。`localStorage` 上限约 5MB，多张高清照片可能导致 `setItem` 抛出 `QuotaExceededError`。

**影响范围**：`saveState` 中无 try-catch，异常会导致整个持久化失败，后续所有状态变更均无法保存，刷新后回退到上次成功保存的状态。

### ⚠️ 7. 评价提交后表单部分重置（低严重度）

**位置**：[ItemDetail.vue submitReview](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/components/ItemDetail.vue#L46-L58)

**现象**：提交评价后，`rating` 和 `content` 被重置，但 `reviewerId` 保留当前值。这意味着评价人下拉框仍指向刚提交过评价的村民，用户若不修改可直接再次提交，加重问题 3。

### ⚠️ 8. 加载时缺少引用完整性校验（低严重度）

**位置**：[loadState](file:///Users/sw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/services/storage.js#L3-L20)

**现象**：`loadState` 仅校验三个字段是否为数组，不校验 `item.ownerId` 是否指向有效村民、`review.itemId` 是否指向有效物品、`review.toVillagerId / fromVillagerId` 是否指向有效村民。若 localStorage 中的数据被手动篡改或部分损坏，会产生悬挂引用。

**影响范围**：`getOwner` 返回 `undefined`、`getItemAverageRating` 对无评价物品返回 0、排行榜计算时 `filter` 得到空数组导致 `goodRate` 为 0，均不会崩溃但数据呈现异常。

### ⚠️ 9. 物品可被任何人切换状态（低严重度）

**位置**：[ItemDetail.vue 状态下拉](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/components/ItemDetail.vue#L112-L117)

**现象**：状态切换无权限校验，任何浏览者都可把物品标记为"已换出"或改回"可交换"，缺少与物品持有者的身份关联。

---

## 九、关键常量定义

来源：[options.js](file:///Users/xsw/Desktop/projectD/xsw-001/xsw-001-代码理解-17/xsw-001-代码理解-17/src/constants/options.js)

| 常量 | 值 | 用途 |
|------|---|------|
| `CATEGORIES` | `['农具', '家具', '电器', '衣物', '其他']` | 物品分类选项 |
| `CONDITIONS` | `['全新', '较新', '有磨损']` | 新旧程度选项 |
| `EXCHANGE_TYPES` | `['现金', '物物交换', '免费赠送']` | 交换方式选项 |
| `STATUSES` | `['可交换', '已换出']` | 物品状态选项 |
| `VILLAGES` | `['全部', '柳湾村', '荷塘村', '石桥村', '青禾村', '双井村']` | 村庄筛选选项（含"全部"） |
| `DEFAULT_FILTERS` | `{ category: '全部', village: '全部', status: '全部', keyword: '' }` | 筛选初始值 |

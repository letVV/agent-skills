---
name: 'make-by-range-params'
description: '前端 TS/JS 项目：为搜索参数添加 _BY_RANGE_*_* 后缀的区间参数分解函数。当需要处理区间搜索参数（如日期范围、数值范围）时使用此 skill。'
---
# makeByRangeParams - 区间搜索参数分解

## 用途

前端搜索场景中，需要将带有 `_BY_RANGE_*_*` 后缀的区间搜索参数分解为后端期望的独立字段。

当用户需要：

- 日期/时间区间搜索（如 `invDate_BY_RANGE_start_end`）
- 数值大小区间搜索（如 `aquValor_BY_RANGE_min_max`）
- 其他区间参数时

使用此 skill。

## 执行流程

### 1. 搜索项目中是否已存在 `makeByRangeParams`

在项目中搜索 `makeByRangeParams`：

```
grep -r "makeByRangeParams" --include="*.ts" --include="*.js" --include="*.tsx" --include="*.jsx" --include="*.vue"
```

### 2. 如果已存在 → 直接使用

找到已有的函数后，直接 import 使用即可，无需重复安装。

### 3. 如果不存在 → npm 安装

通过 npm 安装 `@viccc6/ly-utils` 包：

```bash
npm install letvv-utils
```

安装后直接 import 使用：

```typescript
import { makeByRangeParams } from 'letvv-utils'
```

### 4. 使用方式

```typescript
import { makeByRangeParams } from 'letvv-utils'

// 在搜索请求中
const params = makeByRangeParams(searchParams)
// 将 _BY_RANGE_*_* 参数分解后传给后端
fetchList(params)
```

## 函数说明

`makeByRangeParams` 将带 `_BY_RANGE_*_*` 后缀的区间搜索参数分解为后端期望的独立字段，并移除原始 `_BY_RANGE_*` 字段。

**命名约定：**

- `xxx_BY_RANGE_A_B` → 分解为 `xxxA` + `xxxB`
- 时间/日期区间：`_BY_RANGE_start_end`（→ `xxxStart` + `xxxEnd`）
- 数值大小区间：`_BY_RANGE_min_max`（→ `xxxMin` + `xxxMax`）
- 复杂后缀：`_BY_RANGE_StartTime_EndTime`（→ `xxxStartTime` + `xxxEndTime`）

**示例：**

```typescript
// 数值区间
makeByRangeParams({ aquValor_BY_RANGE_min_max: [0, 999] })
// => { aquValorMin: 0, aquValorMax: 999 }

// 日期区间
makeByRangeParams({ invDate_BY_RANGE_start_end: ['2026-01-01', '2026-12-31'] })
// => { invDateStart: '2026-01-01', invDateEnd: '2026-12-31' }

// 复杂后缀
makeByRangeParams({ freeExpire_BY_RANGE_StartTime_EndTime: ['2026-01-01', '2026-12-31'] })
// => { freeExpireStartTime: '2026-01-01', freeExpireEndTime: '2026-12-31' }
```

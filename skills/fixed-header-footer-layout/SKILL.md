---
name: 'fixed-header-footer-layout'
description: '佈局二模式：固定頭部(header) + 可滾動主區域(main) + 固定底部(footer)。當需要創建彈窗/對話框/表單頁面時使用此佈局。'
---

# 佈局二：固定頭部 + 可滾動主區域 + 固定底部

## 佈局結構

```
┌──────────────────────────────┐
│  header（固定頂部，不滾動）    │  ← 標題欄、操作欄等
├──────────────────────────────┤
│                              │
│  main（可滾動區域）           │  ← 表單、表格等主要內容
│  overflow-auto               │
│                              │
├──────────────────────────────┤
│  footer（固定底部，不滾動）    │  ← 取消/確認等操作按鈕
└──────────────────────────────┘
```

## 核心模板代碼

```html
<div class="full-parent flex flex-col">
  <!-- header 區域：固定在頂部，不參與滾動 -->
  <div class="header">
    <!-- 標題、工具欄等 -->
  </div>

  <!-- main 區域：佔據剩餘空間，內容超出時滾動 -->
  <div class="flex-1 overflow-auto">
    <!-- 主要內容（表單、表格等） -->
  </div>

  <!-- footer 區域：固定在底部，不參與滾動 -->
  <div class="footer border-top">
    <!-- 操作按鈕 -->
  </div>
</div>
```

## 判斷規則

生成代碼時，按以下規則判斷內容屬於哪個區域：

| 區域       | 判斷規則                                             | 典型內容                                 |
| ---------- | ---------------------------------------------------- | ---------------------------------------- |
| **header** | 頁面標題、頂部操作欄（如批量操作按鈕、日期選擇器等） | `<h1>`、操作按鈕組、工具欄               |
| **main**   | 頁面的核心內容，數據量大時需要滾動                   | `<el-table>`、`<el-form>` 表單、列表數據 |
| **footer** | 固定在頁面底部的操作按鈕（取消、確認、重置等）       | `<ch-button>` 取消/確認                  |

## 與佈局一的區別

|          | 佈局一       | 佈局二                    |
| -------- | ------------ | ------------------------- |
| header   | 跟隨滾動     | **固定不滾動**            |
| main     | 可滾動       | 可滾動                    |
| footer   | 固定不滾動   | 固定不滾動                |
| 適用場景 | 內容少的彈窗 | header 需要始終可見的彈窗 |

## 使用示例

```html
<template>
  <div class="full-parent flex flex-col">
    <!-- header -->
    <h1 class="page-title">表單標題</h1>

    <!-- main -->
    <div class="flex-1 overflow-auto p-base">
      <el-form :model="form" label-width="120px">
        <!-- 表單項... -->
      </el-form>
    </div>

    <!-- footer -->
    <div class="flex items-center justify-center gap-base p-base border-top">
      <ch-button icon="ep:close" @click="emit('close')">取消</ch-button>
      <ch-button icon="ep:finished" type="primary" @click="onSubmit">確認</ch-button>
    </div>
  </div>
</template>
```

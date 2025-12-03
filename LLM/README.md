# ReactFlow (xyflow) LLM Documentation

這個目錄包含為 LLM 協作開發準備的 ReactFlow 文檔和使用範例。

## 目錄結構

```
LLM/
├── README.md                      # 本文件
├── 01-getting-started.md          # 快速入門指南
├── 02-core-concepts.md            # 核心概念
├── 03-components/                 # 組件文檔
│   ├── README.md
│   ├── core-components.md         # ReactFlow, ReactFlowProvider
│   ├── ui-components.md           # Background, Controls, Minimap, Panel
│   ├── edge-components.md         # BaseEdge, EdgeLabelRenderer, EdgeText, EdgeToolbar
│   ├── node-components.md         # Handle, NodeResizer, NodeToolbar, ViewportPortal
│   └── examples.md                # 組件使用範例
├── 04-hooks/                      # Hooks 文檔
│   ├── README.md
│   ├── state-hooks.md             # useNodes, useEdges, useNodesState, useEdgesState
│   ├── interaction-hooks.md       # useReactFlow, useConnection, useKeyPress
│   ├── utility-hooks.md           # useStore, useViewport, useNodeId
│   └── examples.md                # Hooks 使用範例
├── 05-types/                      # TypeScript 類型定義
│   ├── README.md
│   ├── core-types.md              # Node, Edge, Connection, Viewport
│   ├── event-types.md             # 各種事件處理器類型
│   ├── config-types.md            # 配置相關類型
│   └── utility-types.md           # 其他工具類型
├── 06-utils/                      # 工具函數
│   ├── README.md
│   ├── edge-utils.md              # addEdge, applyEdgeChanges, get*Path
│   ├── node-utils.md              # applyNodeChanges, getNodesBounds
│   └── examples.md                # 工具函數使用範例
├── 07-examples/                   # 完整使用範例
│   ├── README.md
│   ├── basic-flow.md              # 基礎流程圖
│   ├── custom-nodes.md            # 自定義節點
│   ├── custom-edges.md            # 自定義邊
│   ├── interaction-patterns.md    # 交互模式
│   ├── advanced-patterns.md       # 進階模式
│   └── dagre-layout.md            # Dagre 自動佈局範例
└── 08-best-practices.md           # 最佳實踐指南
```

## 如何使用這些文檔

### 對於 LLM
1. 先閱讀 `01-getting-started.md` 了解基礎概念
2. 根據開發需求查閱對應的組件、Hooks 或工具函數文檔
3. 參考 `07-examples/` 中的完整範例
4. 遵循 `08-best-practices.md` 中的最佳實踐

### 對於開發者
使用這些文檔作為 LLM 協作開發的參考資料，向 LLM 提供相關文檔段落以獲得更準確的代碼生成。

## 文檔更新

- 最後更新：2025-12-03
- ReactFlow 版本：參考官方文檔 https://reactflow.dev
- 來源：官方 API 文檔 + 項目實際範例代碼

## 快速參考

### 最常用的組件
- `<ReactFlow>` - 核心組件
- `<Background>` - 背景網格
- `<Controls>` - 縮放控制
- `<MiniMap>` - 小地圖
- `<Panel>` - 自定義面板

### 最常用的 Hooks
- `useReactFlow()` - 訪問 ReactFlow 實例
- `useNodesState()` - 節點狀態管理
- `useEdgesState()` - 邊狀態管理
- `useConnection()` - 連接狀態

### 最常用的工具函數
- `addEdge()` - 添加邊
- `applyNodeChanges()` - 應用節點變更
- `applyEdgeChanges()` - 應用邊變更

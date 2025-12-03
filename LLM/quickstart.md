# ReactFlow 快速開始指南

本指南幫助您快速上手 ReactFlow，包含基本設定和常見使用模式。

## 📦 安裝

```bash
npm install @xyflow/react

# 或使用 yarn
yarn add @xyflow/react

# 或使用 pnpm
pnpm add @xyflow/react
```

## 🚀 基礎設置

### 1. 最簡單的流程圖

```tsx
import { ReactFlow } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  { id: '2', position: { x: 0, y: 100 }, data: { label: 'Node 2' } },
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2' },
];

function Flow() {
  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow nodes={initialNodes} edges={initialEdges} />
    </div>
  );
}

export default Flow;
```

**關鍵點:**
- 必須引入樣式: `import '@xyflow/react/dist/style.css'`
- 父容器必須有明確的寬高
- 節點必須有 `id`, `position`, `data`
- 邊必須有 `id`, `source`, `target`

### 2. 受控流程圖（推薦）

```tsx
import { useState, useCallback } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  addEdge,
  Controls,
  Background
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

function Flow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  const onConnect = useCallback(
    (params) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
      >
        <Controls />
        <Background />
      </ReactFlow>
    </div>
  );
}
```

**關鍵點:**
- 使用 `useNodesState` 和 `useEdgesState` 管理狀態
- `onNodesChange` 處理拖動、選擇等變更
- `onEdgesChange` 處理邊的變更
- `onConnect` 處理新連接
- 添加 `<Controls />` 提供縮放、適配視圖等控制
- 添加 `<Background />` 提供網格背景

## 📝 常見使用模式

### 3. 自定義節點

```tsx
import { Handle, Position } from '@xyflow/react';

function CustomNode({ data }) {
  return (
    <div style={{
      padding: 10,
      border: '1px solid #ddd',
      borderRadius: 5,
      background: 'white'
    }}>
      <Handle type="target" position={Position.Top} />
      <div>{data.label}</div>
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}

// 在 ReactFlow 中使用
const nodeTypes = {
  custom: CustomNode,
};

function Flow() {
  const nodes = [
    {
      id: '1',
      type: 'custom',  // 指定自定義類型
      position: { x: 0, y: 0 },
      data: { label: 'Custom Node' }
    },
  ];

  return (
    <ReactFlow
      nodes={nodes}
      nodeTypes={nodeTypes}  // 註冊自定義節點
    />
  );
}
```

**關鍵點:**
- 自定義節點必須包含 `<Handle />` 組件來定義連接點
- 使用 `nodeTypes` prop 註冊自定義節點
- `type` 屬性對應 `nodeTypes` 的鍵名

### 4. 添加和刪除節點/邊

```tsx
import { useCallback } from 'react';
import { useReactFlow } from '@xyflow/react';

function FlowWithControls() {
  const { setNodes, setEdges } = useReactFlow();

  // 添加節點
  const addNode = useCallback(() => {
    const newNode = {
      id: `${Date.now()}`,
      position: { x: Math.random() * 400, y: Math.random() * 400 },
      data: { label: 'New Node' },
    };
    setNodes((nds) => [...nds, newNode]);
  }, [setNodes]);

  // 刪除選中的元素
  const deleteSelected = useCallback(() => {
    setNodes((nds) => nds.filter((node) => !node.selected));
    setEdges((eds) => eds.filter((edge) => !edge.selected));
  }, [setNodes, setEdges]);

  return (
    <>
      <button onClick={addNode}>添加節點</button>
      <button onClick={deleteSelected}>刪除選中</button>
      {/* ReactFlow 組件 */}
    </>
  );
}

// 必須在 ReactFlowProvider 中使用
import { ReactFlowProvider } from '@xyflow/react';

function App() {
  return (
    <ReactFlowProvider>
      <FlowWithControls />
    </ReactFlowProvider>
  );
}
```

### 5. 保存和恢復流程圖

```tsx
import { useCallback } from 'react';
import { useReactFlow } from '@xyflow/react';

function SaveRestore() {
  const { toObject, setNodes, setEdges, setViewport } = useReactFlow();

  // 保存到 localStorage
  const onSave = useCallback(() => {
    const flow = toObject();
    localStorage.setItem('flow', JSON.stringify(flow));
  }, [toObject]);

  // 從 localStorage 恢復
  const onRestore = useCallback(() => {
    const flow = JSON.parse(localStorage.getItem('flow'));
    if (flow) {
      setNodes(flow.nodes || []);
      setEdges(flow.edges || []);
      setViewport(flow.viewport || { x: 0, y: 0, zoom: 1 });
    }
  }, [setNodes, setEdges, setViewport]);

  return (
    <>
      <button onClick={onSave}>保存</button>
      <button onClick={onRestore}>恢復</button>
    </>
  );
}
```

### 6. 連接驗證

```tsx
import { useCallback } from 'react';

function FlowWithValidation() {
  // 自定義連接驗證
  const isValidConnection = useCallback((connection) => {
    // 不允許自連接
    if (connection.source === connection.target) {
      return false;
    }

    // 可以添加更多規則
    return true;
  }, []);

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      isValidConnection={isValidConnection}
      onConnect={onConnect}
    />
  );
}
```

### 7. 事件處理

```tsx
function FlowWithEvents() {
  // 節點點擊
  const onNodeClick = useCallback((event, node) => {
    console.log('點擊節點:', node);
  }, []);

  // 節點拖動
  const onNodeDrag = useCallback((event, node) => {
    console.log('拖動節點:', node);
  }, []);

  // 邊點擊
  const onEdgeClick = useCallback((event, edge) => {
    console.log('點擊邊:', edge);
  }, []);

  // 畫布點擊
  const onPaneClick = useCallback((event) => {
    console.log('點擊畫布');
  }, []);

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onNodeClick={onNodeClick}
      onNodeDrag={onNodeDrag}
      onEdgeClick={onEdgeClick}
      onPaneClick={onPaneClick}
    />
  );
}
```

## 🎨 常用配置

### 8. 樣式和主題

```tsx
<ReactFlow
  nodes={nodes}
  edges={edges}
  // 深色模式
  colorMode="dark"

  // 自定義樣式
  style={{ background: '#f5f5f5' }}

  // 默認邊樣式
  defaultEdgeOptions={{
    animated: true,
    style: { stroke: '#ff0000', strokeWidth: 2 },
  }}
/>
```

### 9. 交互配置

```tsx
<ReactFlow
  nodes={nodes}
  edges={edges}
  // 禁用拖動
  nodesDraggable={false}

  // 禁用節點連接
  nodesConnectable={false}

  // 禁用縮放
  zoomOnScroll={false}

  // 禁用平移
  panOnDrag={false}

  // 僅選擇模式
  selectionMode="full"

  // 捕捉網格
  snapToGrid={true}
  snapGrid={[15, 15]}
/>
```

### 10. 添加 UI 組件

```tsx
import {
  ReactFlow,
  Controls,
  Background,
  MiniMap,
  Panel
} from '@xyflow/react';

function FlowWithUI() {
  return (
    <ReactFlow nodes={nodes} edges={edges}>
      {/* 控制按鈕 */}
      <Controls />

      {/* 背景網格 */}
      <Background variant="dots" gap={12} size={1} />

      {/* 小地圖 */}
      <MiniMap />

      {/* 自定義面板 */}
      <Panel position="top-left">
        <h3>我的流程圖</h3>
      </Panel>
    </ReactFlow>
  );
}
```

## 💡 重要提示

### TypeScript 支持

```tsx
import type { Node, Edge } from '@xyflow/react';

// 定義自定義數據類型
type CustomNodeData = {
  label: string;
  value?: number;
};

const nodes: Node<CustomNodeData>[] = [
  {
    id: '1',
    position: { x: 0, y: 0 },
    data: { label: 'Node 1', value: 42 }
  },
];
```

### 性能優化

1. **使用 useCallback 包裹事件處理器**
   ```tsx
   const onConnect = useCallback((params) => {
     setEdges((eds) => addEdge(params, eds));
   }, [setEdges]);
   ```

2. **避免內聯對象**
   ```tsx
   // ❌ 不好
   <ReactFlow defaultEdgeOptions={{ animated: true }} />

   // ✅ 好
   const defaultEdgeOptions = { animated: true };
   <ReactFlow defaultEdgeOptions={defaultEdgeOptions} />
   ```

3. **使用 nodeTypes 和 edgeTypes 常量**
   ```tsx
   // 在組件外部定義
   const nodeTypes = {
     custom: CustomNode,
   };
   ```

### 常見問題

1. **節點不顯示?**
   - 檢查是否引入了 CSS
   - 檢查父容器是否有寬高
   - 檢查節點位置是否在視口內

2. **無法拖動節點?**
   - 確保設置了 `onNodesChange`
   - 檢查 `nodesDraggable` 是否為 true

3. **無法創建連接?**
   - 確保設置了 `onConnect`
   - 檢查節點是否有 `<Handle />` 組件
   - 檢查 `nodesConnectable` 是否為 true

## 📚 下一步

- 查看 [components/](./components/) 了解所有組件
- 查看 [hooks/](./hooks/) 了解所有 Hooks
- 查看 [examples/](./examples/) 學習實際範例
- 查看 [best-practices.md](./best-practices.md) 了解最佳實踐

## 🔗 相關資源

- [官方文檔](https://reactflow.dev/)
- [官方示例](https://reactflow.dev/examples)
- [GitHub](https://github.com/xyflow/xyflow)

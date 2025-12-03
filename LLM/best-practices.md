# ReactFlow 最佳實踐指南

本指南整理了使用 ReactFlow 開發時的最佳實踐、常見模式和推薦做法。

## 📋 目錄

1. [狀態管理](#狀態管理)
2. [性能優化](#性能優化)
3. [TypeScript 使用](#typescript-使用)
4. [自定義組件](#自定義組件)
5. [事件處理](#事件處理)
6. [布局和樣式](#布局和樣式)
7. [常見陷阱](#常見陷阱)
8. [調試技巧](#調試技巧)

## 狀態管理

### ✅ 推薦：使用受控組件

```tsx
import { useNodesState, useEdgesState } from '@xyflow/react';

function Flow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onNodesChange={onNodesChange}
      onEdgesChange={onEdgesChange}
    />
  );
}
```

**為什麼？**
- 完全控制節點和邊的狀態
- 容易集成其他狀態管理庫（Redux, Zustand 等）
- 便於實現撤銷/重做功能

### ❌ 避免：僅使用 defaultNodes

```tsx
// 不推薦 - 無法響應式更新
<ReactFlow defaultNodes={nodes} defaultEdges={edges} />
```

### 狀態更新最佳實踐

```tsx
// ✅ 好 - 使用函數式更新
setNodes((nds) => nds.map((node) =>
  node.id === '1'
    ? { ...node, data: { ...node.data, label: 'Updated' } }
    : node
));

// ❌ 不好 - 直接修改狀態
nodes[0].data.label = 'Updated';
setNodes(nodes);

// ✅ 好 - 使用 applyNodeChanges
import { applyNodeChanges } from '@xyflow/react';

setNodes((nds) => applyNodeChanges(changes, nds));
```

## 性能優化

### 1. Memoization（記憶化）

```tsx
import { useMemo, useCallback } from 'react';

function Flow() {
  // ✅ 使用 useMemo 緩存對象
  const nodeTypes = useMemo(() => ({
    custom: CustomNode,
    special: SpecialNode,
  }), []);

  const defaultEdgeOptions = useMemo(() => ({
    animated: true,
    style: { strokeWidth: 2 },
  }), []);

  // ✅ 使用 useCallback 緩存函數
  const onConnect = useCallback((params) => {
    setEdges((eds) => addEdge(params, eds));
  }, [setEdges]);

  return (
    <ReactFlow
      nodeTypes={nodeTypes}
      defaultEdgeOptions={defaultEdgeOptions}
      onConnect={onConnect}
    />
  );
}
```

### 2. 避免不必要的重渲染

```tsx
// ❌ 不好 - 每次渲染都創建新對象
<ReactFlow
  nodeTypes={{ custom: CustomNode }}
  defaultEdgeOptions={{ animated: true }}
/>

// ✅ 好 - 在組件外部定義或使用 useMemo
const nodeTypes = { custom: CustomNode };
const defaultEdgeOptions = { animated: true };

<ReactFlow
  nodeTypes={nodeTypes}
  defaultEdgeOptions={defaultEdgeOptions}
/>
```

### 3. 大量節點時的優化

```tsx
// 使用虛擬化（僅渲染可見節點）
<ReactFlow
  nodes={nodes}
  edges={edges}
  // 啟用節點虛擬化
  nodeExtent={[
    [0, 0],
    [1000, 1000],
  ]}
  // 減少渲染頻率
  fitViewOptions={{ padding: 0.2 }}
/>

// 使用 elevateNodesOnSelect={false} 避免重新排序
<ReactFlow elevateNodesOnSelect={false} />
```

### 4. 選擇器優化（Selector）

```tsx
import { useStore } from '@xyflow/react';
import { shallow } from 'zustand/shallow';

// ✅ 好 - 僅訂閱需要的狀態
const nodeCount = useStore((state) => state.nodes.length);

// ✅ 好 - 使用 shallow 比較
const { nodes, edges } = useStore(
  (state) => ({ nodes: state.nodes, edges: state.edges }),
  shallow
);

// ❌ 不好 - 訂閱整個狀態
const state = useStore((state) => state);
```

## TypeScript 使用

### 1. 定義自定義數據類型

```tsx
import type { Node, Edge, NodeProps } from '@xyflow/react';

// 定義節點數據類型
type CustomNodeData = {
  label: string;
  value: number;
  status: 'active' | 'inactive';
};

// 使用泛型
const nodes: Node<CustomNodeData>[] = [
  {
    id: '1',
    type: 'custom',
    position: { x: 0, y: 0 },
    data: {
      label: 'Node 1',
      value: 42,
      status: 'active'
    },
  },
];

// 自定義節點組件
function CustomNode({ data }: NodeProps<CustomNodeData>) {
  return (
    <div>
      <div>{data.label}</div>
      <div>Value: {data.value}</div>
      <div>Status: {data.status}</div>
    </div>
  );
}
```

### 2. 類型安全的事件處理

```tsx
import type {
  NodeMouseHandler,
  EdgeMouseHandler,
  OnConnect
} from '@xyflow/react';

const onNodeClick: NodeMouseHandler = (event, node) => {
  console.log('Clicked node:', node);
};

const onEdgeClick: EdgeMouseHandler = (event, edge) => {
  console.log('Clicked edge:', edge);
};

const onConnect: OnConnect = (connection) => {
  console.log('New connection:', connection);
};
```

### 3. 使用類型斷言

```tsx
import type { Node } from '@xyflow/react';

// 類型守衛
function isCustomNode(node: Node): node is Node<CustomNodeData> {
  return node.type === 'custom';
}

// 使用
nodes.forEach((node) => {
  if (isCustomNode(node)) {
    // TypeScript 知道這裡 node.data 是 CustomNodeData
    console.log(node.data.value);
  }
});
```

## 自定義組件

### 1. 自定義節點最佳實踐

```tsx
import { memo } from 'react';
import { Handle, Position, NodeProps } from '@xyflow/react';

// ✅ 使用 memo 優化性能
const CustomNode = memo(({ data, selected }: NodeProps<CustomNodeData>) => {
  return (
    <div className={selected ? 'selected' : ''}>
      {/* 至少需要一個 source handle */}
      <Handle type="source" position={Position.Bottom} />

      {/* 至少需要一個 target handle */}
      <Handle type="target" position={Position.Top} />

      <div>{data.label}</div>
    </div>
  );
});

CustomNode.displayName = 'CustomNode';
```

### 2. 多個 Handle 的管理

```tsx
function MultiHandleNode({ data }: NodeProps) {
  return (
    <div>
      {/* 使用 id 區分不同的 handle */}
      <Handle
        type="target"
        position={Position.Top}
        id="a"
        style={{ left: '25%' }}
      />
      <Handle
        type="target"
        position={Position.Top}
        id="b"
        style={{ left: '75%' }}
      />

      <div>{data.label}</div>

      <Handle
        type="source"
        position={Position.Bottom}
        id="c"
      />
    </div>
  );
}
```

### 3. 自定義邊最佳實踐

```tsx
import {
  BaseEdge,
  EdgeProps,
  getStraightPath
} from '@xyflow/react';

function CustomEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  data,
}: EdgeProps) {
  const [edgePath, labelX, labelY] = getStraightPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      {/* 添加自定義標籤 */}
      <text
        x={labelX}
        y={labelY}
        className="edge-label"
      >
        {data?.label}
      </text>
    </>
  );
}
```

## 事件處理

### 1. 避免無限重渲染

```tsx
// ❌ 不好 - 每次渲染都創建新函數
<ReactFlow
  onNodeClick={(event, node) => console.log(node)}
/>

// ✅ 好 - 使用 useCallback
const onNodeClick = useCallback((event, node) => {
  console.log(node);
}, []);

<ReactFlow onNodeClick={onNodeClick} />
```

### 2. 處理多個事件

```tsx
function Flow() {
  const handleNodeClick = useCallback((event, node) => {
    // 防止事件冒泡
    event.stopPropagation();

    // 處理點擊
    console.log('Node clicked:', node);
  }, []);

  const handlePaneClick = useCallback((event) => {
    // 點擊空白處時取消選擇
    console.log('Pane clicked');
  }, []);

  return (
    <ReactFlow
      onNodeClick={handleNodeClick}
      onPaneClick={handlePaneClick}
    />
  );
}
```

### 3. 連接驗證

```tsx
import type { Connection, Edge } from '@xyflow/react';

const isValidConnection = useCallback(
  (connection: Connection) => {
    // 不允許自連接
    if (connection.source === connection.target) {
      return false;
    }

    // 檢查是否已存在相同連接
    const exists = edges.some(
      (edge) =>
        edge.source === connection.source &&
        edge.target === connection.target &&
        edge.sourceHandle === connection.sourceHandle &&
        edge.targetHandle === connection.targetHandle
    );

    return !exists;
  },
  [edges]
);

<ReactFlow isValidConnection={isValidConnection} />
```

## 布局和樣式

### 1. 響應式容器

```tsx
// ✅ 好 - 使用 flexbox
<div style={{
  width: '100%',
  height: '100vh',
  display: 'flex'
}}>
  <ReactFlow />
</div>

// ✅ 好 - 使用 CSS Grid
<div style={{
  display: 'grid',
  gridTemplateRows: '1fr',
  height: '100vh'
}}>
  <ReactFlow />
</div>
```

### 2. 自定義樣式

```tsx
// 使用 CSS 模塊
import styles from './flow.module.css';

<ReactFlow className={styles.flow} />

// 或使用行內樣式
<ReactFlow
  style={{
    background: '#f5f5f5',
    borderRadius: '8px',
  }}
/>
```

### 3. 主題切換

```tsx
import { useState } from 'react';
import type { ColorMode } from '@xyflow/react';

function ThemedFlow() {
  const [colorMode, setColorMode] = useState<ColorMode>('light');

  return (
    <>
      <button onClick={() => setColorMode(colorMode === 'light' ? 'dark' : 'light')}>
        切換主題
      </button>
      <ReactFlow colorMode={colorMode} />
    </>
  );
}
```

## 常見陷阱

### 1. 忘記引入 CSS

```tsx
// ❌ 忘記這行會導致樣式丟失
import '@xyflow/react/dist/style.css';
```

### 2. 容器沒有高度

```tsx
// ❌ 不好 - 容器沒有高度
<div>
  <ReactFlow />
</div>

// ✅ 好 - 明確設置高度
<div style={{ height: '500px' }}>
  <ReactFlow />
</div>
```

### 3. 在錯誤的地方使用 useReactFlow

```tsx
// ❌ 錯誤 - 沒有 ReactFlowProvider
function App() {
  const { fitView } = useReactFlow(); // 會報錯

  return <ReactFlow />;
}

// ✅ 正確 - 使用 ReactFlowProvider
import { ReactFlowProvider } from '@xyflow/react';

function FlowWithProvider() {
  return (
    <ReactFlowProvider>
      <FlowComponent />
    </ReactFlowProvider>
  );
}

function FlowComponent() {
  const { fitView } = useReactFlow(); // 正常工作

  return <ReactFlow />;
}
```

### 4. 直接修改狀態

```tsx
// ❌ 錯誤 - 直接修改
nodes[0].position = { x: 100, y: 100 };
setNodes(nodes);

// ✅ 正確 - 創建新對象
setNodes((nds) =>
  nds.map((node) =>
    node.id === '0'
      ? { ...node, position: { x: 100, y: 100 } }
      : node
  )
);
```

### 5. Handle 位置問題

```tsx
// ❌ 不好 - Handle 在自定義節點外部
function CustomNode() {
  return <div>Content</div>;
}

// ✅ 好 - Handle 在自定義節點內部
function CustomNode() {
  return (
    <div>
      <Handle type="target" position={Position.Top} />
      <div>Content</div>
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}
```

## 調試技巧

### 1. 啟用調試模式

```tsx
<ReactFlow
  onInit={(instance) => {
    console.log('ReactFlow instance:', instance);
    console.log('Nodes:', instance.getNodes());
    console.log('Edges:', instance.getEdges());
  }}
/>
```

### 2. 監聽所有變更

```tsx
const onNodesChange = useCallback((changes) => {
  console.log('Node changes:', changes);
  setNodes((nds) => applyNodeChanges(changes, nds));
}, []);

const onEdgesChange = useCallback((changes) => {
  console.log('Edge changes:', changes);
  setEdges((eds) => applyEdgeChanges(changes, eds));
}, []);
```

### 3. 檢查連接問題

```tsx
const onConnectStart = useCallback((event, params) => {
  console.log('Connection started:', params);
}, []);

const onConnectEnd = useCallback((event) => {
  console.log('Connection ended');
}, []);

<ReactFlow
  onConnectStart={onConnectStart}
  onConnectEnd={onConnectEnd}
/>
```

### 4. 使用 React DevTools

- 安裝 React DevTools 瀏覽器擴展
- 檢查組件樹和 props
- 使用 Profiler 分析性能

## 推薦的項目結構

```
src/
├── components/
│   ├── Flow/
│   │   ├── index.tsx
│   │   ├── Flow.tsx
│   │   └── Flow.module.css
│   ├── nodes/
│   │   ├── CustomNode.tsx
│   │   ├── SpecialNode.tsx
│   │   └── index.ts
│   └── edges/
│       ├── CustomEdge.tsx
│       └── index.ts
├── hooks/
│   ├── useFlowState.ts
│   └── useFlowHelpers.ts
├── types/
│   └── flow.types.ts
└── utils/
    ├── flowHelpers.ts
    └── layoutHelpers.ts
```

## 總結檢查清單

在開發 ReactFlow 應用時，確保：

- ✅ 引入了 CSS 樣式
- ✅ 容器有明確的寬高
- ✅ 使用受控組件模式
- ✅ 使用 `useCallback` 和 `useMemo` 優化性能
- ✅ 正確使用 TypeScript 類型
- ✅ 自定義節點包含 Handle 組件
- ✅ 在 ReactFlowProvider 內使用 useReactFlow
- ✅ 不直接修改狀態
- ✅ 處理邊界情況和錯誤

## 相關資源

- [快速開始](./quickstart.md)
- [組件文檔](./components/)
- [Hooks 文檔](./hooks/)
- [範例代碼](./examples/)
- [官方文檔](https://reactflow.dev/)

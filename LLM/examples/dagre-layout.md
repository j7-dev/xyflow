# Dagre 自動佈局範例

Dagre 是一個專門用於有向圖自動佈局的 JavaScript 函式庫，非常適合與 React Flow 整合使用。

## 官方文檔

- **官方 Wiki**: https://github.com/dagrejs/dagre/wiki
- **npm 套件**: `@dagrejs/dagre`
- **許可證**: MIT

## 快速開始

### 安裝

```bash
npm install @dagrejs/dagre
```

### 基本用法

```typescript
import dagre from 'dagre';
import { Position } from '@xyflow/react';

// 1. 創建 Dagre 圖實例
const dagreGraph = new dagre.graphlib.Graph();
dagreGraph.setDefaultEdgeLabel(() => ({}));

// 2. 佈局函數
const onLayout = (direction: string) => {
  const isHorizontal = direction === 'LR';

  // 設置圖形佈局方向
  dagreGraph.setGraph({ rankdir: direction });

  // 設置節點尺寸
  nodes.forEach((node) => {
    dagreGraph.setNode(node.id, { width: 150, height: 50 });
  });

  // 添加邊
  edges.forEach((edge) => {
    dagreGraph.setEdge(edge.source, edge.target);
  });

  // 執行佈局計算
  dagre.layout(dagreGraph);

  // 應用計算出的位置到 React Flow 節點
  const layoutedNodes = nodes.map((node) => {
    const nodeWithPosition = dagreGraph.node(node.id);

    return {
      ...node,
      targetPosition: isHorizontal ? Position.Left : Position.Top,
      sourcePosition: isHorizontal ? Position.Right : Position.Bottom,
      position: {
        x: nodeWithPosition.x,
        y: nodeWithPosition.y,
      },
    };
  });

  setNodes(layoutedNodes);
};
```

## 完整範例（來自 xyflow 項目）

```typescript
import { useCallback } from 'react';
import dagre from 'dagre';
import {
  ReactFlow,
  Controls,
  ReactFlowProvider,
  addEdge,
  Connection,
  CoordinateExtent,
  Position,
  useNodesState,
  useEdgesState,
  MarkerType,
  EdgeMarker,
  Panel,
  useReactFlow,
} from '@xyflow/react';

import initialItems from './initial-elements';
import styles from './layouting.module.css';

// 創建 Dagre 圖實例（組件外部，只需創建一次）
const dagreGraph = new dagre.graphlib.Graph();
dagreGraph.setDefaultEdgeLabel(() => ({}));

const nodeExtent: CoordinateExtent = [
  [0, 0],
  [1000, 1000],
];

const LayoutFlow = () => {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialItems.nodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialItems.edges);
  const { fitView } = useReactFlow();

  const onConnect = useCallback(
    (connection: Connection) => {
      setEdges((eds) => addEdge(connection, eds));
    },
    [setEdges]
  );

  // 佈局函數 - 支持垂直 (TB) 和水平 (LR) 佈局
  const onLayout = (direction: string) => {
    const isHorizontal = direction === 'LR';
    dagreGraph.setGraph({ rankdir: direction });

    nodes.forEach((node) => {
      dagreGraph.setNode(node.id, { width: 150, height: 50 });
    });

    edges.forEach((edge) => {
      dagreGraph.setEdge(edge.source, edge.target);
    });

    dagre.layout(dagreGraph);

    const layoutedNodes = nodes.map((node) => {
      const nodeWithPosition = dagreGraph.node(node.id);

      return {
        ...node,
        targetPosition: isHorizontal ? Position.Left : Position.Top,
        sourcePosition: isHorizontal ? Position.Right : Position.Bottom,
        position: {
          x: nodeWithPosition.x,
          y: nodeWithPosition.y,
        },
      };
    });

    setNodes(layoutedNodes);
  };

  return (
    <div className={styles.layoutflow}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onConnect={onConnect}
        nodeExtent={nodeExtent}
        onInit={() => onLayout('TB')}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
      >
        <Controls />
      </ReactFlow>
      <Panel position="top-right">
        <button onClick={() => onLayout('TB')}>垂直佈局</button>
        <button onClick={() => onLayout('LR')}>水平佈局</button>
        <button onClick={() => fitView()}>適應視圖</button>
      </Panel>
    </div>
  );
};

export default () => (
  <ReactFlowProvider>
    <LayoutFlow />
  </ReactFlowProvider>
);
```

## 配置選項

Dagre 提供多種配置選項來自定義佈局行為：

### 圖形級別配置（Graph Level）

通過 `dagreGraph.setGraph()` 設置：

```typescript
dagreGraph.setGraph({
  rankdir: 'TB',      // 佈局方向：TB(上到下), BT(下到上), LR(左到右), RL(右到左)
  align: 'UL',        // 對齊方式：UL, UR, DL, DR
  nodesep: 50,        // 節點之間的水平間距（像素）
  edgesep: 10,        // 邊之間的水平間距（像素）
  ranksep: 50,        // 層級之間的垂直間距（像素）
  marginx: 0,         // 圖形左右邊距（像素）
  marginy: 0,         // 圖形上下邊距（像素）
  acyclicer: 'greedy', // 循環消除算法：greedy 或 undefined
  ranker: 'network-simplex' // 排名算法：network-simplex, tight-tree, longest-path
});
```

### 節點級別配置（Node Level）

通過 `dagreGraph.setNode()` 設置：

```typescript
dagreGraph.setNode(nodeId, {
  width: 150,   // 節點寬度（像素）
  height: 50,   // 節點高度（像素）
  // 可選：label, class 等其他自定義屬性
});
```

### 邊級別配置（Edge Level）

通過 `dagreGraph.setEdge()` 設置：

```typescript
dagreGraph.setEdge(sourceId, targetId, {
  minlen: 1,        // 源節點和目標節點之間保持的最小層級數
  weight: 1,        // 邊的權重（權重越高，邊越短越直）
  width: 0,         // 邊標籤的寬度（像素）
  height: 0,        // 邊標籤的高度（像素）
  labelpos: 'r',    // 標籤位置：l(左), c(中), r(右)
  labeloffset: 10   // 標籤偏移量（像素）
});
```

## 輸出格式

執行 `dagre.layout(g)` 後，圖形會被更新以下屬性：

### 圖形屬性
- `graph.width` - 整個圖形的寬度
- `graph.height` - 整個圖形的高度

### 節點屬性
- `node.x` - 節點中心的 x 座標
- `node.y` - 節點中心的 y 座標

### 邊屬性
- `edge.points` - 邊的控制點陣列 `{ x, y }[]`
- `edge.x` - 邊標籤中心的 x 座標
- `edge.y` - 邊標籤中心的 y 座標

## 使用示例

### 基本垂直佈局

```typescript
// 創建簡單的垂直佈局
const dagreGraph = new dagre.graphlib.Graph();
dagreGraph.setDefaultEdgeLabel(() => ({}));
dagreGraph.setGraph({ rankdir: 'TB' });

// 添加節點
dagreGraph.setNode("node1", { width: 150, height: 50 });
dagreGraph.setNode("node2", { width: 150, height: 50 });
dagreGraph.setNode("node3", { width: 150, height: 50 });

// 添加邊
dagreGraph.setEdge("node1", "node2");
dagreGraph.setEdge("node2", "node3");

// 計算佈局
dagre.layout(dagreGraph);

// 獲取結果
const node1Position = dagreGraph.node("node1");
console.log(node1Position); // { x: 75, y: 25, width: 150, height: 50 }
```

### 水平佈局

```typescript
// 改為水平佈局只需更改 rankdir
dagreGraph.setGraph({ rankdir: 'LR' });
dagre.layout(dagreGraph);
```

### 自定義間距

```typescript
// 增加節點間距以獲得更寬鬆的佈局
dagreGraph.setGraph({
  rankdir: 'TB',
  nodesep: 100,  // 水平間距增加
  ranksep: 100   // 垂直間距增加
});
```

### 設置邊的權重

```typescript
// 為重要的邊設置更高的權重，使其更直
dagreGraph.setEdge("node1", "node2", { weight: 2 });
dagreGraph.setEdge("node2", "node3", { weight: 1 });
```

## 最佳實踐

### 1. 重用 Dagre 圖實例

```typescript
// ✅ 好：在組件外部創建一次
const dagreGraph = new dagre.graphlib.Graph();
dagreGraph.setDefaultEdgeLabel(() => ({}));

const MyComponent = () => {
  // 使用 dagreGraph...
};

// ❌ 避免：每次渲染都創建新實例
const MyComponent = () => {
  const dagreGraph = new dagre.graphlib.Graph(); // 效率低
};
```

### 2. 根據佈局方向設置節點的連接點位置

```typescript
const isHorizontal = direction === 'LR';

const layoutedNodes = nodes.map((node) => {
  const nodeWithPosition = dagreGraph.node(node.id);

  return {
    ...node,
    // 水平佈局時從右側出發，左側接收
    targetPosition: isHorizontal ? Position.Left : Position.Top,
    sourcePosition: isHorizontal ? Position.Right : Position.Bottom,
    position: {
      x: nodeWithPosition.x,
      y: nodeWithPosition.y,
    },
  };
});
```

### 3. 在初始化時執行佈局

```typescript
<ReactFlow
  nodes={nodes}
  edges={edges}
  onInit={() => onLayout('TB')}  // 初始化時自動佈局
  // ...其他屬性
/>
```

### 4. 佈局後調用 fitView

```typescript
const onLayout = (direction: string) => {
  // ... 執行佈局 ...

  setNodes(layoutedNodes);

  // 可選：佈局完成後自動適應視圖
  window.requestAnimationFrame(() => {
    fitView({ padding: 0.2 });
  });
};
```

### 5. 動態節點尺寸

如果節點尺寸不同，確保正確設置每個節點的寬高：

```typescript
nodes.forEach((node) => {
  // 根據節點的實際內容計算尺寸
  const width = node.data.label.length * 10 + 20; // 示例
  const height = 50;

  dagreGraph.setNode(node.id, { width, height });
});
```

## 常見用例

### 1. 層次圖（Hierarchical Diagram）
```typescript
dagreGraph.setGraph({ rankdir: 'TB', ranksep: 80 });
```

### 2. 流程圖（Flow Diagram）
```typescript
dagreGraph.setGraph({
  rankdir: 'LR',
  nodesep: 60,
  ranksep: 80
});
```

### 3. 決策樹（Decision Tree）
```typescript
dagreGraph.setGraph({
  rankdir: 'TB',
  align: 'UL',
  ranksep: 100
});
```

### 4. 組織架構圖（Org Chart）
```typescript
dagreGraph.setGraph({
  rankdir: 'TB',
  nodesep: 40,
  ranksep: 60,
  align: 'UL'
});
```

## 與 React Flow 整合的完整工作流程

1. **創建 Dagre 圖實例**（組件外部）
2. **設置圖形配置**（方向、間距等）
3. **添加所有節點**（包含尺寸信息）
4. **添加所有邊**
5. **執行佈局計算** `dagre.layout(dagreGraph)`
6. **提取計算結果**並更新 React Flow 節點
7. **（可選）調用 fitView**適應視圖

## 注意事項

- Dagre 只負責計算佈局，不負責渲染
- 節點的 position 為節點**中心**座標，而非左上角
- 每次更改圖結構後需要重新調用 `dagre.layout()`
- 邊的 points 包含完整路徑的所有控制點
- 使用 `setDefaultEdgeLabel` 可以避免每次都要為邊設置標籤

## 相關資源

- **Dagre GitHub**: https://github.com/dagrejs/dagre
- **Dagre Wiki**: https://github.com/dagrejs/dagre/wiki
- **Graphlib API**: https://github.com/dagrejs/graphlib/wiki/API-Reference
- **React Flow 官方文檔**: https://reactflow.dev/
- **xyflow 項目範例**: `examples/react/src/examples/Layouting/`

## 替代方案

如果 Dagre 不符合需求，可以考慮：

- **D3-hierarchy** - 用於樹狀結構
- **Cytoscape.js** - 功能更豐富的圖形庫
- **ELK (Eclipse Layout Kernel)** - 更多佈局算法選擇
- **Graphviz** - 伺服器端佈局（非客戶端）

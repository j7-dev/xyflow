# React Flow Utils API 參考文檔

本文檔包含 React Flow 所有工具函數的完整 API 說明、使用範例和最佳實踐。

---

## 目錄

1. [addEdge()](#addedge) - 添加新邊到邊陣列
2. [applyEdgeChanges()](#applyedgechanges) - 應用邊的變更
3. [applyNodeChanges()](#applynodechanges) - 應用節點的變更
4. [getBezierPath()](#getbezierpath) - 獲取貝塞爾曲線路徑
5. [getConnectedEdges()](#getconnectededges) - 獲取連接的邊
6. [getIncomers()](#getincomers) - 獲取輸入節點
7. [getNodesBounds()](#getnodesbounds) - 獲取節點邊界
8. [getOutgoers()](#getoutgoers) - 獲取輸出節點
9. [getSimpleBezierPath()](#getsimplebezierpath) - 獲取簡單貝塞爾路徑
10. [getSmoothStepPath()](#getsmoothsteppath) - 獲取平滑階梯路徑
11. [getStraightPath()](#getstraightpath) - 獲取直線路徑
12. [getViewportForBounds()](#getviewportforbounds) - 為邊界獲取視口
13. [isEdge()](#isedge) - 檢查是否為邊
14. [isNode()](#isnode) - 檢查是否為節點
15. [reconnectEdge()](#reconnectedge) - 重新連接邊

---

## addEdge()

### 用途
`addEdge()` 是一個便利函數，用於將新的 Edge 添加到邊陣列中。它會執行驗證，確保不會添加無效或重複的邊。

### 函數簽名

```typescript
function addEdge(
  edgeParams: EdgeType | Connection,
  edges: EdgeType[]
): EdgeType[]
```

### 參數

| 參數         | 類型                     | 說明                        |
| ------------ | ------------------------ | --------------------------- |
| `edgeParams` | `EdgeType \| Connection` | 要添加的 Edge 或 Connection |
| `edges`      | `EdgeType[]`             | 當前所有邊的陣列            |

### 返回值

**類型**: `EdgeType[]`

返回一個新的邊陣列，包含新添加的邊。

### 使用範例

```typescript
import { useCallback } from 'react';
import {
  ReactFlow,
  addEdge,
  useNodesState,
  useEdgesState,
} from '@xyflow/react';

export default function Flow() {
  const [nodes, setNodes, onNodesChange] = useNodesState([]);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);

  const onConnect = useCallback(
    (connection) => {
      setEdges((oldEdges) => addEdge(connection, oldEdges));
    },
    [setEdges],
  );

  return <ReactFlow nodes={nodes} edges={edges} onConnect={onConnect} />;
}
```

### 重要注意事項

- 如果已存在具有相同 `target` 和 `source`（以及相同的 `targetHandle` 和 `sourceHandle`，如果有設置）的邊，即使 `id` 屬性不同，此工具也不會添加新邊。
- 這個函數會自動執行重複邊的驗證。

### TypeScript 類型

```typescript
type EdgeType = {
  id: string;
  source: string;
  target: string;
  sourceHandle?: string | null;
  targetHandle?: string | null;
  // ...其他屬性
}

type Connection = {
  source: string;
  target: string;
  sourceHandle?: string | null;
  targetHandle?: string | null;
}
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/edges/general.ts/#L100)

---

## applyEdgeChanges()

### 用途
將 `EdgeChange` 陣列應用到邊陣列中。當 `<ReactFlow />` 組件上的各種事件產生 EdgeChange 時，如果不需要自定義行為，可以使用此工具將這些變更應用到邊上。

### 函數簽名

```typescript
function applyEdgeChanges(
  changes: EdgeChange<EdgeType>[],
  edges: EdgeType[]
): EdgeType[]
```

### 參數

| 參數      | 類型                     | 說明               |
| --------- | ------------------------ | ------------------ |
| `changes` | `EdgeChange<EdgeType>[]` | 要應用的變更陣列   |
| `edges`   | `EdgeType[]`             | 要應用變更的邊陣列 |

### 返回值

**類型**: `EdgeType[]`

返回更新後的邊陣列。

### 使用範例

```typescript
import { useState, useCallback } from 'react';
import { ReactFlow, applyEdgeChanges } from '@xyflow/react';

export default function Flow() {
  const [nodes, setNodes] = useState([]);
  const [edges, setEdges] = useState([]);

  const onEdgesChange = useCallback(
    (changes) => {
      setEdges((oldEdges) => applyEdgeChanges(changes, oldEdges));
    },
    [setEdges],
  );

  return (
    <ReactFlow nodes={nodes} edges={edges} onEdgesChange={onEdgesChange} />
  );
}
```

### 重要注意事項

- 如果不需要任何自定義行為，[useEdgesState](https://reactflow.dev/api-reference/hooks/use-edges-state) hook 會方便地包裝此工具和 React 的 `useState` hook，可能更容易使用。

### TypeScript 類型

```typescript
type EdgeChange<EdgeType> =
  | { type: 'add', item: EdgeType }
  | { type: 'remove', id: string }
  | { type: 'select', id: string, selected: boolean }
  | { type: 'reset', items: EdgeType[] }
  // ...其他變更類型
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/utils/changes.ts/#L167)

---

## applyNodeChanges()

### 用途
將 `NodeChange` 陣列應用到節點陣列中。當 `<ReactFlow />` 組件上的各種事件產生 NodeChange 時，如果不需要自定義行為，可以使用此工具將這些變更應用到節點上。

### 函數簽名

```typescript
function applyNodeChanges(
  changes: NodeChange<NodeType>[],
  nodes: NodeType[]
): NodeType[]
```

### 參數

| 參數      | 類型                     | 說明                 |
| --------- | ------------------------ | -------------------- |
| `changes` | `NodeChange<NodeType>[]` | 要應用的變更陣列     |
| `nodes`   | `NodeType[]`             | 要應用變更的節點陣列 |

### 返回值

**類型**: `NodeType[]`

返回更新後的節點陣列。

### 使用範例

```typescript
import { useState, useCallback } from 'react';
import { ReactFlow, applyNodeChanges } from '@xyflow/react';

export default function Flow() {
  const [nodes, setNodes] = useState([]);
  const [edges, setEdges] = useState([]);

  const onNodesChange = useCallback(
    (changes) => {
      setNodes((oldNodes) => applyNodeChanges(changes, oldNodes));
    },
    [setNodes],
  );

  return (
    <ReactFlow nodes={nodes} edges={edges} onNodesChange={onNodesChange} />
  );
}
```

### 重要注意事項

- 如果不需要任何自定義行為，[useNodesState](https://reactflow.dev/api-reference/hooks/use-nodes-state) hook 會方便地包裝此工具和 React 的 `useState` hook，可能更容易使用。

### TypeScript 類型

```typescript
type NodeChange<NodeType> =
  | { type: 'add', item: NodeType }
  | { type: 'remove', id: string }
  | { type: 'position', id: string, position: { x: number, y: number } }
  | { type: 'dimensions', id: string, dimensions: { width: number, height: number } }
  | { type: 'select', id: string, selected: boolean }
  // ...其他變更類型
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/utils/changes.ts/#L140)

---

## getBezierPath()

### 用途
`getBezierPath()` 工具返回在兩個節點之間渲染貝塞爾曲線邊所需的所有資訊。

### 函數簽名

```typescript
function getBezierPath(params: {
  sourceX: number;
  sourceY: number;
  sourcePosition?: Position;
  targetX: number;
  targetY: number;
  targetPosition?: Position;
  curvature?: number;
}): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
]
```

### 參數

| 參數             | 類型       | 說明              | 默認值            |
| ---------------- | ---------- | ----------------- | ----------------- |
| `sourceX`        | `number`   | 源句柄的 x 位置   | -                 |
| `sourceY`        | `number`   | 源句柄的 y 位置   | -                 |
| `sourcePosition` | `Position` | 源句柄的位置      | `Position.Bottom` |
| `targetX`        | `number`   | 目標句柄的 x 位置 | -                 |
| `targetY`        | `number`   | 目標句柄的 y 位置 | -                 |
| `targetPosition` | `Position` | 目標句柄的位置    | `Position.Top`    |
| `curvature`      | `number`   | 貝塞爾邊的曲率    | `0.25`            |

### 返回值

**類型**: `[path: string, labelX: number, labelY: number, offsetX: number, offsetY: number]`

返回一個元組，包含：
- `path`: 可在 SVG `<path>` 元素中使用的路徑字符串
- `labelX`: 可用於渲染此邊標籤的 x 位置（路徑中心）
- `labelY`: 可用於渲染此邊標籤的 y 位置（路徑中心）
- `offsetX`: 源 x 位置與此路徑中點的 x 位置之間的絕對差異
- `offsetY`: 源 y 位置與此路徑中點的 y 位置之間的絕對差異

### 使用範例

```typescript
import { Position, getBezierPath } from '@xyflow/react';

const source = { x: 0, y: 20 };
const target = { x: 150, y: 100 };

const [path, labelX, labelY, offsetX, offsetY] = getBezierPath({
  sourceX: source.x,
  sourceY: source.y,
  sourcePosition: Position.Right,
  targetX: target.x,
  targetY: target.y,
  targetPosition: Position.Left,
});

console.log(path); //=> "M0,20 C75,20 75,100 150,100"
console.log(labelX, labelY); //=> 75, 60
console.log(offsetX, offsetY); //=> 75, 40
```

### 重要注意事項

- 此函數返回一個元組（固定大小陣列），使得同時處理多個邊路徑更容易。

### TypeScript 類型

```typescript
enum Position {
  Left = 'left',
  Top = 'top',
  Right = 'right',
  Bottom = 'bottom',
}
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/edges/bezier-edge.ts/#L95)

---

## getConnectedEdges()

### 用途
此工具過濾邊陣列，只保留那些源節點或目標節點存在於給定節點陣列中的邊。

### 函數簽名

```typescript
function getConnectedEdges(
  nodes: NodeType[],
  edges: EdgeType[]
): EdgeType[]
```

### 參數

| 參數    | 類型         | 說明               |
| ------- | ------------ | ------------------ |
| `nodes` | `NodeType[]` | 要獲取連接邊的節點 |
| `edges` | `EdgeType[]` | 所有邊             |

### 返回值

**類型**: `EdgeType[]`

返回連接給定節點的邊陣列。

### 使用範例

```typescript
import { getConnectedEdges } from '@xyflow/react';

const nodes = [
  { id: 'a', position: { x: 0, y: 0 } },
  { id: 'b', position: { x: 100, y: 0 } },
];

const edges = [
  { id: 'a->c', source: 'a', target: 'c' },
  { id: 'c->d', source: 'c', target: 'd' },
];

const connectedEdges = getConnectedEdges(nodes, edges);
// => [{ id: 'a->c', source: 'a', target: 'c' }]
```

### 使用場景

- 當需要找出與特定節點集合相關的所有邊時
- 過濾與選定節點相關的邊
- 實現節點刪除時的級聯邊刪除

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/graph.ts/#L224)

---

## getIncomers()

### 用途
此工具用於獲取通過邊連接到給定節點的所有源節點（即以給定節點作為目標的邊）。

### 函數簽名

```typescript
function getIncomers(
  node: NodeType | { id: string },
  nodes: NodeType[],
  edges: EdgeType[]
): NodeType[]
```

### 參數

| 參數    | 類型                         | 說明                 |
| ------- | ---------------------------- | -------------------- |
| `node`  | `NodeType \| { id: string }` | 要獲取連接節點的節點 |
| `nodes` | `NodeType[]`                 | 所有節點的陣列       |
| `edges` | `EdgeType[]`                 | 所有邊的陣列         |

### 返回值

**類型**: `NodeType[]`

返回通過邊連接的節點陣列，其中目標是給定節點。

### 使用範例

```typescript
import { getIncomers } from '@xyflow/react';

const nodes = [];
const edges = [];

const incomers = getIncomers(
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'node' } },
  nodes,
  edges,
);
```

### 使用場景

- 實現節點依賴關係分析
- 構建有向圖的父節點查找
- 實現數據流追溯

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/graph.ts/#L91)

---

## getNodesBounds()

### 用途
返回包含陣列中所有給定節點的邊界框。這在與 [getViewportForBounds](https://reactflow.dev/api-reference/utils/get-viewport-for-bounds) 結合使用時非常有用，可以計算正確的變換以將給定節點適配到視口中。

### 函數簽名

```typescript
function getNodesBounds(
  nodes: (string | NodeType | InternalNodeBase<NodeType>)[],
  params?: {
    nodeOrigin?: NodeOrigin;
    nodeLookup?: NodeLookup<InternalNodeBase<NodeType>>;
  }
): Rect
```

### 參數

| 參數                | 類型                                                   | 說明                                           | 默認值   |
| ------------------- | ------------------------------------------------------ | ---------------------------------------------- | -------- |
| `nodes`             | `(string \| NodeType \| InternalNodeBase<NodeType>)[]` | 要計算邊界的節點                               | -        |
| `params.nodeOrigin` | `NodeOrigin`                                           | 節點的原點：[0, 0] 為左上角，[0.5, 0.5] 為中心 | `[0, 0]` |
| `params.nodeLookup` | `NodeLookup<InternalNodeBase<NodeType>>`               | 節點查找表                                     | -        |

### 返回值

**類型**: `Rect`

返回包含所有節點的邊界框。

```typescript
type Rect = {
  x: number;
  y: number;
  width: number;
  height: number;
}
```

### 使用範例

```typescript
import { getNodesBounds } from '@xyflow/react';

const nodes = [
  {
    id: 'a',
    position: { x: 0, y: 0 },
    data: { label: 'a' },
    width: 50,
    height: 25,
  },
  {
    id: 'b',
    position: { x: 100, y: 100 },
    data: { label: 'b' },
    width: 50,
    height: 25,
  },
];

const bounds = getNodesBounds(nodes);
```

### 重要注意事項

- 此函數之前稱為 `getRectOfNodes`
- 常與 `getViewportForBounds` 配合使用以實現視口適配

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/graph.ts/#L133)

---

## getOutgoers()

### 用途
此工具用於獲取通過邊連接到給定節點的所有目標節點（即以給定節點作為源的邊）。

### 函數簽名

```typescript
function getOutgoers(
  node: NodeType | { id: string },
  nodes: NodeType[],
  edges: EdgeType[]
): NodeType[]
```

### 參數

| 參數    | 類型                         | 說明                 |
| ------- | ---------------------------- | -------------------- |
| `node`  | `NodeType \| { id: string }` | 要獲取連接節點的節點 |
| `nodes` | `NodeType[]`                 | 所有節點的陣列       |
| `edges` | `EdgeType[]`                 | 所有邊的陣列         |

### 返回值

**類型**: `NodeType[]`

返回通過邊連接的節點陣列，其中源是給定節點。

### 使用範例

```typescript
import { getOutgoers } from '@xyflow/react';

const nodes = [];
const edges = [];

const outgoers = getOutgoers(
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'node' } },
  nodes,
  edges,
);
```

### 使用場景

- 實現節點依賴關係分析
- 構建有向圖的子節點查找
- 實現數據流追蹤

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/graph.ts/#L64)

---

## getSimpleBezierPath()

### 用途
`getSimpleBezierPath()` 工具返回在兩個節點之間渲染簡單貝塞爾曲線邊所需的所有資訊。

### 函數簽名

```typescript
function getSimpleBezierPath(params: {
  sourceX: number;
  sourceY: number;
  sourcePosition?: Position;
  targetX: number;
  targetY: number;
  targetPosition?: Position;
}): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
]
```

### 參數

| 參數             | 類型       | 說明              | 默認值            |
| ---------------- | ---------- | ----------------- | ----------------- |
| `sourceX`        | `number`   | 源句柄的 x 位置   | -                 |
| `sourceY`        | `number`   | 源句柄的 y 位置   | -                 |
| `sourcePosition` | `Position` | 源句柄的位置      | `Position.Bottom` |
| `targetX`        | `number`   | 目標句柄的 x 位置 | -                 |
| `targetY`        | `number`   | 目標句柄的 y 位置 | -                 |
| `targetPosition` | `Position` | 目標句柄的位置    | `Position.Top`    |

### 返回值

**類型**: `[path: string, labelX: number, labelY: number, offsetX: number, offsetY: number]`

返回一個元組，包含：
- `path`: 可在 SVG `<path>` 元素中使用的路徑字符串
- `labelX`: 可用於渲染此邊標籤的 x 位置
- `labelY`: 可用於渲染此邊標籤的 y 位置
- `offsetX`: 源 x 位置與此路徑中點的 x 位置之間的絕對差異
- `offsetY`: 源 y 位置與此路徑中點的 y 位置之間的絕對差異

### 使用範例

```typescript
import { Position, getSimpleBezierPath } from '@xyflow/react';

const source = { x: 0, y: 20 };
const target = { x: 150, y: 100 };

const [path, labelX, labelY, offsetX, offsetY] = getSimpleBezierPath({
  sourceX: source.x,
  sourceY: source.y,
  sourcePosition: Position.Right,
  targetX: target.x,
  targetY: target.y,
  targetPosition: Position.Left,
});

console.log(path); //=> "M0,20 C75,20 75,100 150,100"
console.log(labelX, labelY); //=> 75, 60
console.log(offsetX, offsetY); //=> 75, 40
```

### 重要注意事項

- 此函數返回一個元組（固定大小陣列），使得同時處理多個邊路徑更容易。
- 與 `getBezierPath()` 相比，這是一個簡化版本，適合簡單的貝塞爾曲線需求。

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/components/Edges/SimpleBezierEdge.tsx/#L32)

---

## getSmoothStepPath()

### 用途
`getSmoothStepPath()` 工具返回在兩個節點之間渲染階梯路徑所需的所有資訊。`borderRadius` 屬性可用於選擇這些階梯的拐角有多圓滑。

### 函數簽名

```typescript
function getSmoothStepPath(params: {
  sourceX: number;
  sourceY: number;
  sourcePosition?: Position;
  targetX: number;
  targetY: number;
  targetPosition?: Position;
  borderRadius?: number;
  centerX?: number;
  centerY?: number;
  offset?: number;
  stepPosition?: number;
}): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
]
```

### 參數

| 參數             | 類型       | 說明                                                     | 默認值            |
| ---------------- | ---------- | -------------------------------------------------------- | ----------------- |
| `sourceX`        | `number`   | 源句柄的 x 位置                                          | -                 |
| `sourceY`        | `number`   | 源句柄的 y 位置                                          | -                 |
| `sourcePosition` | `Position` | 源句柄的位置                                             | `Position.Bottom` |
| `targetX`        | `number`   | 目標句柄的 x 位置                                        | -                 |
| `targetY`        | `number`   | 目標句柄的 y 位置                                        | -                 |
| `targetPosition` | `Position` | 目標句柄的位置                                           | `Position.Top`    |
| `borderRadius`   | `number`   | 拐角的圓角半徑                                           | `5`               |
| `centerX`        | `number`   | 中心點的 x 位置                                          | -                 |
| `centerY`        | `number`   | 中心點的 y 位置                                          | -                 |
| `offset`         | `number`   | 偏移量                                                   | `20`              |
| `stepPosition`   | `number`   | 控制彎曲發生的位置。0 = 在源處，1 = 在目標處，0.5 = 中點 | `0.5`             |

### 返回值

**類型**: `[path: string, labelX: number, labelY: number, offsetX: number, offsetY: number]`

返回一個元組，包含：
- `path`: 可在 SVG `<path>` 元素中使用的路徑字符串
- `labelX`: 可用於渲染此邊標籤的 x 位置
- `labelY`: 可用於渲染此邊標籤的 y 位置
- `offsetX`: 源 x 位置與此路徑中點的 x 位置之間的絕對差異
- `offsetY`: 源 y 位置與此路徑中點的 y 位置之間的絕對差異

### 使用範例

```typescript
import { Position, getSmoothStepPath } from '@xyflow/react';

const source = { x: 0, y: 20 };
const target = { x: 150, y: 100 };

const [path, labelX, labelY, offsetX, offsetY] = getSmoothStepPath({
  sourceX: source.x,
  sourceY: source.y,
  sourcePosition: Position.Right,
  targetX: target.x,
  targetY: target.y,
  targetPosition: Position.Left,
});

console.log(path); //=> "M0 20L20 20L 70,20Q 75,20 75,25L 75,95Q ..."
console.log(labelX, labelY); //=> 75, 60
console.log(offsetX, offsetY); //=> 75, 40
```

### 重要注意事項

- 此函數返回一個元組（固定大小陣列），使得同時處理多個邊路徑更容易。
- 可以將 `borderRadius` 屬性設置為 `0` 以獲得階梯邊路徑（無圓角）。

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/edges/smoothstep-edge.ts/#L215)

---

## getStraightPath()

### 用途
計算兩點之間的直線路徑。

### 函數簽名

```typescript
function getStraightPath(params: {
  sourceX: number;
  sourceY: number;
  targetX: number;
  targetY: number;
}): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
]
```

### 參數

| 參數      | 類型     | 說明              |
| --------- | -------- | ----------------- |
| `sourceX` | `number` | 源句柄的 x 位置   |
| `sourceY` | `number` | 源句柄的 y 位置   |
| `targetX` | `number` | 目標句柄的 x 位置 |
| `targetY` | `number` | 目標句柄的 y 位置 |

### 返回值

**類型**: `[path: string, labelX: number, labelY: number, offsetX: number, offsetY: number]`

返回一個元組，包含：
- `path`: 可在 SVG `<path>` 元素中使用的路徑字符串
- `labelX`: 可用於渲染此邊標籤的 x 位置
- `labelY`: 可用於渲染此邊標籤的 y 位置
- `offsetX`: 源 x 位置與此路徑中點的 x 位置之間的絕對差異
- `offsetY`: 源 y 位置與此路徑中點的 y 位置之間的絕對差異

### 使用範例

```typescript
import { getStraightPath } from '@xyflow/react';

const source = { x: 0, y: 20 };
const target = { x: 150, y: 100 };

const [path, labelX, labelY, offsetX, offsetY] = getStraightPath({
  sourceX: source.x,
  sourceY: source.y,
  targetX: target.x,
  targetY: target.y,
});

console.log(path); //=> "M 0,20L 150,100"
console.log(labelX, labelY); //=> 75, 60
console.log(offsetX, offsetY); //=> 75, 40
```

### 重要注意事項

- 此函數返回一個元組（固定大小陣列），使得同時處理多個邊路徑更容易。
- 這是最簡單的邊路徑計算函數，適合需要直線連接的場景。

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/edges/straight-edge.ts/#L30)

---

## getViewportForBounds()

### 用途
此工具返回給定邊界的視口。可以使用它在服務器上預先計算一組節點的視口，或在不直接更改視口的情況下計算給定邊界的視口。

### 函數簽名

```typescript
function getViewportForBounds(
  bounds: Rect,
  width: number,
  height: number,
  minZoom: number,
  maxZoom: number,
  padding?: Padding
): Viewport
```

### 參數

| 參數      | 類型      | 說明                   |
| --------- | --------- | ---------------------- |
| `bounds`  | `Rect`    | 要適配到視口內的邊界   |
| `width`   | `number`  | 視口的寬度             |
| `height`  | `number`  | 視口的高度             |
| `minZoom` | `number`  | 結果視口的最小縮放級別 |
| `maxZoom` | `number`  | 結果視口的最大縮放級別 |
| `padding` | `Padding` | 邊界周圍的填充         |

### 返回值

**類型**: `Viewport`

返回包含給定邊界的變換後的視口，可以傳遞給例如 `setViewport`。

```typescript
type Viewport = {
  x: number;
  y: number;
  zoom: number;
}
```

### 使用範例

```typescript
import { getViewportForBounds } from '@xyflow/react';

const { x, y, zoom } = getViewportForBounds(
  {
    x: 0,
    y: 0,
    width: 100,
    height: 100,
  },
  1200,
  800,
  0.5,
  2,
);
```

### 重要注意事項

- 這是一個相當低階的工具。您可能想要查看 [fitView](https://reactflow.dev/api-reference/types/react-flow-instance#fitview) 或 [fitBounds](https://reactflow.dev/api-reference/types/react-flow-instance#fitbounds) 方法以獲得更實用的 API。
- 此函數之前稱為 `getTransformForBounds`

### TypeScript 類型

```typescript
type Rect = {
  x: number;
  y: number;
  width: number;
  height: number;
}

type Padding = number | {
  top?: number;
  right?: number;
  bottom?: number;
  left?: number;
}
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/general.ts/#L170)

---

## isEdge()

### 用途
測試一個對象是否可用作 Edge。在 TypeScript 中，這是一個類型守衛，如果返回 `true`，將把傳入值的類型縮小為 Edge。

### 函數簽名

```typescript
function isEdge(element: unknown): element is Edge
```

### 參數

| 參數      | 類型      | 說明         |
| --------- | --------- | ------------ |
| `element` | `unknown` | 要測試的元素 |

### 返回值

**類型**: `boolean`

測試提供的值是否可用作 `Edge`。如果使用 TypeScript，此函數充當類型守衛，如果返回 `true`，將把值的類型縮小為 `Edge`。

### 使用範例

```typescript
import { isEdge } from '@xyflow/react';

const edge = {
  id: 'edge-a',
  source: 'a',
  target: 'b',
};

if (isEdge(edge)) {
  // TypeScript 現在知道 edge 是 Edge 類型
  console.log(edge.source, edge.target);
}
```

### 使用場景

- 在處理混合節點和邊的陣列時進行類型檢查
- TypeScript 中的類型守衛
- 運行時類型驗證

### TypeScript 類型

```typescript
type Edge = {
  id: string;
  source: string;
  target: string;
  sourceHandle?: string | null;
  targetHandle?: string | null;
  type?: string;
  // ...其他屬性
}
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/graph.ts/#L39-L40)

---

## isNode()

### 用途
測試一個對象是否可用作 Node。在 TypeScript 中，這是一個類型守衛，如果返回 `true`，將把傳入值的類型縮小為 Node。

### 函數簽名

```typescript
function isNode(element: unknown): element is Node
```

### 參數

| 參數      | 類型      | 說明         |
| --------- | --------- | ------------ |
| `element` | `unknown` | 要測試的元素 |

### 返回值

**類型**: `boolean`

測試提供的值是否可用作 `Node`。如果使用 TypeScript，此函數充當類型守衛，如果返回 `true`，將把值的類型縮小為 `Node`。

### 使用範例

```typescript
import { isNode } from '@xyflow/react';

const node = {
  id: 'node-a',
  data: {
    label: 'node',
  },
  position: {
    x: 0,
    y: 0,
  },
};

if (isNode(node)) {
  // TypeScript 現在知道 node 是 Node 類型
  console.log(node.position);
}
```

### 使用場景

- 在處理混合節點和邊的陣列時進行類型檢查
- TypeScript 中的類型守衛
- 運行時類型驗證

### TypeScript 類型

```typescript
type Node<T = any> = {
  id: string;
  position: { x: number; y: number };
  data: T;
  type?: string;
  // ...其他屬性
}
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/graph.ts/#L49)

---

## reconnectEdge()

### 用途
一個方便的工具，用於使用新屬性更新現有的 Edge。它會在邊陣列中搜索具有匹配 `id` 的邊，並使用您提供的連接更新其屬性。

### 函數簽名

```typescript
function reconnectEdge(
  oldEdge: EdgeType,
  newConnection: Connection,
  edges: EdgeType[],
  options?: {
    shouldReplaceId?: boolean;
  }
): EdgeType[]
```

### 參數

| 參數                         | 類型             | 說明                              | 默認值 |
| ---------------------------- | ---------------- | --------------------------------- | ------ |
| `oldEdge`                    | `EdgeType`       | 要更新的邊                        | -      |
| `newConnection.source`       | `string`         | 此連接起始的節點 ID               | -      |
| `newConnection.target`       | `string`         | 此連接終止的節點 ID               | -      |
| `newConnection.sourceHandle` | `string \| null` | 此連接起始的源節點上句柄的 ID     | -      |
| `newConnection.targetHandle` | `string \| null` | 此連接終止的目標節點上句柄的 ID   | -      |
| `edges`                      | `EdgeType[]`     | 當前所有邊的陣列                  | -      |
| `options.shouldReplaceId`    | `boolean`        | 是否應該用新連接 ID 替換舊邊的 ID | `true` |

### 返回值

**類型**: `EdgeType[]`

返回更新後的邊陣列。

### 使用範例

```typescript
import { useCallback } from 'react';
import { Edge, Connection, reconnectEdge } from '@xyflow/react';

const onReconnect = useCallback(
  (oldEdge: Edge, newConnection: Connection) =>
    setEdges((els) => reconnectEdge(oldEdge, newConnection, els)),
  []
);
```

### 使用場景

- 實現邊的重新連接功能
- 更新邊的連接點
- 處理邊的拖拽重連

### TypeScript 類型

```typescript
type Connection = {
  source: string;
  target: string;
  sourceHandle?: string | null;
  targetHandle?: string | null;
}
```

### GitHub 源碼
[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/edges/general.ts)

---

## 最佳實踐

### 邊管理

1. **使用 addEdge 而非直接操作陣列**
   ```typescript
   // ✅ 好的做法
   setEdges((eds) => addEdge(connection, eds));

   // ❌ 避免
   setEdges([...edges, newEdge]);
   ```

2. **使用 hooks 簡化狀態管理**
   ```typescript
   // 使用內建 hooks
   const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
   const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
   ```

### 路徑計算

1. **選擇合適的路徑函數**
   - `getStraightPath()` - 簡單直線，性能最佳
   - `getSimpleBezierPath()` - 簡單曲線
   - `getBezierPath()` - 可控曲率的曲線
   - `getSmoothStepPath()` - 階梯路徑，適合正交佈局

2. **利用返回的標籤位置**
   ```typescript
   const [path, labelX, labelY] = getBezierPath({...});
   // 使用 labelX, labelY 精確放置標籤
   ```

### 圖分析

1. **組合使用圖工具**
   ```typescript
   // 查找節點的所有相關邊
   const connectedEdges = getConnectedEdges([node], allEdges);
   const incomers = getIncomers(node, allNodes, allEdges);
   const outgoers = getOutgoers(node, allNodes, allEdges);
   ```

2. **視口管理**
   ```typescript
   // 計算適配所有節點的視口
   const bounds = getNodesBounds(nodes);
   const viewport = getViewportForBounds(bounds, width, height, 0.5, 2);
   ```

### 類型安全

1. **使用類型守衛**
   ```typescript
   const elements = [...nodes, ...edges];
   const onlyEdges = elements.filter(isEdge);
   const onlyNodes = elements.filter(isNode);
   ```

---

## 常見問題

### Q: addEdge 和直接添加邊有什麼區別？
A: `addEdge()` 會執行重複檢查和驗證，防止添加無效或重複的邊，而直接操作陣列不會。

### Q: 何時使用 applyNodeChanges vs useNodesState？
A: 如果不需要自定義邏輯，使用 `useNodesState` 更簡單。如果需要在應用變更前/後執行自定義邏輯，使用 `applyNodeChanges`。

### Q: 路徑函數返回的元組如何使用？
A: 使用解構賦值：`const [path, labelX, labelY, offsetX, offsetY] = getBezierPath({...})`，然後在 SVG 和標籤定位中使用這些值。

### Q: getNodesBounds 的 nodeOrigin 參數有什麼作用？
A: `nodeOrigin` 決定節點位置的參考點。`[0, 0]` 表示左上角，`[0.5, 0.5]` 表示中心點。

---

## 相關資源

- [React Flow 官方文檔](https://reactflow.dev)
- [API 參考](https://reactflow.dev/api-reference)
- [GitHub 倉庫](https://github.com/xyflow/xyflow)
- [示例集合](https://reactflow.dev/examples)
- [Discord 社區](https://discord.gg/RVmnytFmGW)

---

*最後更新日期: 2025年12月3日*

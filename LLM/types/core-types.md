# React Flow 核心類型定義

> 本文檔包含 React Flow 最核心和最常用的類型定義，專為 LLM 理解和使用而設計。
>
> **文檔版本**: 2025-12-03
> **來源**: https://reactflow.dev/api-reference/types

---

## 目錄

1. [Node](#node) - 節點類型
2. [Edge](#edge) - 邊緣類型
3. [Connection](#connection) - 連接類型
4. [Viewport](#viewport) - 視口類型
5. [NodeProps](#nodeprops) - 節點屬性類型
6. [EdgeProps](#edgeprops) - 邊緣屬性類型
7. [NodeChange](#nodechange) - 節點變更類型
8. [EdgeChange](#edgechange) - 邊緣變更類型
9. [ReactFlowInstance](#reactflowinstance) - React Flow 實例類型
10. [OnConnect](#onconnect) - 連接回調類型
11. [Position](#position) - 位置枚舉
12. [Handle](#handle) - 手柄類型

---

## Node

### 用途
`Node` 類型代表 React Flow 需要知道的關於給定節點的所有資訊。許多屬性可以由 React Flow 或您自己操作，但某些屬性（如 `width` 和 `height`）應被視為唯讀。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/nodes.ts/#L10)

### TypeScript 定義

```typescript
type Node<T = any> = {
  // 必需屬性
  id: string;                           // 節點的唯一 ID
  position: XYPosition;                 // 節點在畫布上的位置
  data: NodeData;                       // 傳遞給節點的任意資料

  // 可選屬性 - 外觀與行為
  type?: string | NodeType;             // 在 nodeTypes 中定義的節點類型
  sourcePosition?: Position;            // 控制源連接點位置（僅適用於 default/source/target 節點）
  targetPosition?: Position;            // 控制目標連接點位置（僅適用於 default/source/target 節點）
  hidden?: boolean;                     // 節點是否在畫布上可見
  selected?: boolean;                   // 是否選中
  dragging?: boolean;                   // 節點是否正在被拖動
  draggable?: boolean;                  // 節點是否可以被拖動
  selectable?: boolean;                 // 是否可選擇
  connectable?: boolean;                // 是否可連接
  deletable?: boolean;                  // 是否可刪除
  resizing?: boolean;                   // 是否正在調整大小
  focusable?: boolean;                  // 是否可聚焦

  // 可選屬性 - 尺寸與佈局
  width?: number;                       // 唯讀 - 由 React Flow 計算
  height?: number;                      // 唯讀 - 由 React Flow 計算
  initialWidth?: number;                // 初始寬度
  initialHeight?: number;               // 初始高度
  zIndex?: number;                      // Z 軸索引
  origin?: NodeOrigin;                  // 節點相對於其位置的原點

  // 可選屬性 - 父子關係與邊界
  parentId?: string;                    // 父節點 ID，用於創建子流程
  extent?: CoordinateExtent | "parent" | null; // 節點可移動的邊界
  expandParent?: boolean;               // 當拖動到父節點邊緣時是否自動擴展父節點

  // 可選屬性 - 拖動手柄
  dragHandle?: string;                  // 可作為拖動手柄的元素的類名

  // 可選屬性 - 手柄
  handles?: NodeHandle[];               // 手柄陣列

  // 可選屬性 - 測量
  measured?: {
    width?: number;
    height?: number;
  };

  // 可選屬性 - 樣式與無障礙
  style?: CSSProperties;                // CSS 樣式
  className?: string;                   // CSS 類名
  ariaLabel?: string;                   // 無障礙標籤
  ariaRole?: AriaRole;                  // ARIA 角色屬性 (默認: "group")
  domAttributes?: Omit<HTMLAttributes<HTMLDivElement>, "id" | "draggable" | "style" | "className" | "role" | "aria-label" | "defaultValue" | keyof DOMAttributes<HTMLDivElement>>;
};
```

### 預設節點類型

您可以通過將 `type` 屬性設置為以下值之一來創建 React Flow 的預設節點：

- `"default"` - 具有輸入和輸出端口的預設節點
- `"input"` - 僅有輸出端口的輸入節點
- `"output"` - 僅有輸入端口的輸出節點
- `"group"` - 用於分組其他節點的群組節點

如果完全不設置 `type` 屬性，React Flow 將回退到 `"default"` 節點類型。

### 使用範例

```typescript
import { Node } from '@xyflow/react';

// 簡單節點
const simpleNode: Node = {
  id: '1',
  position: { x: 0, y: 0 },
  data: { label: 'Node 1' }
};

// 帶有自訂類型和資料的節點
const customNode: Node = {
  id: '2',
  type: 'custom',
  position: { x: 100, y: 100 },
  data: {
    label: 'Custom Node',
    value: 42
  },
  style: {
    background: '#D6D5E6',
    padding: 10,
    borderRadius: 5,
  },
  draggable: true,
  selectable: true,
};

// 子節點（在父節點內）
const childNode: Node = {
  id: 'child-1',
  position: { x: 20, y: 20 },
  data: { label: 'Child' },
  parentId: 'parent-1',
  extent: 'parent', // 限制在父節點內移動
};
```

### 重要注意事項

⚠️ **不要直接設置 `width` 或 `height`** - 這些屬性由 React Flow 內部計算並用於在視口中渲染節點。要控制節點大小，請使用 `style` 或 `className` 屬性應用 CSS 樣式。

### 相關類型

- [NodeProps](#nodeprops) - 自訂節點組件接收的屬性
- [NodeChange](#nodechange) - 節點變更事件類型
- [Position](#position) - 手柄位置枚舉
- `XYPosition` - 二維座標 `{ x: number; y: number }`
- `NodeOrigin` - 節點原點 `[number, number]`

---

## Edge

### 用途
當 [Connection](#connection) 是兩個節點之間邊緣的最小描述時，`Edge` 是包含 React Flow 需要知道以渲染它的所有資訊的完整描述。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/react/src/types/edges.ts/#L34-L353)

### TypeScript 定義

```typescript
// Edge 是一個聯合類型
export type Edge<T> = DefaultEdge<T> | SmoothStepEdge<T> | BezierEdge<T>;

// 基本 Edge 類型
type DefaultEdge<T = any> = {
  // 必需屬性
  id: string;                           // 邊緣的唯一 ID
  source: string;                       // 源節點 ID
  target: string;                       // 目標節點 ID

  // 可選屬性 - 手柄
  sourceHandle?: string | null;         // 源手柄 ID（僅在每個節點有多個手柄時需要）
  targetHandle?: string | null;         // 目標手柄 ID（僅在每個節點有多個手柄時需要）

  // 可選屬性 - 類型與行為
  type?: EdgeType;                      // 在 edgeTypes 中定義的邊緣類型
  animated?: boolean;                   // 是否動畫
  hidden?: boolean;                     // 是否隱藏
  deletable?: boolean;                  // 是否可刪除
  selectable?: boolean;                 // 是否可選擇
  selected?: boolean;                   // 是否選中
  focusable?: boolean;                  // 是否可聚焦
  reconnectable?: boolean | HandleType; // 是否可通過拖動源或目標到新節點來更新

  // 可選屬性 - 資料
  data?: EdgeData;                      // 傳遞給邊緣的任意資料

  // 可選屬性 - 標記
  markerStart?: EdgeMarkerType;         // 在邊緣開始處設置標記
  markerEnd?: EdgeMarkerType;           // 在邊緣結束處設置標記

  // 可選屬性 - 標籤
  label?: ReactNode;                    // 沿邊緣渲染的標籤或自訂元素
  labelStyle?: CSSProperties;           // 應用於標籤的自訂樣式
  labelShowBg?: boolean;                // 是否顯示標籤背景
  labelBgStyle?: CSSProperties;         // 標籤背景樣式
  labelBgPadding?: [number, number];    // 標籤背景內邊距
  labelBgBorderRadius?: number;         // 標籤背景圓角

  // 可選屬性 - 樣式與無障礙
  style?: CSSProperties;                // CSS 樣式
  className?: string;                   // CSS 類名
  zIndex?: number;                      // Z 軸索引
  ariaLabel?: string;                   // 無障礙標籤
  ariaRole?: AriaRole;                  // ARIA 角色屬性 (默認: "group")

  // 可選屬性 - 交互
  interactionWidth?: number;            // 不可見路徑的寬度，使邊緣更容易點擊

  // 可選屬性 - DOM 屬性
  domAttributes?: Omit<SVGAttributes<SVGGElement>, "id" | "style" | "className" | "role" | "aria-label" | "dangerouslySetInnerHTML">;
};

// SmoothStep 邊緣變體
type SmoothStepEdge<T = any> = DefaultEdge<T> & {
  type: "smoothstep";
  pathOptions?: {
    offset?: number;
    borderRadius?: number;
  };
};

// Bezier 邊緣變體
type BezierEdge<T = any> = DefaultEdge<T> & {
  type: "default";
  pathOptions?: {
    curvature?: number;
  };
};
```

### 預設邊緣類型

您可以通過將 `type` 屬性設置為以下值之一來創建 React Flow 的預設邊緣：

- `"default"` - Bezier 曲線邊緣（預設）
- `"straight"` - 直線邊緣
- `"step"` - 階梯邊緣
- `"smoothstep"` - 平滑階梯邊緣
- `"simplebezier"` - 簡單 Bezier 邊緣

如果完全不設置 `type` 屬性，React Flow 將回退到 `"default"` Bezier 曲線邊緣類型。

### 使用範例

```typescript
import { Edge, MarkerType } from '@xyflow/react';

// 簡單邊緣
const simpleEdge: Edge = {
  id: 'e1-2',
  source: '1',
  target: '2',
};

// 帶有標籤和標記的邊緣
const labeledEdge: Edge = {
  id: 'e1-3',
  source: '1',
  target: '3',
  label: 'Edge Label',
  labelStyle: { fill: '#f6ab6c', fontWeight: 700 },
  markerEnd: {
    type: MarkerType.ArrowClosed,
    width: 20,
    height: 20,
  },
  animated: true,
};

// 自訂類型邊緣
const customEdge: Edge = {
  id: 'e2-4',
  source: '2',
  target: '4',
  type: 'custom',
  data: { customData: 'value' },
  style: { stroke: '#f6ab6c', strokeWidth: 2 },
};

// SmoothStep 邊緣
const smoothStepEdge: Edge = {
  id: 'e3-4',
  source: '3',
  target: '4',
  type: 'smoothstep',
  pathOptions: {
    offset: 20,
    borderRadius: 10,
  },
};
```

### 相關類型

- [EdgeProps](#edgeprops) - 自訂邊緣組件接收的屬性
- [EdgeChange](#edgechange) - 邊緣變更事件類型
- [Connection](#connection) - 最小連接描述
- `EdgeMarkerType` - 邊緣標記類型
- `MarkerType` - 標記類型枚舉

---

## Connection

### 用途
`Connection` 類型是兩個節點之間 [Edge](#edge) 的基本最小描述。[addEdge](https://reactflow.dev/api-reference/utils/add-edge) 工具函數可用於將 `Connection` 升級為 [Edge](#edge)。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/general.ts/#L29-L34)

### TypeScript 定義

```typescript
type Connection = {
  source: string;              // 此連接源自的節點 ID
  target: string;              // 此連接終止於的節點 ID
  sourceHandle: string | null; // 非 null 時，為源節點上此連接源自的手柄 ID
  targetHandle: string | null; // 非 null 時，為目標節點上此連接終止的手柄 ID
};
```

### 使用範例

```typescript
import { Connection, addEdge, Edge } from '@xyflow/react';

// 創建一個連接
const connection: Connection = {
  source: 'node-1',
  target: 'node-2',
  sourceHandle: 'a',
  targetHandle: 'b',
};

// 將連接轉換為邊緣
const newEdge: Edge = addEdge(connection, existingEdges);

// 在 onConnect 回調中使用
const onConnect = (connection: Connection) => {
  setEdges((eds) => addEdge(connection, eds));
};
```

### 相關類型

- [Edge](#edge) - 完整的邊緣類型
- [OnConnect](#onconnect) - 連接回調函數類型

---

## Viewport

### 用途
在內部，React Flow 維護一個獨立於頁面其餘部分的座標系統。`Viewport` 類型告訴您當前在該系統中顯示流程的位置以及縮放程度。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/general.ts/#L149-L153)

### TypeScript 定義

```typescript
type Viewport = {
  x: number;      // X 軸位移
  y: number;      // Y 軸位移
  zoom: number;   // 縮放級別
};
```

### 使用範例

```typescript
import { Viewport, useReactFlow } from '@xyflow/react';

function MyComponent() {
  const { getViewport, setViewport } = useReactFlow();

  // 獲取當前視口
  const currentViewport: Viewport = getViewport();
  console.log(currentViewport); // { x: 0, y: 0, zoom: 1 }

  // 設置新視口
  const newViewport: Viewport = {
    x: 100,
    y: 100,
    zoom: 1.5,
  };
  setViewport(newViewport);

  // 帶動畫的視口變更
  setViewport(newViewport, { duration: 800 });
}
```

### 重要注意事項

⚠️ **不要混淆 Viewport 和 Transform** - `Transform` 具有與視口相同的屬性，但它們代表不同的東西。確保不要混淆它們，否則事情會開始看起來很奇怪！

### 相關類型

- [ReactFlowInstance](#reactflowinstance) - 包含 `getViewport()` 和 `setViewport()` 方法

---

## NodeProps

### 用途
當您實現[自訂節點](https://reactflow.dev/learn/customization/custom-nodes)時，它會被包裝在一個啟用基本功能（如選擇和拖動）的組件中。`NodeProps` 類型定義了您的自訂節點組件將接收的所有屬性。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/nodes.ts/#L89)

### TypeScript 定義

```typescript
type NodeProps<T extends Node = Node> = {
  // 從 Node 類型繼承的屬性
  id: NodeType["id"];                          // 節點的唯一 ID
  data: NodeType["data"];                      // 傳遞給節點的任意資料
  type: NodeType["type"];                      // 在 nodeTypes 中定義的節點類型

  // 位置與尺寸
  width?: NodeType["width"];                   // 節點寬度
  height?: NodeType["height"];                 // 節點高度
  positionAbsoluteX: number;                   // 絕對 X 位置
  positionAbsoluteY: number;                   // 絕對 Y 位置

  // 手柄位置
  sourcePosition?: NodeType["sourcePosition"]; // 源連接點位置
  targetPosition?: NodeType["targetPosition"]; // 目標連接點位置

  // 狀態
  selected: NodeType["selected"];              // 是否選中
  dragging: NodeType["dragging"];              // 是否正在拖動
  draggable: NodeType["draggable"];            // 是否可拖動
  selectable: NodeType["selectable"];          // 是否可選擇
  deletable: NodeType["deletable"];            // 是否可刪除
  isConnectable: boolean;                      // 節點是否可連接

  // 父子關係
  parentId?: NodeType["parentId"];             // 父節點 ID

  // 拖動手柄
  dragHandle?: NodeType["dragHandle"];         // 拖動手柄類名

  // Z-index
  zIndex: NodeType["zIndex"];                  // Z 軸索引
};
```

### 使用範例

```typescript
import { useState } from 'react';
import { NodeProps, Node } from '@xyflow/react';

// 定義自訂節點資料類型
export type CounterNode = Node<
  {
    initialCount?: number;
  },
  'counter'
>;

// 自訂節點組件
export default function CounterNode(props: NodeProps<CounterNode>) {
  const [count, setCount] = useState(props.data?.initialCount ?? 0);

  return (
    <div>
      <p>Count: {count}</p>
      <button
        className="nodrag"
        onClick={() => setCount(count + 1)}
      >
        Increment
      </button>
    </div>
  );
}

// 在 ReactFlow 中註冊自訂節點
import { ReactFlow } from '@xyflow/react';
import CounterNode from './CounterNode';

const nodeTypes = {
  counter: CounterNode,
};

export default function App() {
  return <ReactFlow nodeTypes={nodeTypes} {...} />
}
```

### 重要注意事項

⚠️ **記得註冊自訂節點** - 通過將其添加到 `<ReactFlow />` 組件的 [nodeTypes](https://reactflow.dev/api-reference/react-flow#nodetypes) 屬性來註冊您的自訂節點。

⚠️ **阻止拖動的按鈕** - 在節點內的可交互元素（如按鈕）上添加 `className="nodrag"` 以防止在點擊它們時拖動節點。

### 相關類型

- [Node](#node) - 節點類型定義
- [NodeChange](#nodechange) - 節點變更事件類型

---

## EdgeProps

### 用途
當您實現自訂邊緣時，它會被包裝在一個啟用一些基本功能的組件中。`EdgeProps` 類型定義了您的自訂邊緣組件將接收的所有屬性。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/react/src/types/edges.ts/#L100)

### TypeScript 定義

```typescript
type EdgeProps<T extends Edge = Edge> = {
  // 從 Edge 類型繼承的屬性
  id: EdgeType["id"];                    // 邊緣的唯一 ID
  source: EdgeType["source"];            // 源節點 ID
  target: EdgeType["target"];            // 目標節點 ID
  type?: EdgeType["type"];               // 在 edgeTypes 中定義的邊緣類型

  // 手柄
  sourceHandleId?: string | null;        // 源手柄 ID
  targetHandleId?: string | null;        // 目標手柄 ID

  // 位置（計算得出）
  sourceX: number;                       // 源位置 X 座標
  sourceY: number;                       // 源位置 Y 座標
  targetX: number;                       // 目標位置 X 座標
  targetY: number;                       // 目標位置 Y 座標
  sourcePosition: Position;              // 源位置（左/右/上/下）
  targetPosition: Position;              // 目標位置（左/右/上/下）

  // 狀態
  selected?: EdgeType["selected"];       // 是否選中
  animated?: EdgeType["animated"];       // 是否動畫
  selectable?: EdgeType["selectable"];   // 是否可選擇
  deletable?: EdgeType["deletable"];     // 是否可刪除

  // 資料
  data?: EdgeType["data"];               // 傳遞給邊緣的任意資料

  // 樣式
  style?: EdgeType["style"];             // CSS 樣式

  // 標籤
  label?: ReactNode;                     // 沿邊緣渲染的標籤或自訂元素
  labelStyle?: CSSProperties;            // 應用於標籤的自訂樣式
  labelShowBg?: boolean;                 // 是否顯示標籤背景
  labelBgStyle?: CSSProperties;          // 標籤背景樣式
  labelBgPadding?: [number, number];     // 標籤背景內邊距
  labelBgBorderRadius?: number;          // 標籤背景圓角

  // 標記
  markerStart?: string;                  // 開始標記
  markerEnd?: string;                    // 結束標記

  // 路徑選項
  pathOptions?: any;                     // 路徑選項（取決於邊緣類型）

  // 交互
  interactionWidth?: number;             // 不可見路徑的寬度
};
```

### 使用範例

```typescript
import { EdgeProps, getBezierPath } from '@xyflow/react';

export default function CustomEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  style = {},
  markerEnd,
  data,
}: EdgeProps) {
  const [edgePath, labelX, labelY] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return (
    <>
      <path
        id={id}
        style={style}
        className="react-flow__edge-path"
        d={edgePath}
        markerEnd={markerEnd}
      />
      <text>
        <textPath
          href={`#${id}`}
          style={{ fontSize: 12 }}
          startOffset="50%"
          textAnchor="middle"
        >
          {data?.label}
        </textPath>
      </text>
    </>
  );
}
```

### 相關類型

- [Edge](#edge) - 邊緣類型定義
- [EdgeChange](#edgechange) - 邊緣變更事件類型
- [Position](#position) - 位置枚舉

---

## NodeChange

### 用途
[onNodesChange](https://reactflow.dev/api-reference/react-flow#on-nodes-change) 回調接收一個 `NodeChange` 物件陣列，您應該使用它來更新流程的狀態。`NodeChange` 類型是六種不同物件類型的聯合，代表節點在流程中可能發生的各種變更。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/487b13c9ad8903789f56c6fcfd8222f9cb74b812/packages/system/src/types/changes.ts/#L47)

### TypeScript 定義

```typescript
export type NodeChange =
  | NodeDimensionChange
  | NodePositionChange
  | NodeSelectionChange
  | NodeRemoveChange
  | NodeAddChange
  | NodeReplaceChange;

// 尺寸變更
type NodeDimensionChange = {
  id: string;
  type: "dimensions";
  dimensions?: Dimensions;
  resizing?: boolean;
  setAttributes?: boolean | "width" | "height";
};

// 位置變更
type NodePositionChange = {
  id: string;
  type: "position";
  position?: XYPosition;
  positionAbsolute?: XYPosition;
  dragging?: boolean;
};

// 選擇變更
type NodeSelectionChange = {
  id: string;
  type: "select";
  selected: boolean;
};

// 移除變更
type NodeRemoveChange = {
  id: string;
  type: "remove";
};

// 添加變更
type NodeAddChange<NodeType = Node> = {
  item: NodeType;
  type: "add";
  index?: number;
};

// 替換變更
type NodeReplaceChange<NodeType = Node> = {
  id: string;
  item: NodeType;
  type: "replace";
};
```

### 使用範例

```typescript
import { Node, NodeChange, applyNodeChanges } from '@xyflow/react';

function FlowComponent() {
  const [nodes, setNodes] = useState<Node[]>(initialNodes);

  // 處理節點變更
  const onNodesChange = (changes: NodeChange[]) => {
    setNodes((nds) => applyNodeChanges(changes, nds));
  };

  return (
    <ReactFlow
      nodes={nodes}
      onNodesChange={onNodesChange}
      {...}
    />
  );
}
```

### 變更類型說明

1. **dimensions** - 節點尺寸改變時觸發
2. **position** - 節點位置改變時觸發（拖動）
3. **select** - 節點選擇狀態改變時觸發
4. **remove** - 節點被移除時觸發
5. **add** - 新節點被添加時觸發
6. **replace** - 節點被替換時觸發

### 相關類型

- [Node](#node) - 節點類型定義
- `applyNodeChanges` - 應用節點變更的工具函數

---

## EdgeChange

### 用途
[onEdgesChange](https://reactflow.dev/api-reference/react-flow#on-edges-change) 回調接收一個 `EdgeChange` 物件陣列，您應該使用它來更新流程的狀態。`EdgeChange` 類型是四種不同物件類型的聯合，代表邊緣在流程中可能發生的各種變更。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/changes.ts/#L68-L72)

### TypeScript 定義

```typescript
export type EdgeChange =
  | EdgeAddChange
  | EdgeRemoveChange
  | EdgeReplaceChange
  | EdgeSelectionChange;

// 添加變更
type EdgeAddChange<EdgeType = Edge> = {
  item: EdgeType;
  type: "add";
  index?: number;
};

// 移除變更
type EdgeRemoveChange = {
  id: string;
  type: "remove";
};

// 替換變更
type EdgeReplaceChange<EdgeType = Edge> = {
  id: string;
  item: EdgeType;
  type: "replace";
};

// 選擇變更
type EdgeSelectionChange = {
  id: string;
  type: "select";
  selected: boolean;
};
```

### 使用範例

```typescript
import { Edge, EdgeChange, applyEdgeChanges } from '@xyflow/react';

function FlowComponent() {
  const [edges, setEdges] = useState<Edge[]>(initialEdges);

  // 處理邊緣變更
  const onEdgesChange = (changes: EdgeChange[]) => {
    setEdges((eds) => applyEdgeChanges(changes, eds));
  };

  return (
    <ReactFlow
      edges={edges}
      onEdgesChange={onEdgesChange}
      {...}
    />
  );
}
```

### 變更類型說明

1. **add** - 新邊緣被添加時觸發
2. **remove** - 邊緣被移除時觸發
3. **replace** - 邊緣被替換時觸發
4. **select** - 邊緣選擇狀態改變時觸發

### 相關類型

- [Edge](#edge) - 邊緣類型定義
- `applyEdgeChanges` - 應用邊緣變更的工具函數

---

## ReactFlowInstance

### 用途
`ReactFlowInstance` 提供了一組方法來查詢和操作流程的內部狀態。您可以通過使用 [useReactFlow](https://reactflow.dev/api-reference/hooks/use-react-flow) hook 或將監聽器附加到 [onInit](https://reactflow.dev/api-reference/react-flow#event-oninit) 事件來獲取實例。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/react/src/types/instance.ts/#L178-L179)

### TypeScript 定義

```typescript
type ReactFlowInstance<NodeType = Node, EdgeType = Edge> = {
  // ========== 節點和邊緣 ==========

  // 節點操作
  getNodes: () => Node[];
  setNodes: (payload: Node[] | ((nodes: Node[]) => Node[])) => void;
  addNodes: (payload: Node | Node[]) => void;
  getNode: (id: string) => Node | undefined;
  getInternalNode: (id: string) => InternalNode<Node> | undefined;
  updateNode: (
    id: string,
    nodeUpdate: Partial<Node> | ((node: Node) => Partial<Node>),
    options?: { replace: boolean }
  ) => void;
  updateNodeData: (
    id: string,
    dataUpdate: Partial<Record<string, unknown>> | ((node: Node) => Partial<Record<string, unknown>>),
    options?: { replace: boolean }
  ) => void;

  // 邊緣操作
  getEdges: () => Edge[];
  setEdges: (payload: Edge[] | ((edges: Edge[]) => Edge[])) => void;
  addEdges: (payload: Edge | Edge[]) => void;
  getEdge: (id: string) => Edge | undefined;
  updateEdge: (
    id: string,
    edgeUpdate: Partial<Edge> | ((edge: Edge) => Partial<Edge>),
    options?: { replace: boolean }
  ) => void;
  updateEdgeData: (
    id: string,
    dataUpdate: Partial<Record<string, unknown> | undefined> | ((edge: Edge) => Partial<Record<string, unknown> | undefined>),
    options?: { replace: boolean }
  ) => void;

  // 通用操作
  toObject: () => ReactFlowJsonObject<Node, Edge>;
  deleteElements: (params: DeleteElementsOptions) => Promise<{
    deletedNodes: Node[];
    deletedEdges: Edge[];
  }>;
  getNodesBounds: (nodes: (string | Node | InternalNode)[]) => Rect;

  // 連接
  getHandleConnections: ({
    type,
    id,
    nodeId,
  }: {
    type: HandleType;
    nodeId: string;
    id?: string | null;
  }) => HandleConnection[];
  getNodeConnections: ({
    type,
    handleId,
    nodeId,
  }: {
    type?: HandleType;
    nodeId: string;
    handleId?: string | null;
  }) => NodeConnection[];

  // ========== 交集 ==========

  getIntersectingNodes: (
    node: Node | Rect | { id: string },
    partially?: boolean,
    nodes?: Node[]
  ) => Node[];
  isNodeIntersecting: (
    node: Node | Rect | { id: string },
    area: Rect,
    partially?: boolean
  ) => boolean;

  // ========== 視口 ==========

  // 縮放
  zoomIn: (options?: {
    duration?: number;
    ease?: (t: number) => number;
    interpolate?: "smooth" | "linear";
  }) => Promise<boolean>;
  zoomOut: (options?: {
    duration?: number;
    ease?: (t: number) => number;
    interpolate?: "smooth" | "linear";
  }) => Promise<boolean>;
  zoomTo: (
    zoomLevel: number,
    options?: {
      duration?: number;
      ease?: (t: number) => number;
      interpolate?: "smooth" | "linear";
    }
  ) => Promise<boolean>;
  getZoom: () => number;

  // 視口操作
  setViewport: (
    viewport: Viewport,
    options?: {
      duration?: number;
      ease?: (t: number) => number;
      interpolate?: "smooth" | "linear";
    }
  ) => Promise<boolean>;
  getViewport: () => Viewport;
  setCenter: (
    x: number,
    y: number,
    options?: ViewportHelperFunctionOptions & { zoom?: number }
  ) => Promise<boolean>;
  fitBounds: (
    bounds: Rect,
    options?: ViewportHelperFunctionOptions & { padding?: number }
  ) => Promise<boolean>;
  fitView: (fitViewOptions?: {
    padding?: Padding;
    includeHiddenNodes?: boolean;
    minZoom?: number;
    maxZoom?: number;
    duration?: number;
    ease?: (t: number) => number;
    interpolate?: "smooth" | "linear";
    nodes?: (NodeType | { id: string })[];
  }) => Promise<boolean>;

  // 座標轉換
  screenToFlowPosition: (
    clientPosition: XYPosition,
    options?: { snapToGrid: boolean }
  ) => XYPosition;
  flowToScreenPosition: (flowPosition: XYPosition) => XYPosition;

  // 狀態
  viewportInitialized: boolean;
};
```

### 使用範例

```typescript
import { useReactFlow } from '@xyflow/react';

function MyComponent() {
  const reactFlowInstance = useReactFlow();

  // 獲取所有節點
  const nodes = reactFlowInstance.getNodes();

  // 添加新節點
  const addNode = () => {
    reactFlowInstance.addNodes({
      id: 'new-node',
      position: { x: 100, y: 100 },
      data: { label: 'New Node' },
    });
  };

  // 更新節點資料
  const updateNode = () => {
    reactFlowInstance.updateNodeData('node-1', {
      label: 'Updated Label',
    });
  };

  // 縮放到特定級別
  const zoomToLevel = () => {
    reactFlowInstance.zoomTo(1.5, { duration: 800 });
  };

  // 使視圖適應所有節點
  const fitToView = () => {
    reactFlowInstance.fitView({ padding: 0.2, duration: 800 });
  };

  // 螢幕座標轉換為流程座標
  const handleClick = (event: MouseEvent) => {
    const position = reactFlowInstance.screenToFlowPosition({
      x: event.clientX,
      y: event.clientY,
    });
    console.log('Flow position:', position);
  };

  return (
    <div>
      <button onClick={addNode}>Add Node</button>
      <button onClick={updateNode}>Update Node</button>
      <button onClick={zoomToLevel}>Zoom to 1.5</button>
      <button onClick={fitToView}>Fit View</button>
    </div>
  );
}
```

### 方法分類

#### 節點和邊緣操作
- `getNodes()`, `setNodes()`, `addNodes()`, `getNode()`, `updateNode()`, `updateNodeData()`
- `getEdges()`, `setEdges()`, `addEdges()`, `getEdge()`, `updateEdge()`, `updateEdgeData()`
- `deleteElements()`, `getNodesBounds()`

#### 連接操作
- `getHandleConnections()` - 獲取特定手柄的所有連接
- `getNodeConnections()` - 獲取節點的所有連接

#### 交集檢測
- `getIntersectingNodes()` - 查找與給定節點或矩形相交的所有節點
- `isNodeIntersecting()` - 判斷節點或矩形是否與區域相交

#### 視口操作
- `zoomIn()`, `zoomOut()`, `zoomTo()`, `getZoom()`
- `setViewport()`, `getViewport()`, `setCenter()`, `fitBounds()`, `fitView()`
- `screenToFlowPosition()`, `flowToScreenPosition()`

### 相關類型

- [Node](#node) - 節點類型
- [Edge](#edge) - 邊緣類型
- [Viewport](#viewport) - 視口類型

---

## OnConnect

### 用途
`OnConnect` 類型代表一個回調函數，當節點之間創建新連接時調用。它接收一個包含源和目標節點 ID 及其各自手柄 ID 的 [Connection](#connection)。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/general.ts#L80)

### TypeScript 定義

```typescript
type OnConnect = (connection: Connection) => void;
```

### 參數

| 參數       | 類型       | 說明                                 |
| ---------- | ---------- | ------------------------------------ |
| connection | Connection | 包含源和目標節點及手柄資訊的連接物件 |

### 返回值

`void`

### 使用範例

```typescript
import { useCallback } from 'react';
import { Connection, addEdge, Edge, useReactFlow } from '@xyflow/react';

function FlowComponent() {
  const [edges, setEdges] = useState<Edge[]>([]);

  // 基本用法
  const onConnect: OnConnect = useCallback(
    (connection: Connection) => {
      setEdges((eds) => addEdge(connection, eds));
    },
    [setEdges]
  );

  // 帶有驗證的用法
  const onConnectWithValidation: OnConnect = useCallback(
    (connection: Connection) => {
      // 檢查連接是否有效
      if (connection.source !== connection.target) {
        setEdges((eds) => addEdge(connection, eds));
      }
    },
    [setEdges]
  );

  // 帶有自訂資料的用法
  const onConnectWithData: OnConnect = useCallback(
    (connection: Connection) => {
      const newEdge: Edge = {
        ...connection,
        id: `e${connection.source}-${connection.target}`,
        data: { createdAt: new Date() },
        animated: true,
      };
      setEdges((eds) => [...eds, newEdge]);
    },
    [setEdges]
  );

  return (
    <ReactFlow
      edges={edges}
      onConnect={onConnect}
      {...}
    />
  );
}
```

### 相關類型

- [Connection](#connection) - 連接類型定義
- [Edge](#edge) - 邊緣類型定義

---

## Position

### 用途
雖然 [PanelPosition](https://reactflow.dev/api-reference/types/panel-position) 可用於將組件放置在容器的角落，但 `Position` 枚舉較不精確，主要用於與邊緣和手柄相關的場景。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/utils.ts/#L1)

### TypeScript 定義

```typescript
export enum Position {
  Left = 'left',
  Top = 'top',
  Right = 'right',
  Bottom = 'bottom',
}
```

### 使用範例

```typescript
import { Position, Node, Handle } from '@xyflow/react';

// 在節點中使用
const node: Node = {
  id: '1',
  position: { x: 0, y: 0 },
  data: { label: 'Node' },
  sourcePosition: Position.Right,   // 源手柄在右側
  targetPosition: Position.Left,    // 目標手柄在左側
};

// 在自訂節點中使用 Handle 組件
function CustomNode() {
  return (
    <div>
      <Handle type="target" position={Position.Left} />
      <div>Custom Node Content</div>
      <Handle type="source" position={Position.Right} />
    </div>
  );
}

// 多個手柄
function MultiHandleNode() {
  return (
    <div>
      <Handle type="target" position={Position.Top} id="top" />
      <Handle type="target" position={Position.Left} id="left" />
      <div>Node with multiple handles</div>
      <Handle type="source" position={Position.Right} id="right" />
      <Handle type="source" position={Position.Bottom} id="bottom" />
    </div>
  );
}
```

### 位置說明

- `Position.Left` - 左側
- `Position.Top` - 頂部
- `Position.Right` - 右側
- `Position.Bottom` - 底部

### 相關類型

- [Node](#node) - 使用 `sourcePosition` 和 `targetPosition` 屬性
- [Handle](#handle) - Handle 類型使用 Position
- `Handle` 組件 - 使用 `position` 屬性

---

## Handle

### 用途
`Handle` 類型代表手柄的屬性。手柄是節點上允許創建邊緣連接的連接點。

### 來源
[GitHub Source](https://github.com/xyflow/xyflow/blob/main/packages/system/src/types/handles.ts/#L5)

### TypeScript 定義

```typescript
type Handle = {
  id?: string | null;       // 手柄 ID（可選）
  nodeId: string;           // 所屬節點的 ID
  x: number;                // X 座標
  y: number;                // Y 座標
  position: Position;       // 手柄位置（左/右/上/下）
  type: 'source' | 'target'; // 手柄類型
  width: number;            // 寬度
  height: number;           // 高度
};
```

### 使用範例

```typescript
import { Handle, Position } from '@xyflow/react';

// 在自訂節點中使用 Handle 組件
function CustomNode({ data }) {
  return (
    <div style={{ padding: 10, border: '1px solid #ddd' }}>
      {/* 目標手柄（輸入） */}
      <Handle
        type="target"
        position={Position.Left}
        id="input-1"
        style={{ top: 10 }}
      />
      <Handle
        type="target"
        position={Position.Left}
        id="input-2"
        style={{ top: 30 }}
      />

      <div>{data.label}</div>

      {/* 源手柄（輸出） */}
      <Handle
        type="source"
        position={Position.Right}
        id="output-1"
        style={{ top: 10 }}
      />
      <Handle
        type="source"
        position={Position.Right}
        id="output-2"
        style={{ top: 30 }}
      />
    </div>
  );
}

// 使用 useHandleConnections hook 獲取手柄連接
import { useHandleConnections } from '@xyflow/react';

function CustomNode({ id }) {
  const connections = useHandleConnections({
    type: 'target',
    id: 'input-1',
  });

  console.log('Connected edges:', connections);

  return (
    <div>
      <Handle type="target" position={Position.Left} id="input-1" />
      <div>Node {id}</div>
      <Handle type="source" position={Position.Right} id="output-1" />
    </div>
  );
}
```

### 屬性說明

- **id** - 手柄的唯一標識符（當節點有多個相同類型的手柄時必需）
- **nodeId** - 手柄所屬的節點 ID
- **x, y** - 手柄在畫布上的絕對座標
- **position** - 手柄在節點上的位置（Left, Right, Top, Bottom）
- **type** - 手柄類型：
  - `source` - 源手柄（連接的起點）
  - `target` - 目標手柄（連接的終點）
- **width, height** - 手柄的尺寸

### 相關類型

- [Position](#position) - 位置枚舉
- [Node](#node) - 節點可以包含多個手柄
- `HandleConnection` - 手柄連接類型
- `useHandleConnections` hook - 獲取手柄的連接

---

## 附錄

### 常用輔助類型

#### XYPosition
```typescript
type XYPosition = {
  x: number;
  y: number;
};
```

#### Rect
```typescript
type Rect = {
  x: number;
  y: number;
  width: number;
  height: number;
};
```

#### Dimensions
```typescript
type Dimensions = {
  width: number;
  height: number;
};
```

### 最佳實踐

1. **使用 TypeScript 泛型** - 為 Node 和 Edge 定義自訂資料類型
   ```typescript
   type MyNodeData = { label: string; value: number };
   type MyNode = Node<MyNodeData>;
   ```

2. **使用 useCallback** - 包裝事件處理器以避免不必要的重新渲染
   ```typescript
   const onConnect = useCallback((connection: Connection) => {
     setEdges((eds) => addEdge(connection, eds));
   }, []);
   ```

3. **使用工具函數** - 利用 React Flow 提供的工具函數
   - `applyNodeChanges` - 應用節點變更
   - `applyEdgeChanges` - 應用邊緣變更
   - `addEdge` - 將連接轉換為邊緣

4. **正確處理狀態** - 使用受控組件模式
   ```typescript
   const [nodes, setNodes] = useState<Node[]>([]);
   const [edges, setEdges] = useState<Edge[]>([]);

   const onNodesChange = useCallback(
     (changes: NodeChange[]) => setNodes((nds) => applyNodeChanges(changes, nds)),
     []
   );

   const onEdgesChange = useCallback(
     (changes: EdgeChange[]) => setEdges((eds) => applyEdgeChanges(changes, eds)),
     []
   );
   ```

### 常見問題

**Q: 為什麼不能直接設置節點的 width 和 height？**
A: 這些屬性由 React Flow 內部計算。使用 `style` 或 `className` 屬性來控制節點大小。

**Q: 如何創建自訂節點類型？**
A: 創建一個接收 `NodeProps<YourNodeType>` 的組件，然後在 `nodeTypes` 中註冊它。

**Q: Connection 和 Edge 有什麼區別？**
A: `Connection` 是最小的連接描述（只有源、目標和手柄 ID），而 `Edge` 包含完整的渲染資訊（樣式、標籤、標記等）。

**Q: 如何處理多個手柄？**
A: 為每個手柄設置唯一的 `id` 屬性，並在創建邊緣時使用 `sourceHandle` 和 `targetHandle` 指定連接的手柄。

---

## 相關資源

- [React Flow 官方文檔](https://reactflow.dev)
- [React Flow GitHub](https://github.com/xyflow/xyflow)
- [React Flow 範例](https://reactflow.dev/examples)
- [React Flow API 參考](https://reactflow.dev/api-reference)

---

**最後更新**: 2025-12-03
**維護者**: LLM Documentation Team

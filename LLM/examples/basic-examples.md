# React Flow 基礎範例文檔

本文檔整理了 React Flow 的五個基礎範例，涵蓋從基本流程圖到高級功能的應用。

---

## 目錄

1. [Basic - 基礎流程圖](#1-basic---基礎流程圖)
2. [CustomNode - 自定義節點](#2-customnode---自定義節點)
3. [EdgeTypes - 邊類型](#3-edgetypes---邊類型)
4. [SaveRestore - 保存和恢復](#4-saverestore---保存和恢復)
5. [Validation - 連接驗證](#5-validation---連接驗證)
6. [Layouting - Dagre 自動佈局](#6-layouting---dagre-自動佈局)

---

## 1. Basic - 基礎流程圖

### 功能概述

這是最基礎的 React Flow 範例，展示了：
- 基本的節點和邊的創建
- 節點拖拽和選擇
- 動態更新節點位置和樣式
- 添加/刪除節點和邊
- 視口控制和變換

### 核心代碼

#### 初始化節點和邊

```tsx
const initialNodes: Node[] = [
  {
    id: '1',
    type: 'input',
    data: { label: 'Node 1' },
    position: { x: 250, y: 5 },
    className: 'light',
  },
  {
    id: '2',
    data: { label: 'Node 2' },
    position: { x: 100, y: 100 },
    className: 'light',
  },
  {
    id: '3',
    data: { label: 'Node 3' },
    position: { x: 400, y: 100 },
    className: 'light',
  },
  {
    id: '4',
    data: { label: 'Node 4' },
    position: { x: 400, y: 200 },
    className: 'light',
  },
];

const initialEdges: Edge[] = [
  { id: 'e1-2', source: '1', target: '2', animated: true },
  { id: 'e1-3', source: '1', target: '3' },
];
```

**說明：**
- `type: 'input'`：輸入類型節點，只有輸出連接點
- `animated: true`：邊會顯示動畫效果
- `position`：節點在畫布上的 x, y 座標
- `className`：自定義樣式類名

#### 使用 useReactFlow Hook

```tsx
const {
  addNodes,      // 添加節點
  setNodes,      // 設置節點
  getNodes,      // 獲取節點
  setEdges,      // 設置邊
  getEdges,      // 獲取邊
  deleteElements,  // 刪除元素
  updateNodeData,  // 更新節點數據
  toObject,      // 轉換為對象
  setViewport,   // 設置視口
  fitView,       // 適應視圖
} = useReactFlow();
```

**說明：**
- `useReactFlow` 提供了操作流程圖的各種方法
- 必須在 `ReactFlowProvider` 內部使用

#### 動態更新節點位置

```tsx
const updatePos = () => {
  setNodes((nodes) =>
    nodes.map((node) => {
      return {
        ...node,
        position: {
          x: Math.random() * 400,
          y: Math.random() * 400,
        },
      };
    })
  );
};
```

**說明：**
- 使用函數式更新確保基於最新狀態
- 隨機生成新的位置座標

#### 刪除選中的元素

```tsx
const deleteSelectedElements = useCallback(() => {
  const selectedNodes = getNodes().filter((node) => node.selected);
  const selectedEdges = getEdges().filter((edge) => edge.selected);
  deleteElements({ nodes: selectedNodes, edges: selectedEdges });
}, [deleteElements]);
```

**說明：**
- 過濾出被選中的節點和邊
- 使用 `deleteElements` 批量刪除

#### ReactFlow 組件配置

```tsx
<ReactFlow
  defaultNodes={initialNodes}
  defaultEdges={initialEdges}
  onNodesChange={console.log}
  onNodeClick={onNodeClick}
  onNodeDragStop={onNodeDragStop}
  minZoom={0.2}
  maxZoom={4}
  fitView
  fitViewOptions={fitViewOptions}
  selectNodesOnDrag={false}
  elevateEdgesOnSelect
  elevateNodesOnSelect={false}
  nodeDragThreshold={0}
>
  <Background variant={BackgroundVariant.Dots} />
  <MiniMap />
  <Controls />
  <Panel position="top-right">
    <button onClick={resetTransform}>reset transform</button>
    <button onClick={updatePos}>change pos</button>
    {/* 更多控制按鈕 */}
  </Panel>
</ReactFlow>
```

**說明：**
- `fitView`：自動調整視圖以顯示所有節點
- `minZoom/maxZoom`：限制縮放範圍
- `selectNodesOnDrag={false}`：拖拽時不自動選擇節點
- `elevateEdgesOnSelect`：選中時提升邊的層級
- `Background`：添加背景網格或點
- `MiniMap`：小地圖導航
- `Controls`：縮放和適應視圖控制
- `Panel`：自定義面板，可放置在任意位置

### 關鍵學習點

1. **ReactFlowProvider 包裝**：使用 `useReactFlow` 必須在 Provider 內
2. **事件處理**：支持多種事件（點擊、拖拽、選擇等）
3. **動態更新**：通過 `setNodes` 和 `setEdges` 更新狀態
4. **視口控制**：`fitView`、`setViewport` 控制視圖

---

## 2. CustomNode - 自定義節點

### 功能概述

展示如何創建自定義節點類型：
- 自定義節點組件
- 多個輸出連接點（handles）
- 節點內部交互（顏色選擇器）
- 動態更新背景顏色

### 核心代碼

#### 定義自定義節點類型

```tsx
export type ColorSelectorNode = Node<
  { color: string; onChange: (event: ChangeEvent<HTMLInputElement>) => void },
  'selectorNode'
>;
export type MyNode = BuiltInNode | ColorSelectorNode;
```

**說明：**
- 使用 TypeScript 泛型定義節點數據結構
- 第一個參數是 data 的類型
- 第二個參數是節點類型的字符串字面量

#### 創建自定義節點組件

```tsx
function ColorSelectorNode({ data, isConnectable }: NodeProps<ColorSelectorNode>) {
  return (
    <>
      {/* 輸入連接點 */}
      <Handle
        type="target"
        position={Position.Left}
        style={targetHandleStyle}
        onConnect={onConnect}
      />

      {/* 節點內容 */}
      <div>
        Custom Color Picker Node: <strong>{data.color}</strong>
      </div>
      <input
        className="nodrag nokey"
        type="color"
        onChange={data.onChange}
        defaultValue={data.color}
      />

      {/* 多個輸出連接點 */}
      <Handle
        type="source"
        position={Position.Right}
        id="a"
        style={sourceHandleStyleA}
        isConnectable={isConnectable}
      />
      <Handle
        type="source"
        position={Position.Right}
        id="b"
        style={sourceHandleStyleB}
        isConnectable={isConnectable}
      />
    </>
  );
}
```

**說明：**
- `Handle`：連接點組件
  - `type="target"`：輸入連接點
  - `type="source"`：輸出連接點
  - `id`：多個同類型 handle 需要唯一 id
  - `position`：連接點位置（Left/Right/Top/Bottom）
- `className="nodrag nokey"`：
  - `nodrag`：防止拖動輸入框時移動節點
  - `nokey`：防止捕獲鍵盤事件
- 使用 `memo` 優化性能

#### 註冊自定義節點類型

```tsx
const nodeTypes: NodeTypes = {
  selectorNode: ColorSelectorNode,
};

<ReactFlow
  nodes={nodes}
  edges={edges}
  nodeTypes={nodeTypes}
  // ...其他 props
/>
```

**說明：**
- 在 `nodeTypes` 對象中註冊自定義節點
- 鍵名對應節點的 `type` 屬性

#### 動態更新節點數據

```tsx
useEffect(() => {
  const onChange = (event: ChangeEvent<HTMLInputElement>) => {
    setNodes((nds) =>
      nds.map((node) => {
        if (node.id !== '2' || node.type !== 'selectorNode') {
          return node;
        }

        const color = event.target.value;
        setBgColor(color);

        return {
          ...node,
          data: {
            ...node.data,
            color,
          },
        };
      })
    );
  };

  setNodes([
    {
      id: '2',
      type: 'selectorNode',
      data: { onChange: onChange, color: initBgColor },
      style: { border: '1px solid #777', padding: 10 },
      position: { x: 250, y: 50 },
    },
    // ...其他節點
  ]);
}, []);
```

**說明：**
- 在 `useEffect` 中初始化節點
- 將事件處理器傳入節點 data
- 更新節點時保持不可變性

#### 自定義 MiniMap 顏色

```tsx
<MiniMap<MyNode>
  nodeStrokeColor={(n: MyNode): string => {
    if (n.type === 'input') return '#0041d0';
    if (n.type === 'selectorNode') return bgColor;
    if (n.type === 'output') return '#ff0072';
    return '#eee';
  }}
  nodeColor={(n: MyNode): string => {
    if (n.type === 'selectorNode') return bgColor;
    return '#fff';
  }}
/>
```

**說明：**
- `nodeStrokeColor`：節點邊框顏色
- `nodeColor`：節點填充顏色
- 可根據節點類型動態設置顏色

#### 網格對齊

```tsx
const snapGrid: SnapGrid = [16, 16];

<ReactFlow
  snapToGrid={true}
  snapGrid={snapGrid}
  // ...
/>
```

**說明：**
- `snapToGrid`：啟用網格對齊
- `snapGrid`：網格大小 [x, y]

### 關鍵學習點

1. **自定義節點組件**：使用 `Handle` 創建連接點
2. **多輸出點**：同一節點可以有多個 handle，需要唯一 id
3. **交互性**：節點內可以包含交互元素（輸入框、按鈕等）
4. **阻止事件傳播**：使用 `nodrag` 和 `nokey` 類名
5. **類型安全**：使用 TypeScript 定義節點類型

---

## 3. EdgeTypes - 邊類型

### 功能概述

展示不同類型的邊和連接方式：
- 多種邊類型（default, step, smoothstep, straight, simplebezier）
- 不同的連接點位置組合
- 批量生成節點和邊

### 核心代碼

#### 邊類型

React Flow 支持以下內建邊類型：

```tsx
const edgeTypes = ['default', 'step', 'smoothstep', 'straight', 'simplebezier'];
```

**說明：**
- `default`：默認貝塞爾曲線
- `step`：階梯式直角連接
- `smoothstep`：平滑的階梯式連接
- `straight`：直線連接
- `simplebezier`：簡單貝塞爾曲線

#### 連接點位置組合

```tsx
const sourceTargetPositions = [
  { source: Position.Bottom, target: Position.Top },
  { source: Position.Right, target: Position.Left },
];
```

**說明：**
- `source`：源節點的連接點位置
- `target`：目標節點的連接點位置
- 不同組合會產生不同的邊路徑

#### 批量生成元素

```tsx
export function getElements(): { nodes: Node[]; edges: Edge[] } {
  const initialElements = { nodes: [] as Node[], edges: [] as Edge[] };

  for (let sourceTargetIndex = 0; sourceTargetIndex < sourceTargetPositions.length; sourceTargetIndex++) {
    const currSourceTargetPos = sourceTargetPositions[sourceTargetIndex];

    for (let edgeTypeIndex = 0; edgeTypeIndex < edgeTypes.length; edgeTypeIndex++) {
      const currEdgeType = edgeTypes[edgeTypeIndex];

      for (let offsetIndex = 0; offsetIndex < offsets.length; offsetIndex++) {
        const currOffset = offsets[offsetIndex];

        // 創建源節點
        const sourceNode: Node = {
          id: sourceId,
          style,
          data: sourceData,
          position: sourcePosition,
          sourcePosition: currSourceTargetPos.source,
          targetPosition: currSourceTargetPos.target,
        };

        // 創建目標節點
        const targetNode: Node = {
          id: targetId,
          style,
          data: targetData,
          position: targetPosition,
          sourcePosition: currSourceTargetPos.source,
          targetPosition: currSourceTargetPos.target,
        };

        // 創建邊
        const edge: Edge = {
          id: `e${sourceId}-${targetId}`,
          source: sourceId,
          target: targetId,
          type: currEdgeType,
          animated: sourceTargetIndex === 0,
        };

        initialElements.nodes.push(sourceNode, targetNode);
        initialElements.edges.push(edge);
      }
    }
  }

  return initialElements;
}
```

**說明：**
- 三層循環生成不同組合的節點和邊
- `sourcePosition` 和 `targetPosition`：定義節點的連接點位置
- `type`：指定邊的類型
- `animated`：邊的動畫效果

#### 自定義鍵盤快捷鍵

```tsx
const multiSelectionKeyCode = ['ShiftLeft', 'ShiftRight'];
const deleteKeyCode = ['AltLeft+KeyD', 'Backspace'];

<ReactFlow
  selectionKeyCode="a+s"
  multiSelectionKeyCode={multiSelectionKeyCode}
  deleteKeyCode={deleteKeyCode}
  zoomActivationKeyCode="z"
/>
```

**說明：**
- `selectionKeyCode`：觸發選擇模式的鍵
- `multiSelectionKeyCode`：多選鍵（按住時可多選）
- `deleteKeyCode`：刪除快捷鍵，可以是陣列
- `zoomActivationKeyCode`：縮放激活鍵

#### 連接處理

```tsx
const [nodes, , onNodesChange] = useNodesState(initialNodes);
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

const onConnect = useCallback(
  (params: Connection | Edge) => setEdges((eds) => addEdge(params, eds)),
  [setEdges]
);

<ReactFlow
  nodes={nodes}
  edges={edges}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
  onConnect={onConnect}
/>
```

**說明：**
- `useNodesState` 和 `useEdgesState`：內建的狀態管理 hooks
- 自動處理節點/邊的添加、刪除、更新
- `onConnect`：當創建新連接時調用
- `addEdge`：輔助函數，添加新邊到邊數組

### 關鍵學習點

1. **邊類型**：五種內建邊類型適應不同視覺需求
2. **連接點位置**：影響邊的路徑計算
3. **鍵盤快捷鍵**：高度可定制的鍵盤操作
4. **批量生成**：適合測試和展示

---

## 4. SaveRestore - 保存和恢復

### 功能概述

展示如何保存和恢復流程圖狀態：
- 保存流程圖到本地存儲
- 從本地存儲恢復流程圖
- 保存視口狀態（位置和縮放）

### 核心代碼

#### 配置本地存儲

```tsx
import localforage from 'localforage';

localforage.config({
  name: 'react-flow',
  storeName: 'flows',
});

const flowKey = 'example-flow';
```

**說明：**
- `localforage`：IndexedDB 的封裝，提供更好的存儲體驗
- `name`：數據庫名稱
- `storeName`：存儲表名
- `flowKey`：存儲鍵名

#### 保存流程圖

```tsx
const { setViewport, toObject } = useReactFlow();

const onSave = useCallback(() => {
  const flow = toObject();
  localforage.setItem(flowKey, flow);
}, [toObject]);
```

**說明：**
- `toObject()`：將流程圖轉換為可序列化的對象
- 包含節點、邊和視口信息
- 返回格式：
  ```typescript
  {
    nodes: Node[],
    edges: Edge[],
    viewport: { x: number, y: number, zoom: number }
  }
  ```

#### 恢復流程圖

```tsx
const onRestore = useCallback(() => {
  const restoreFlow = async () => {
    const flow: ReactFlowJsonObject | null = await localforage.getItem(flowKey);

    if (flow) {
      const { x, y, zoom } = flow.viewport;

      setNodes(flow.nodes || []);
      setEdges(flow.edges || []);
      setViewport({ x, y, zoom: zoom || 0 });
    }
  };

  restoreFlow();
}, [setNodes, setEdges, setViewport]);
```

**說明：**
- 從本地存儲讀取流程圖對象
- 分別恢復節點、邊和視口狀態
- `setViewport`：恢復畫布的位置和縮放級別

#### 添加節點

```tsx
const getNodeId = () => `randomnode_${+new Date()}`;

const onAdd = useCallback(() => {
  const newNode = {
    id: `random_node-${getNodeId()}`,
    data: { label: 'Added node' },
    position: {
      x: Math.random() * window.innerWidth - 100,
      y: Math.random() * window.innerHeight,
    },
  };
  setNodes((nds) => nds.concat(newNode));
}, [setNodes]);
```

**說明：**
- 使用時間戳生成唯一 ID
- 隨機位置放置新節點
- 使用 `concat` 或展開運算符添加節點

#### 主組件

```tsx
const SaveRestore = () => {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  const onConnect = useCallback(
    (params: Connection | Edge) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  return (
    <ReactFlowProvider>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
      >
        <Controls setNodes={setNodes} setEdges={setEdges} />
      </ReactFlow>
    </ReactFlowProvider>
  );
};
```

**說明：**
- 必須使用 `ReactFlowProvider` 包裝
- 將 `setNodes` 和 `setEdges` 傳遞給控制組件
- 使用內建的狀態管理 hooks

### 關鍵學習點

1. **序列化**：`toObject()` 將流程圖轉換為 JSON
2. **持久化**：使用 localforage 存儲到 IndexedDB
3. **視口恢復**：不僅恢復內容，還恢復用戶視角
4. **異步操作**：存儲操作是異步的
5. **完整狀態**：包括節點、邊、視口三部分

---

## 5. Validation - 連接驗證

### 功能概述

展示如何驗證和控制節點間的連接：
- 自定義連接驗證規則
- 限制連接目標
- 監聽連接生命週期事件
- 顯示連接狀態信息
- 重新連接邊

### 核心代碼

#### 連接驗證函數

```tsx
const isValidConnection: IsValidConnection = (connection) => {
  return connection.target === 'B';
};

<ReactFlow
  isValidConnection={isValidConnection}
  // ...
/>
```

**說明：**
- `isValidConnection`：驗證函數，返回布爾值
- 只允許連接到節點 'B'
- 可以根據 `connection` 對象的任何屬性進行驗證
- `connection` 包含：`source`, `target`, `sourceHandle`, `targetHandle`

#### 自定義連接點行為

```tsx
const CustomInput: FC<NodeProps> = () => (
  <>
    <div>Only connectable with B</div>
    <Handle type="source" position={Position.Right} />
  </>
);

const CustomNode: FC<NodeProps> = ({ id }) => (
  <>
    <Handle
      type="target"
      position={Position.Top}
      isConnectableStart={false}  // 不能作為連接起點
    />
    <div>{id}</div>
    <Handle type="source" position={Position.Right} />
  </>
);
```

**說明：**
- `isConnectableStart={false}`：禁止從此 handle 開始連接
- 只能作為連接的目標，不能作為源
- 適用於單向流程控制

#### 連接生命週期事件

```tsx
const [value, setValue] = useState(0);

const onConnectStart: OnConnectStart = useCallback(
  (event, params) => {
    console.log('on connect start', params, event, value);
    setValue(1);
  },
  [value]
);

const onConnect: OnConnect = useCallback(
  (params) => {
    console.log('on connect', params);
    setEdges((eds) => addEdge(params, eds));
  },
  [setEdges]
);

const onConnectEnd: OnConnectEnd = useCallback(
  (event) => {
    console.log('on connect end', event, value);
    setValue(0);
  },
  [value]
);

<ReactFlow
  onConnectStart={onConnectStart}
  onConnect={onConnect}
  onConnectEnd={onConnectEnd}
  // ...
/>
```

**說明：**
- `onConnectStart`：開始拖拽連接時觸發
  - `params` 包含源節點和 handle 信息
- `onConnect`：成功建立連接時觸發
  - 只在驗證通過後觸發
- `onConnectEnd`：連接操作結束時觸發
  - 無論成功或失敗都會觸發

#### 重新連接邊

```tsx
import { reconnectEdge } from '@xyflow/react';

const onReconnect = useCallback(
  (oldEdge: Edge, newConnection: Connection) =>
    setEdges((els) => reconnectEdge(oldEdge, newConnection, els)),
  [setEdges]
);

<ReactFlow
  onReconnect={onReconnect}
  // ...
/>
```

**說明：**
- `onReconnect`：當拖拽已存在的邊到新目標時觸發
- `reconnectEdge`：輔助函數，更新邊的連接
- 需要傳入舊邊、新連接和邊數組

#### 顯示連接狀態

```tsx
import { ReactFlowState, useStore } from '@xyflow/react';
import { shallow } from 'zustand/shallow';

const selector = (state: ReactFlowState) => ({
  connectionPosition: state.connectionPosition,
  connectionStatus: state.connectionStatus,
  connectionStartNodeId: state.connectionStartHandle?.nodeId,
  connectionStartHandleType: state.connectionStartHandle?.type,
  connectionEndNodeId: state.connectionEndHandle?.nodeId,
  connectionEndHandleType: state.connectionEndHandle?.type,
});

function ConnectionStatus() {
  const {
    connectionPosition,
    connectionStatus,
    connectionStartNodeId,
    connectionStartHandleType,
    connectionEndNodeId,
    connectionEndHandleType,
  } = useStore(selector, shallow);

  if (!connectionPosition) {
    return null;
  }

  return (
    <div className={styles.connectionstatus}>
      <div><strong>connection info</strong></div>
      <div>position: {JSON.stringify(connectionPosition)}</div>
      <div>status: {connectionStatus}</div>
      <div>from node id: {connectionStartNodeId}</div>
      <div>from handle type: {connectionStartHandleType}</div>
      <div>to node id: {connectionEndNodeId}</div>
      <div>to handle type: {connectionEndHandleType}</div>
    </div>
  );
}
```

**說明：**
- `useStore`：訪問 React Flow 內部狀態
- `shallow`：淺比較優化，避免不必要的重渲染
- `connectionPosition`：當前連接線的鼠標位置
- `connectionStatus`：連接狀態（'valid' 或 'invalid'）
- 實時顯示連接信息，用於調試和用戶反饋

#### 刪除前確認

```tsx
const onBeforeDelete: OnBeforeDelete = useCallback(async () => {
  // 可以添加確認邏輯
  return true;  // 返回 true 允許刪除
}, []);

<ReactFlow
  onBeforeDelete={onBeforeDelete}
  // ...
/>
```

**說明：**
- `onBeforeDelete`：刪除元素前的鉤子
- 異步函數，可以執行確認對話框
- 返回 `true` 允許刪除，`false` 阻止刪除

### 關鍵學習點

1. **連接驗證**：`isValidConnection` 控制哪些連接是允許的
2. **Handle 配置**：`isConnectableStart` 控制連接方向
3. **生命週期事件**：三個階段（start/connect/end）完整控制
4. **狀態訪問**：`useStore` 訪問內部狀態
5. **重新連接**：支持拖拽邊到新目標
6. **刪除控制**：`onBeforeDelete` 提供刪除前的攔截點

---

## 總結

### 五個範例的學習路徑

1. **Basic**：理解基礎概念和 API
2. **CustomNode**：學習自定義和擴展
3. **EdgeTypes**：掌握不同連接類型
4. **SaveRestore**：實現數據持久化
5. **Validation**：添加業務邏輯和驗證

### 核心概念對比

| 範例        | 主要 Hooks                       | 主要組件        | 核心功能       |
| ----------- | -------------------------------- | --------------- | -------------- |
| Basic       | `useReactFlow`                   | Panel, Controls | 基礎操作 API   |
| CustomNode  | `useNodesState`, `useEdgesState` | 自定義 Node     | 自定義節點類型 |
| EdgeTypes   | `useNodesState`, `useEdgesState` | -               | 邊類型展示     |
| SaveRestore | `useReactFlow`                   | -               | 序列化和持久化 |
| Validation  | `useStore`                       | 自定義 Node     | 連接驗證和狀態 |

### 最佳實踐

1. **使用 TypeScript**：提供類型安全和更好的開發體驗
2. **使用 useCallback**：優化事件處理器性能
3. **使用 memo**：優化自定義組件
4. **ReactFlowProvider**：需要使用 `useReactFlow` 時必須包裝
5. **不可變更新**：使用展開運算符或函數式更新
6. **唯一 ID**：節點和邊需要唯一的 ID
7. **Handle ID**：同一節點的多個同類型 handle 需要唯一 ID

### 常用 Hooks 總結

- `useReactFlow()`：訪問核心 API（必須在 Provider 內）
- `useNodesState(initialNodes)`：管理節點狀態
- `useEdgesState(initialEdges)`：管理邊狀態
- `useStore(selector)`：訪問內部狀態

### 常用輔助函數

- `addEdge(connection, edges)`：添加新邊
- `reconnectEdge(oldEdge, newConnection, edges)`：重新連接邊
- `applyNodeChanges(changes, nodes)`：應用節點變更
- `applyEdgeChanges(changes, edges)`：應用邊變更

### 進階主題

學習完這五個基礎範例後，可以探索：

1. **佈局算法**：自動排列節點（dagre, elk）- 參考 [dagre-layout.md](./dagre-layout.md)
2. **子流程**：嵌套的流程圖
3. **自定義邊**：創建自定義邊組件
4. **性能優化**：處理大量節點
5. **拖拽添加**：從外部拖拽添加節點
6. **多實例**：同一頁面多個流程圖
7. **協作編輯**：實時多人協作

---

## 6. Layouting - Dagre 自動佈局

### 功能概述

使用 Dagre 圖形佈局庫為 React Flow 提供自動佈局功能：
- 垂直（上到下）和水平（左到右）自動佈局
- 動態計算節點位置
- 支持不同的佈局配置選項
- 與 React Flow 完美整合

> **詳細文檔**：請參考 [dagre-layout.md](./dagre-layout.md) 獲取完整的 Dagre 使用指南、配置選項和最佳實踐。

### 快速範例

#### 安裝

```bash
npm install @dagrejs/dagre
```

#### 核心代碼

```typescript
import dagre from 'dagre';
import { Position } from '@xyflow/react';

// 創建 Dagre 圖實例
const dagreGraph = new dagre.graphlib.Graph();
dagreGraph.setDefaultEdgeLabel(() => ({}));

// 佈局函數
const onLayout = (direction: string) => {
  const isHorizontal = direction === 'LR';

  // 設置佈局方向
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

  // 應用計算出的位置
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

#### 使用示例

```typescript
import { ReactFlow, ReactFlowProvider, Panel } from '@xyflow/react';

const LayoutFlow = () => {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  const { fitView } = useReactFlow();

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onInit={() => onLayout('TB')} // 初始化時自動佈局
      onNodesChange={onNodesChange}
      onEdgesChange={onEdgesChange}
    >
      <Panel position="top-right">
        <button onClick={() => onLayout('TB')}>垂直佈局</button>
        <button onClick={() => onLayout('LR')}>水平佈局</button>
        <button onClick={() => fitView()}>適應視圖</button>
      </Panel>
    </ReactFlow>
  );
};

export default () => (
  <ReactFlowProvider>
    <LayoutFlow />
  </ReactFlowProvider>
);
```

### 關鍵特性

1. **自動佈局**：自動計算節點位置，無需手動指定
2. **多種方向**：支持 TB（上下）、BT（下上）、LR（左右）、RL（右左）
3. **可配置**：豐富的配置選項控制間距、對齊等
4. **高效能**：使用經過優化的算法快速計算佈局

### 配置選項示例

```typescript
// 自定義佈局配置
dagreGraph.setGraph({
  rankdir: 'TB',      // 方向
  nodesep: 50,        // 節點間距
  ranksep: 50,        // 層級間距
  marginx: 20,        // 左右邊距
  marginy: 20         // 上下邊距
});
```

### 使用場景

- **層次圖**：組織架構、類別層次
- **流程圖**：業務流程、工作流
- **依賴圖**：模塊依賴、數據流
- **決策樹**：邏輯分支、決策路徑

### 學習資源

- **詳細文檔**：[dagre-layout.md](./dagre-layout.md)
- **Dagre Wiki**：https://github.com/dagrejs/dagre/wiki
- **xyflow 範例**：`examples/react/src/examples/Layouting/`

---

**文檔版本**：1.1
**創建日期**：2025-12-03
**更新日期**：2025-12-03
**適用版本**：React Flow v11+

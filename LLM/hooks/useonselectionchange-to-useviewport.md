# React Flow Hooks API Reference (Part 3)

本文檔涵蓋以下 React Flow Hooks:
- useOnSelectionChange()
- useOnViewportChange()
- useReactFlow()
- useStore()
- useStoreApi()
- useUpdateNodeInternals()
- useViewport()

---

## useOnSelectionChange()

**來源**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useOnSelectionChange.ts)

### 用途和描述

`useOnSelectionChange` hook 讓你能夠監聽節點和邊的選擇變化。顧名思義，當節點或邊的選擇狀態發生變化時，你提供的回調函數就會被調用。

### 簽名

**參數**:

| 參數           | 類型                                        | 描述             |
| -------------- | ------------------------------------------- | ---------------- |
| `[0].onChange` | `OnSelectionChangeFunc<NodeType, EdgeType>` | 要註冊的處理函數 |

**返回值**: `void`

### 使用範例

```tsx
import { useState, useCallback } from 'react';
import { ReactFlow, useOnSelectionChange } from '@xyflow/react';

function SelectionDisplay() {
  const [selectedNodes, setSelectedNodes] = useState([]);
  const [selectedEdges, setSelectedEdges] = useState([]);

  // 傳遞的處理函數必須被 memoized，否則 hook 將無法正常工作
  const onChange = useCallback(({ nodes, edges }) => {
    setSelectedNodes(nodes.map((node) => node.id));
    setSelectedEdges(edges.map((edge) => edge.id));
  }, []);

  useOnSelectionChange({
    onChange,
  });

  return (
    <div>
      <p>Selected nodes: {selectedNodes.join(', ')}</p>
      <p>Selected edges: {selectedEdges.join(', ')}</p>
    </div>
  );
}
```

### TypeScript 類型定義

```typescript
type OnSelectionChangeFunc<NodeType, EdgeType> = ({
  nodes,
  edges,
}: {
  nodes: NodeType[];
  edges: EdgeType[];
}) => void;
```

### 重要注意事項

⚠️ **警告**: 你需要將傳遞的 `onChange` 處理函數進行 memoize（使用 `useCallback`），否則 hook 將無法正常工作。

- 此 hook 只能在 `<ReactFlowProvider />` 或 `<ReactFlow />` 組件的子組件中使用

---

## useOnViewportChange()

**來源**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useOnViewportChange.ts)

### 用途和描述

`useOnViewportChange` hook 讓你能夠監聽視口（viewport）的變化，例如平移和縮放。你可以為視口變化的每個階段提供回調函數：`onStart`、`onChange` 和 `onEnd`。

### 簽名

**參數**:

| 參數            | 類型               | 描述                 |
| --------------- | ------------------ | -------------------- |
| `[0].onStart?`  | `OnViewportChange` | 當視口開始變化時調用 |
| `[0].onChange?` | `OnViewportChange` | 當視口正在變化時調用 |
| `[0].onEnd?`    | `OnViewportChange` | 當視口停止變化時調用 |

**返回值**: `void`

### 使用範例

```tsx
import { useCallback } from 'react';
import { useOnViewportChange } from '@xyflow/react';
import type { Viewport } from '@xyflow/react';

function ViewportChangeLogger() {
  useOnViewportChange({
    onStart: (viewport: Viewport) => console.log('start', viewport),
    onChange: (viewport: Viewport) => console.log('change', viewport),
    onEnd: (viewport: Viewport) => console.log('end', viewport),
  });

  return null;
}
```

### TypeScript 類型定義

```typescript
type OnViewportChange = (viewport: Viewport) => void;

type Viewport = {
  x: number;
  y: number;
  zoom: number;
};
```

### 重要注意事項

- 此 hook 只能在 `<ReactFlowProvider />` 或 `<ReactFlow />` 組件的子組件中使用
- 你可以選擇性地提供 `onStart`、`onChange` 和 `onEnd` 中的任意一個或多個

---

## useReactFlow()

**來源**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useReactFlow.ts)

### 用途和描述

此 hook 返回一個 `ReactFlowInstance`，可用於更新節點和邊、操作視口或查詢流的當前狀態。

### 簽名

**參數**: 此函數不接受任何參數

**返回值**: `ReactFlowInstance<NodeType, EdgeType>`

### 使用範例

```tsx
import { useCallback, useState } from 'react';
import { useReactFlow } from '@xyflow/react';

export function NodeCounter() {
  const reactFlow = useReactFlow();
  const [count, setCount] = useState(0);

  const countNodes = useCallback(() => {
    setCount(reactFlow.getNodes().length);
    // 如果你在 useEffect 或 useCallback 中使用它，需要將其作為依賴項傳遞
    // 因為在首次渲染時，它尚未初始化，某些功能可能無法使用
  }, [reactFlow]);

  return (
    <div>
      <button onClick={countNodes}>Update count</button>
      <p>There are {count} nodes in the flow.</p>
    </div>
  );
}
```

### TypeScript 類型定義

```typescript
const reactFlow = useReactFlow<CustomNodeType, CustomEdgeType>();
```

此 hook 接受自定義節點和邊類型的泛型類型參數。

### 重要注意事項

- 此 hook 只能在 `<ReactFlowProvider />` 或 `<ReactFlow />` 組件的子組件中使用
- 與 `useNodes` 或 `useEdges` 不同，此 hook **不會**在狀態變化時導致組件重新渲染。相反，你可以在需要時通過使用此 hook 返回的 `ReactFlowInstance` 上的方法來查詢狀態

---

## useStore()

**來源**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useStore.ts)

### 用途和描述

此 hook 可用於訂閱 React Flow 組件的內部狀態變化。`useStore` hook 是從 [Zustand](https://github.com/pmndrs/zustand) 狀態管理庫重新導出的，因此你應該查看他們的文檔以獲取更多詳細信息。

⚠️ **注意**: 此 hook 應僅在沒有其他方法訪問內部狀態時使用。對於許多常見用例，有專門的 hooks 可用，例如 `useReactFlow`、`useViewport` 等。

### 簽名

**參數**:

| 參數          | 類型                                        | 描述                                                                                                                        |
| ------------- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `selector`    | `(state: ReactFlowState) => StateSlice`     | 返回流內部狀態切片的選擇器函數。僅提取或轉換所需的狀態是避免不必要重新渲染的良好實踐                                        |
| `equalityFn?` | `(a: StateSlice, b: StateSlice) => boolean` | 用於比較前一個和下一個值的函數。這對於防止不必要的重新渲染非常有用。好的默認選擇是使用 `Object.is` 或導入 `zustand/shallow` |

**返回值**: `StateSlice` - 選定的狀態切片

### 使用範例

#### 基本使用

```tsx
import { ReactFlow, useStore } from '@xyflow/react';

const nodesLengthSelector = (state) => state.nodes.length || 0;

const NodesLengthDisplay = () => {
  const nodesLength = useStore(nodesLengthSelector);

  return <div>The current number of nodes is: {nodesLength}</div>;
};

function Flow() {
  return (
    <ReactFlow nodes={[...]}>
      <NodesLengthDisplay />
    </ReactFlow>
  );
}
```

#### 觸發 store actions

```tsx
import { useStore } from '@xyflow/react';

const setMinZoomSelector = (state) => state.setMinZoom;

function MinZoomSetter() {
  const setMinZoom = useStore(setMinZoomSelector);

  return <button onClick={() => setMinZoom(6)}>set min zoom</button>;
}
```

### TypeScript 類型定義

```typescript
const nodes = useStore((s: ReactFlowState<CustomNodeType>) => s.nodes);
```

此 hook 可以通過類型化選擇器函數來進行類型化。

### 重要注意事項

- 此範例會急切地計算節點數量。每當流中的節點數量發生變化時，`<NodesLengthDisplay />` 組件將重新渲染
- 這與 `useStoreApi` hook 中的範例形成對比，後者僅在單擊按鈕時計算節點數量
- 選擇是按需計算值還是訂閱變化是一種平衡。一方面，在事件處理程序中進行過多的繁重計算可能會使應用程序感覺遲鈍或無響應。另一方面，急切地計算值可能會導致緩慢或不必要的重新渲染
- 我們提供此 hook 和 `useStoreApi`，以便你可以選擇最適合你用例的方法

---

## useStoreApi()

**來源**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useStore.ts)

### 用途和描述

在某些情況下，你可能需要直接訪問 store。此 hook 返回 store 對象，可用於按需訪問狀態或派發操作。

⚠️ **注意**: 此 hook 應僅在沒有其他方法訪問內部狀態時使用。對於許多常見用例，有專門的 hooks 可用，例如 `useReactFlow`、`useViewport` 等。

### 簽名

**參數**: 此函數不接受任何參數

**返回值**: store 對象

| 屬性        | 類型                                                                                                                                                                                                            |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `getState`  | `() => ReactFlowState<NodeType, EdgeType>`                                                                                                                                                                      |
| `setState`  | `(partial: ReactFlowState<NodeType, EdgeType> \| Partial<ReactFlowState<NodeType, EdgeType>> \| ((state: ReactFlowState<...>) => ReactFlowState<...> \| Partial<...>), replace?: boolean \| undefined) => void` |
| `subscribe` | `(listener: (state: ReactFlowState<NodeType, EdgeType>, prevState: ReactFlowState<NodeType, EdgeType>) => void) => () => void`                                                                                  |

### 使用範例

```tsx
import { useState, useCallback } from 'react';
import { ReactFlow, useStoreApi } from '@xyflow/react';

const NodesLengthDisplay = () => {
  const [nodesLength, setNodesLength] = useState(0);
  const store = useStoreApi();

  const onClick = useCallback(() => {
    const { nodes } = store.getState();
    const length = nodes.length || 0;
    setNodesLength(length);
  }, [store]);

  return (
    <div>
      <p>The current number of nodes is: {nodesLength}</p>
      <button onClick={onClick}>Update node length.</button>
    </div>
  );
};

function Flow() {
  return (
    <ReactFlow nodes={nodes}>
      <NodesLengthLogger />
    </ReactFlow>
  );
}
```

### TypeScript 類型定義

```typescript
const store = useStoreApi<CustomNodeType, CustomEdgeType>();
```

此 hook 接受自定義節點和邊類型的泛型類型參數。

### 重要注意事項

- 此範例按需計算流中的節點數量。這與 `useStore` hook 中的範例形成對比，後者在節點數量發生變化時重新渲染組件
- 選擇是按需計算值還是訂閱變化是一種平衡。一方面，在事件處理程序中進行過多的繁重計算可能會使應用程序感覺遲鈍或無響應。另一方面，急切地計算值可能會導致緩慢或不必要的重新渲染
- 我們提供 `useStore` 和此 hook，以便你可以選擇最適合你用例的方法

---

## useUpdateNodeInternals()

**來源**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useUpdateNodeInternals.ts)

### 用途和描述

當你以程式方式向節點添加或刪除句柄（handles）或更新節點的句柄位置時，需要使用此 hook 讓 React Flow 知道這些變化。這將更新節點的內部尺寸，並在必要時正確地重新定位畫布上的句柄。

### 簽名

**參數**: 此函數不接受任何參數

**返回值**: `UpdateNodeInternals`

使用此函數告訴 React Flow 更新一個或多個以程式方式更改的節點的內部狀態。

### 使用範例

```tsx
import { useCallback, useState } from 'react';
import { Handle, useUpdateNodeInternals } from '@xyflow/react';

export default function RandomHandleNode({ id }) {
  const updateNodeInternals = useUpdateNodeInternals();
  const [handleCount, setHandleCount] = useState(0);

  const randomizeHandleCount = useCallback(() => {
    setHandleCount(Math.floor(Math.random() * 10));
    updateNodeInternals(id);
  }, [id, updateNodeInternals]);

  return (
    <>
      {Array.from({ length: handleCount }).map((_, index) => (
        <Handle
          key={index}
          type="target"
          position="left"
          id={`handle-${index}`}
        />
      ))}

      <div>
        <button onClick={randomizeHandleCount}>Randomize handle count</button>
        <p>There are {handleCount} handles on this node.</p>
      </div>
    </>
  );
}
```

### TypeScript 類型定義

```typescript
type UpdateNodeInternals = (nodeId: string | string[]) => void;
```

### 重要注意事項

- 此 hook 只能在 `<ReactFlowProvider />` 或 `<ReactFlow />` 組件的子組件中使用
- 當你以程式方式修改節點的句柄時，務必調用此函數以確保 React Flow 的內部狀態保持同步
- 可以傳遞單個節點 ID 或節點 ID 陣列

---

## useViewport()

**來源**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useViewport.ts)

### 用途和描述

`useViewport` hook 是在組件中讀取當前視口（Viewport）狀態的便捷方式。使用此 hook 的組件將在視口發生變化時重新渲染。

### 簽名

**參數**: 此函數不接受任何參數

**返回值**: 當前視口

| 屬性   | 類型     | 描述           |
| ------ | -------- | -------------- |
| `x`    | `number` | 視口的 x 坐標  |
| `y`    | `number` | 視口的 y 坐標  |
| `zoom` | `number` | 視口的縮放級別 |

### 使用範例

```tsx
import { useViewport } from '@xyflow/react';

export default function ViewportDisplay() {
  const { x, y, zoom } = useViewport();

  return (
    <div>
      <p>
        The viewport is currently at ({x}, {y}) and zoomed to {zoom}.
      </p>
    </div>
  );
}
```

### TypeScript 類型定義

```typescript
type Viewport = {
  x: number;
  y: number;
  zoom: number;
};
```

### 重要注意事項

- 此 hook 只能在 `<ReactFlowProvider />` 或 `<ReactFlow />` 組件的子組件中使用
- 使用此 hook 的組件會在視口變化時自動重新渲染
- 如果你只需要讀取視口值而不需要訂閱變化，考慮使用 `useReactFlow().getViewport()` 代替

---

## 最佳實踐總結

### 狀態訂閱 vs 按需查詢

React Flow 提供兩種訪問狀態的模式：

1. **訂閱模式** (`useStore`, `useViewport`, `useNodes`, `useEdges`)
   - 狀態變化時自動重新渲染
   - 適合需要實時更新 UI 的場景
   - 注意避免不必要的重新渲染

2. **按需查詢模式** (`useStoreApi`, `useReactFlow`)
   - 不會自動重新渲染
   - 在事件處理程序中按需讀取狀態
   - 適合不需要實時更新的場景

### Memoization 要求

某些 hooks 要求回調函數必須被 memoized：
- `useOnSelectionChange` - 需要 memoize `onChange`
- 使用 `useCallback` 或 `useMemo` 來 memoize 回調

### Hook 使用限制

所有這些 hooks 都必須在以下組件的子組件中使用：
- `<ReactFlowProvider />`
- `<ReactFlow />`

### TypeScript 支持

大多數 hooks 支持泛型類型參數來指定自定義節點和邊類型：

```typescript
useReactFlow<CustomNodeType, CustomEdgeType>();
useStore<CustomNodeType, CustomEdgeType>();
useStoreApi<CustomNodeType, CustomEdgeType>();
```

詳情請參閱 [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript#nodetype-edgetype-unions)。

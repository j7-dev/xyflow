# React Flow Hooks: useNodeConnections to useNodesState

本文檔整理了 React Flow 中與節點相關的 6 個重要 Hooks 的完整 API 參考資訊。

---

## useNodeConnections()

### 用途描述

此 Hook 返回特定節點、handle 類型（'source' 或 'target'）或 handle ID 上的連接陣列。

### 簽名 (Signature)

```typescript
useNodeConnections(options?: {
  id?: string;
  handleType?: 'source' | 'target';
  handleId?: string;
  onConnect?: (connections: HandleConnection[]) => void;
  onDisconnect?: (connections: HandleConnection[]) => void;
}): NodeConnection[]
```

### 參數 (Parameters)

| 參數名稱        | 類型                                        | 說明                                                            |
| --------------- | ------------------------------------------- | --------------------------------------------------------------- |
| `id?`           | `string`                                    | 節點的 ID，如果在自訂節點內部使用則會自動填入                   |
| `handleType?`   | `'source' \| 'target'`                      | 要觀察哪種類型的 handle 連接？                                  |
| `handleId?`     | `string`                                    | 按 handle id 篩選（僅當節點具有多個相同類型的 handle 時才需要） |
| `onConnect?`    | `(connections: HandleConnection[]) => void` | 當建立連接時調用                                                |
| `onDisconnect?` | `(connections: HandleConnection[]) => void` | 當移除連接時調用                                                |

### 返回值 (Returns)

**類型**: `NodeConnection[]`

返回一個包含連接資訊的陣列。

### 使用範例

```typescript
import { useNodeConnections } from '@xyflow/react';

export default function CustomNode() {
  const connections = useNodeConnections({
    handleType: 'target',
    handleId: 'my-handle',
  });

  return (
    <div>There are currently {connections.length} incoming connections!</div>
  );
}
```

### 相關類型

- [NodeConnection](https://reactflow.dev/api-reference/types/node-connection)
- [HandleConnection](https://reactflow.dev/api-reference/types/handle-connection)

### GitHub 源碼

[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useNodeConnections.ts)

---

## useNodeId()

### 用途描述

此 Hook 可用於獲取其所在節點的 ID。如果您需要在渲染樹的更深層次使用節點的 ID，但不想手動將 ID 作為 prop 傳遞下去，這將非常有用。

### 簽名 (Signature)

```typescript
useNodeId(): string | null
```

### 參數 (Parameters)

此函數不接受任何參數。

### 返回值 (Returns)

**類型**: `string | null`

返回流程圖中節點的 ID。

### 使用範例

```typescript
import { useNodeId } from '@xyflow/react';

export default function CustomNode() {
  return (
    <div>
      <span>This node has an id of </span>
      <NodeIdDisplay />
    </div>
  );
}

function NodeIdDisplay() {
  const nodeId = useNodeId();

  return <span>{nodeId}</span>;
}
```

### 重要注意事項

- ⚠️ **此 Hook 應僅在自訂節點或其子元件中使用**

### GitHub 源碼

[查看源碼](https://github.com/xyflow/xyflow/blob/v11/packages/core/src/contexts/NodeIdContext.ts/#L7)

---

## useNodes()

### 用途描述

此 Hook 返回當前所有節點的陣列。使用此 Hook 的元件將在任何節點變更時重新渲染，包括節點被選中或移動時。

### 簽名 (Signature)

```typescript
useNodes<NodeType = Node>(): NodeType[]
```

### 參數 (Parameters)

此函數不接受任何參數。

### 返回值 (Returns)

**類型**: `NodeType[]`

返回流程圖中當前所有節點的陣列。

### 使用範例

```typescript
import { useNodes } from '@xyflow/react';

export default function NodeCounter() {
  const nodes = useNodes();

  return <div>There are currently {nodes.length} nodes!</div>;
}
```

### TypeScript 支援

此 Hook 接受自訂節點類型的泛型參數。詳見 [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript#nodetype-edgetype-unions)。

```typescript
const nodes = useNodes<CustomNodeType>();
```

### 重要注意事項與最佳實踐

- ⚠️ **性能考量**: 不必要地依賴 `useNodes` 可能是造成性能問題的常見原因。每當任何節點變更時，此 Hook 都會導致元件重新渲染。
- 💡 **最佳實踐**: 實際上，我們通常只關心更具體的內容，例如節點數量何時變化。在可能的情況下，嘗試改用 [useStore](https://reactflow.dev/api-reference/hooks/use-store)。

### 相關類型

- [Node](https://reactflow.dev/api-reference/types/node)

### GitHub 源碼

[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useNodes.ts)

---

## useNodesData()

### 用途描述

此 Hook 允許您訂閱特定節點的 `data` 物件的變更。

### 簽名 (Signature)

此 Hook 有兩種使用方式：

**函數簽名 1**: 訂閱單個節點
```typescript
useNodesData<NodeType = Node>(nodeId: string): Pick<NodeType, "id" | "type" | "data"> | null
```

**函數簽名 2**: 訂閱多個節點
```typescript
useNodesData<NodeType = Node>(nodeIds: string[]): (Pick<NodeType, "id" | "type" | "data"> | null)[]
```

### 參數 (Parameters)

| 參數名稱  | 類型       | 說明                     |
| --------- | ---------- | ------------------------ |
| `nodeId`  | `string`   | 要獲取資料的節點 ID      |
| `nodeIds` | `string[]` | 要獲取資料的節點 ID 陣列 |

### 返回值 (Returns)

**類型**: `Pick<NodeType, "id" | "type" | "data"> | null` 或其陣列

返回包含 `id`、`type`、`data` 的物件（或物件陣列），代表每個節點。

### 使用範例

```typescript
import { useNodesData } from '@xyflow/react';

export default function DataDisplay() {
  // 訂閱單個節點
  const nodeData = useNodesData('nodeId-1');

  // 訂閱多個節點
  const nodesData = useNodesData(['nodeId-1', 'nodeId-2']);

  return <div>...</div>;
}
```

### TypeScript 支援

此 Hook 接受自訂節點類型的泛型參數。詳見 [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript#nodetype-edgetype-unions)。

```typescript
const nodesData = useNodesData<NodesType>(['nodeId-1', 'nodeId-2']);
```

### 相關類型

- [Node](https://reactflow.dev/api-reference/types/node)

### GitHub 源碼

[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useNodesData.ts)

---

## useNodesInitialized()

### 用途描述

此 Hook 告訴您流程圖中的所有節點是否已被測量並獲得寬度和高度。當您向流程圖添加節點時，此 Hook 將返回 `false`，然後在節點被測量後再次返回 `true`。

### 簽名 (Signature)

```typescript
useNodesInitialized(options?: {
  includeHiddenNodes?: boolean;
}): boolean
```

### 參數 (Parameters)

| 參數名稱              | 類型      | 預設值  | 說明             |
| --------------------- | --------- | ------- | ---------------- |
| `includeHiddenNodes?` | `boolean` | `false` | 是否包含隱藏節點 |

### 返回值 (Returns)

**類型**: `boolean`

返回節點是否已被 `<ReactFlow />` 元件初始化並獲得寬度和高度。

### 使用範例

```typescript
import { useReactFlow, useNodesInitialized } from '@xyflow/react';
import { useEffect, useState } from 'react';

const options = {
  includeHiddenNodes: false,
};

export default function useLayout() {
  const { getNodes } = useReactFlow();
  const nodesInitialized = useNodesInitialized(options);
  const [layoutedNodes, setLayoutedNodes] = useState(getNodes());

  useEffect(() => {
    if (nodesInitialized) {
      setLayoutedNodes(yourLayoutingFunction(getNodes()));
    }
  }, [nodesInitialized]);

  return layoutedNodes;
}
```

### 重要注意事項

- ⚠️ 如果內部節點陣列為空，此 Hook 始終返回 `false`

### GitHub 源碼

[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useNodesInitialized.ts)

---

## useNodesState()

### 用途描述

此 Hook 使原型設計變得容易，讓您可以在 `ReactFlowInstance` 外部管理節點和邊的狀態。您可以將其視為 React 的 `useState` Hook，但帶有一個額外的輔助回調函數。

### 簽名 (Signature)

```typescript
useNodesState<NodeType = Node>(
  initialNodes: NodeType[]
): [
  nodes: NodeType[],
  setNodes: Dispatch<SetStateAction<NodeType[]>>,
  onNodesChange: OnNodesChange<NodeType>
]
```

### 參數 (Parameters)

| 參數名稱       | 類型         | 說明         |
| -------------- | ------------ | ------------ |
| `initialNodes` | `NodeType[]` | 初始節點陣列 |

### 返回值 (Returns)

**類型**: `[nodes, setNodes, onNodesChange]`

返回一個包含三個元素的元組：

- **`nodes`**: 當前的節點陣列。您可以直接將其傳遞給 `<ReactFlow />` 元件的 `nodes` prop，或者您可能想先操作它以執行某些佈局。

- **`setNodes`**: 一個可用於更新節點的函數。您可以傳遞一個新的節點陣列，或傳遞一個接收當前節點陣列並返回新節點陣列的回調函數。這與 React 的 `useState` Hook 返回的元組的第二個元素相同。

- **`onNodesChange`**: 一個方便的回調函數，可以接受 `NodeChanges` 陣列並相應地更新節點狀態。您通常會直接將此傳遞給 `<ReactFlow />` 元件的 `onNodesChange` prop。

### 使用範例

```typescript
import { ReactFlow, useNodesState, useEdgesState } from '@xyflow/react';

const initialNodes = [];
const initialEdges = [];

export default function FlowComponent() {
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

### TypeScript 支援

此 Hook 接受自訂節點類型的泛型參數。詳見 [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript#nodetype-edgetype-unions)。

```typescript
const [nodes, setNodes, onNodesChange] = useNodesState<CustomNodeType>(initialNodes);
```

### 重要注意事項與最佳實踐

- 💡 **使用場景**: 此 Hook 旨在使原型設計更容易，並使我們的文檔範例更清晰。雖然在生產環境中使用此 Hook 是可以的，但在實踐中，您可能希望使用更複雜的狀態管理解決方案，例如 [Zustand](https://reactflow.dev/docs/guides/state-management)。

### 相關類型與函數

- [NodeType](https://reactflow.dev/api-reference/types/node)
- [OnNodesChange](https://reactflow.dev/api-reference/types/on-nodes-change)
- [SetStateAction](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/bdd784f597ef151da8659762300621686969470d/types/react/v17/index.d.ts#L879)
- [Dispatch](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/bdd784f597ef151da8659762300621686969470d/types/react/v17/index.d.ts#L879)

### 相關 Hook

通常會與 `useEdgesState` 一起使用來管理邊的狀態。

### GitHub 源碼

[查看源碼](https://github.com/xyflow/xyflow/blob/main/packages/react/src/hooks/useNodesEdgesState.ts)

---

## 總結

這 6 個 Hooks 涵蓋了 React Flow 中與節點相關的核心功能：

1. **useNodeConnections**: 獲取節點連接資訊
2. **useNodeId**: 在自訂節點內獲取節點 ID
3. **useNodes**: 獲取所有節點（注意性能影響）
4. **useNodesData**: 訂閱特定節點的資料變更
5. **useNodesInitialized**: 檢查節點是否已初始化
6. **useNodesState**: 管理節點狀態（適合原型開發）

### 最佳實踐建議

- 🎯 根據具體需求選擇合適的 Hook
- ⚡ 注意 `useNodes` 的性能影響，優先考慮 `useStore`
- 🏭 生產環境建議使用 Zustand 等狀態管理工具替代 `useNodesState`
- 🔍 善用 TypeScript 泛型參數以獲得更好的類型安全

### 參考資源

- [React Flow 官方文檔](https://reactflow.dev)
- [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript)
- [狀態管理指南](https://reactflow.dev/docs/guides/state-management)
- [GitHub 倉庫](https://github.com/xyflow/xyflow)

---

*最後更新: 2025年12月3日*
*來源: React Flow API Reference*

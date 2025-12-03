# React Flow Hooks API Reference: useConnection 到 useKeyPress

> 本文檔整理了 React Flow 的核心 Hooks API，包括連接狀態、邊緣管理、鍵盤交互等功能。

## 目錄

- [useConnection](#useconnection)
- [useEdges](#useedges)
- [useEdgesState](#useedgesstate)
- [useHandleConnections](#usehandleconnections)
- [useInternalNode](#useinternalnode)
- [useKeyPress](#usekeypress)

---

## useConnection

### 用途和描述

`useConnection` hook 返回當前連接交互的狀態。當有活動的連接交互時，它會返回連接狀態；如果沒有活動的連接交互，所有屬性都會返回 `null`。典型的使用場景是根據某些條件（例如連接是否有效）來改變 handle 的顏色。

### 簽名

**參數:**

| 參數名                | 類型                                                                      | 說明                                                                                                                                                                 |
| --------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `connectionSelector?` | `(connection: ConnectionState<InternalNode<NodeType>>) => SelectorReturn` | 可選的選擇器函數，用於提取 ConnectionState 數據的一部分。使用選擇器可以防止組件在你不關心的數據變化時重新渲染。如果未提供選擇器，則返回完整的 ConnectionState 對象。 |

**返回值:**

- **類型:** `SelectorReturn` 或 `ConnectionState`
- **說明:** 返回當前的連接狀態

### 使用範例

```tsx
import { useConnection } from '@xyflow/react';

export default function App() {
  const connection = useConnection();

  return (
    <div>
      {connection ?
        `Someone is trying to make a connection from ${connection.fromNode} to this one.` :
        'There are currently no incoming connections!'}
    </div>
  );
}
```

### TypeScript 類型定義

```typescript
type ConnectionState = {
  fromNode: InternalNode | null;
  fromHandle: { id: string | null; type: string } | null;
  toNode: InternalNode | null;
  toHandle: { id: string | null; type: string } | null;
  isValid: boolean | null;
}

function useConnection<SelectorReturn = ConnectionState>(
  connectionSelector?: (connection: ConnectionState<InternalNode<NodeType>>) => SelectorReturn
): SelectorReturn;
```

### 重要注意事項

- 此 hook 會監聽連接狀態的變化，當連接狀態改變時組件會重新渲染
- 使用選擇器可以優化性能，避免不必要的重新渲染
- 當沒有活動連接時，所有屬性返回 `null`

---

## useEdges

### 用途和描述

`useEdges` hook 返回當前所有邊緣的數組。使用此 hook 的組件會在任何邊緣變化時重新渲染。

### 簽名

**參數:**

此函數不接受任何參數。

**返回值:**

- **類型:** `EdgeType[]`
- **說明:** 當前流程圖中所有邊緣的數組

### 使用範例

```tsx
import { useEdges } from '@xyflow/react';

export default function MyComponent() {
  const edges = useEdges();

  return <div>There are currently {edges.length} edges!</div>;
}
```

### TypeScript 類型定義

```typescript
function useEdges<CustomEdgeType extends Edge = Edge>(): CustomEdgeType[];
```

此 hook 接受自定義邊緣類型的泛型參數。詳見 [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript#nodetype-edgetype-unions)。

**範例:**

```tsx
const edges = useEdges<CustomEdgeType>();
```

### 重要注意事項和最佳實踐

⚠️ **性能警告:** 不必要地使用 `useEdges` 可能是導致性能問題的常見原因。每當任何邊緣發生變化時，此 hook 都會導致組件重新渲染。通常我們實際上關心的是更具體的內容，例如邊緣數量的變化：在可能的情況下，請嘗試使用 [useStore](https://reactflow.dev/api-reference/hooks/use-store) 代替。

**最佳實踐:**

```tsx
// ❌ 不推薦 - 任何邊緣變化都會觸發重新渲染
const edges = useEdges();
const edgeCount = edges.length;

// ✅ 推薦 - 只在邊緣數量變化時重新渲染
const edgeCount = useStore(
  (state) => state.edges.length
);
```

---

## useEdgesState

### 用途和描述

`useEdgesState` hook 使原型設計受控流程變得簡單，你可以在 `ReactFlowInstance` 外部管理節點和邊緣的狀態。你可以將其視為 React 的 `useState` hook，但帶有額外的輔助回調。

### 簽名

**參數:**

| 參數名         | 類型         | 說明         |
| -------------- | ------------ | ------------ |
| `initialEdges` | `EdgeType[]` | 初始邊緣數組 |

**返回值:**

**類型:** `[edges: EdgeType[], setEdges: Dispatch<SetStateAction<EdgeType[]>>, onEdgesChange: OnEdgesChange<EdgeType>]`

返回一個包含三個元素的元組：

1. **`edges`**: 當前的邊緣數組。你可以直接將其傳遞給 `<ReactFlow />` 組件的 `edges` prop，或者在傳遞之前進行一些處理，例如執行佈局。

2. **`setEdges`**: 一個可以用來更新邊緣的函數。你可以傳遞一個新的邊緣數組，或者傳遞一個接收當前邊緣數組並返回新邊緣數組的回調函數。這與 React 的 `useState` hook 返回的第二個元素相同。

3. **`onEdgesChange`**: 一個便捷的回調函數，可以接受 `EdgeChanges` 數組並相應地更新邊緣狀態。你通常會直接將其傳遞給 `<ReactFlow />` 組件的 `onEdgesChange` prop。

### 使用範例

```tsx
import { ReactFlow, useNodesState, useEdgesState } from '@xyflow/react';

const initialNodes = [];
const initialEdges = [];

export default function MyFlow() {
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

### 更新邊緣範例

```tsx
// 直接設置新的邊緣數組
setEdges([
  { id: 'e1-2', source: '1', target: '2' },
  { id: 'e2-3', source: '2', target: '3' },
]);

// 使用回調函數更新
setEdges((currentEdges) => {
  return currentEdges.map((edge) => ({
    ...edge,
    animated: true,
  }));
});
```

### TypeScript 類型定義

```typescript
function useEdgesState<CustomEdgeType extends Edge = Edge>(
  initialEdges: CustomEdgeType[]
): [
  edges: CustomEdgeType[],
  setEdges: Dispatch<SetStateAction<CustomEdgeType[]>>,
  onEdgesChange: OnEdgesChange<CustomEdgeType>
];
```

此 hook 接受自定義邊緣類型的泛型參數。詳見 [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript#nodetype-edgetype-unions)。

**範例:**

```tsx
const [edges, setEdges, onEdgesChange] = useEdgesState<CustomEdgeType>(initialEdges);
```

### 重要注意事項和最佳實踐

**注意事項:**

- 此 hook 是為了使原型設計更容易和文檔示例更清晰而創建的。雖然在生產環境中使用此 hook 是可以的，但在實踐中，你可能希望使用更複雜的狀態管理解決方案，例如 [Zustand](https://reactflow.dev/docs/guides/state-management)。

**最佳實踐:**

```tsx
// ✅ 適合原型和簡單應用
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

// ✅ 對於複雜應用，考慮使用 Zustand 或其他狀態管理
import create from 'zustand';

const useStore = create((set) => ({
  edges: [],
  setEdges: (edges) => set({ edges }),
}));
```

---

## useHandleConnections

### 用途和描述

⚠️ **已棄用警告:** `useHandleConnections` 已被更強大的 [useNodeConnections](https://reactflow.dev/api-reference/hooks/use-node-connections) 所取代。

此 hook 返回特定 handle 或 handle 類型上的連接數組。

### 簽名

**參數:**

| 參數名              | 類型                                  | 說明                                                  |
| ------------------- | ------------------------------------- | ----------------------------------------------------- |
| `[0].type`          | `'source' \| 'target'`                | 你想觀察哪種類型的 handle 連接？                      |
| `[0].id?`           | `string \| null`                      | handle id（僅當節點有多個相同類型的 handle 時才需要） |
| `[0].nodeId?`       | `string`                              | 如果未提供 node id，則使用 NodeIdContext 中的 node id |
| `[0].onConnect?`    | `(connections: Connection[]) => void` | 當建立連接時調用                                      |
| `[0].onDisconnect?` | `(connections: Connection[]) => void` | 當連接被移除時調用                                    |

**返回值:**

- **類型:** `HandleConnection[]`
- **說明:** 包含 handle 連接的數組

### 使用範例

```tsx
import { useHandleConnections } from '@xyflow/react';

export default function CustomNode() {
  const connections = useHandleConnections({
    type: 'target',
    id: 'my-handle'
  });

  return (
    <div>
      There are currently {connections.length} incoming connections!
    </div>
  );
}
```

### 帶回調函數的範例

```tsx
import { useHandleConnections } from '@xyflow/react';

export default function CustomNode() {
  const connections = useHandleConnections({
    type: 'target',
    id: 'my-handle',
    onConnect: (connections) => {
      console.log('New connection established:', connections);
    },
    onDisconnect: (connections) => {
      console.log('Connection removed:', connections);
    },
  });

  return <div>Connected edges: {connections.length}</div>;
}
```

### TypeScript 類型定義

```typescript
type HandleConnection = {
  source: string;
  target: string;
  sourceHandle: string | null;
  targetHandle: string | null;
};

type UseHandleConnectionsParams = {
  type: 'source' | 'target';
  id?: string | null;
  nodeId?: string;
  onConnect?: (connections: Connection[]) => void;
  onDisconnect?: (connections: Connection[]) => void;
};

function useHandleConnections(
  params: UseHandleConnectionsParams
): HandleConnection[];
```

### 重要注意事項

- ⚠️ 此 hook 已被棄用，建議使用 `useNodeConnections` 代替
- 在自定義節點組件內使用時，通常不需要提供 `nodeId`，因為它會從上下文中獲取
- `onConnect` 和 `onDisconnect` 回調可用於監聽連接變化

---

## useInternalNode

### 用途和描述

此 hook 返回特定節點的內部表示。使用此 hook 的組件會在任何節點變化時重新渲染，包括當節點被選中或移動時。

### 簽名

**參數:**

| 參數名 | 類型     | 說明                |
| ------ | -------- | ------------------- |
| `id`   | `string` | 你想觀察的節點的 ID |

**返回值:**

- **類型:** `InternalNode<NodeType> | undefined`
- **說明:** 具有給定 ID 的節點的 `InternalNode` 對象

### 使用範例

```tsx
import { useInternalNode } from '@xyflow/react';

export default function NodeInfo() {
  const internalNode = useInternalNode('node-1');
  const absolutePosition = internalNode.internals.positionAbsolute;

  return (
    <div>
      The absolute position of the node is at:
      <p>x: {absolutePosition.x}</p>
      <p>y: {absolutePosition.y}</p>
    </div>
  );
}
```

### 訪問內部屬性範例

```tsx
import { useInternalNode } from '@xyflow/react';

export default function NodeDetails() {
  const internalNode = useInternalNode('node-1');

  if (!internalNode) {
    return <div>Node not found</div>;
  }

  const { internals, measured, position } = internalNode;

  return (
    <div>
      <h3>Node Details:</h3>
      <p>Position: ({position.x}, {position.y})</p>
      <p>Absolute Position: ({internals.positionAbsolute.x}, {internals.positionAbsolute.y})</p>
      <p>Width: {measured.width}</p>
      <p>Height: {measured.height}</p>
    </div>
  );
}
```

### TypeScript 類型定義

```typescript
type InternalNode<NodeType extends Node = Node> = NodeType & {
  measured: {
    width: number;
    height: number;
  };
  internals: {
    positionAbsolute: XYPosition;
    z: number;
    handleBounds?: {
      source?: HandleElement[];
      target?: HandleElement[];
    };
  };
};

function useInternalNode<CustomNodeType extends Node = Node>(
  id: string
): InternalNode<CustomNodeType> | undefined;
```

此 hook 接受自定義節點類型的泛型參數。詳見 [TypeScript 指南](https://reactflow.dev/learn/advanced-use/typescript#nodetype-edgetype-unions)。

**範例:**

```tsx
const internalNode = useInternalNode<CustomNodeType>('node-1');
```

### 重要注意事項和最佳實踐

**注意事項:**

- 使用此 hook 的組件會在**任何**節點變化時重新渲染，這可能導致性能問題
- 內部節點包含額外的計算屬性，如絕對位置、測量尺寸和 handle 邊界
- 如果節點不存在，hook 返回 `undefined`

**最佳實踐:**

```tsx
// ❌ 性能問題 - 監聽所有節點變化
const internalNode = useInternalNode('node-1');

// ✅ 如果只需要特定屬性，考慮使用 useStore
const nodePosition = useStore(
  (state) => {
    const node = state.nodeLookup.get('node-1');
    return node?.internals.positionAbsolute;
  }
);
```

**InternalNode 的主要屬性:**

- `measured`: 節點的測量尺寸（寬度和高度）
- `internals.positionAbsolute`: 節點在畫布上的絕對位置（考慮父節點）
- `internals.z`: 節點的 z-index
- `internals.handleBounds`: handle 的邊界信息（如果存在）

---

## useKeyPress

### 用途和描述

此 hook 允許你監聽特定的鍵碼，並告訴你它們當前是否被按下。

### 簽名

**參數:**

| 參數名                                | 類型                                                      | 默認值     | 說明                                                                                                                                                                                                                                   |
| ------------------------------------- | --------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `keyCode?`                            | `KeyCode`                                                 | `null`     | 鍵碼（字符串或字符串數組）指定哪些鍵應觸發操作。字符串可以表示：單個鍵，例如 `'a'`；使用 `'+'` 分隔鍵的組合鍵，例如 `'a+d'`；字符串數組表示多個可能的鍵輸入。例如，`['a', 'd+s']` 表示用戶可以按單個鍵 `'a'` 或組合鍵 `'d'` 和 `'s'`。 |
| `options.target?`                     | `Window \| Document \| HTMLElement \| ShadowRoot \| null` | `document` | 在特定元素上監聽鍵盤按下事件                                                                                                                                                                                                           |
| `options.actInsideInputWithModifier?` | `boolean`                                                 | `true`     | 當輸入字段獲得焦點時，使用此標誌可以防止觸發鍵盤按下 hook                                                                                                                                                                              |
| `options.preventDefault?`             | `boolean`                                                 | -          | 是否阻止默認行為                                                                                                                                                                                                                       |

**返回值:**

- **類型:** `boolean`
- **說明:** 指定的鍵是否當前被按下

### 使用範例

**基本用法:**

```tsx
import { useKeyPress } from '@xyflow/react';

export default function MyComponent() {
  const spacePressed = useKeyPress('Space');
  const cmdAndSPressed = useKeyPress(['Meta+s', 'Strg+s']);

  return (
    <div>
      {spacePressed && <p>Space pressed!</p>}
      {cmdAndSPressed && <p>Cmd + S pressed!</p>}
    </div>
  );
}
```

**刪除選中節點的範例:**

```tsx
import { useKeyPress, useReactFlow } from '@xyflow/react';
import { useEffect } from 'react';

export default function DeleteOnBackspace() {
  const backspacePressed = useKeyPress('Backspace');
  const { getNodes, getEdges, setNodes, setEdges } = useReactFlow();

  useEffect(() => {
    if (backspacePressed) {
      const selectedNodes = getNodes().filter(node => node.selected);
      const selectedEdges = getEdges().filter(edge => edge.selected);

      if (selectedNodes.length > 0 || selectedEdges.length > 0) {
        setNodes(nodes => nodes.filter(node => !node.selected));
        setEdges(edges => edges.filter(edge => !edge.selected));
      }
    }
  }, [backspacePressed, getNodes, getEdges, setNodes, setEdges]);

  return null;
}
```

**在特定元素上監聽:**

```tsx
import { useKeyPress } from '@xyflow/react';
import { useRef, useEffect } from 'react';

export default function CustomKeyListener() {
  const containerRef = useRef<HTMLDivElement>(null);
  const enterPressed = useKeyPress('Enter', {
    target: containerRef.current
  });

  return (
    <div ref={containerRef} tabIndex={0}>
      {enterPressed && <p>Enter pressed in this container!</p>}
    </div>
  );
}
```

**組合鍵範例:**

```tsx
import { useKeyPress } from '@xyflow/react';

export default function ShortcutListener() {
  const savePressed = useKeyPress(['Meta+s', 'Control+s']);
  const undoPressed = useKeyPress(['Meta+z', 'Control+z']);
  const redoPressed = useKeyPress(['Meta+Shift+z', 'Control+Shift+z']);

  useEffect(() => {
    if (savePressed) {
      console.log('Save shortcut triggered');
    }
  }, [savePressed]);

  useEffect(() => {
    if (undoPressed) {
      console.log('Undo triggered');
    }
  }, [undoPressed]);

  useEffect(() => {
    if (redoPressed) {
      console.log('Redo triggered');
    }
  }, [redoPressed]);

  return null;
}
```

### TypeScript 類型定義

```typescript
type KeyCode = string | string[];

type UseKeyPressOptions = {
  target?: Window | Document | HTMLElement | ShadowRoot | null;
  actInsideInputWithModifier?: boolean;
  preventDefault?: boolean;
};

function useKeyPress(
  keyCode?: KeyCode,
  options?: UseKeyPressOptions
): boolean;
```

**常用鍵碼:**

```typescript
// 單個鍵
'a', 'b', 'c', ... 'z'
'0', '1', '2', ... '9'
'Enter', 'Escape', 'Space', 'Backspace', 'Delete'
'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'
'Tab', 'Shift', 'Control', 'Alt', 'Meta'

// 組合鍵（使用 + 連接）
'Meta+s'        // Cmd+S (Mac) 或 Win+S (Windows)
'Control+c'     // Ctrl+C
'Shift+Delete'  // Shift+Delete
'Meta+Shift+z'  // Cmd+Shift+Z

// 多個可能的組合
['Meta+s', 'Control+s']  // Cmd+S 或 Ctrl+S
['a', 'b', 'c']          // a 或 b 或 c
```

### 重要注意事項和最佳實踐

**重要特性:**

- ✅ 此 hook 不依賴於 `ReactFlowInstance`，所以你可以在應用的任何地方自由使用它！
- 支持單個鍵、組合鍵和多個可能的鍵輸入
- 可以指定監聽目標元素
- 可以控制在輸入字段中的行為

**最佳實踐:**

```tsx
// ✅ 跨平台快捷鍵支持
const savePressed = useKeyPress(['Meta+s', 'Control+s']);

// ✅ 避免在輸入字段中觸發
const deletePressed = useKeyPress('Delete', {
  actInsideInputWithModifier: false
});

// ✅ 阻止默認行為
const tabPressed = useKeyPress('Tab', {
  preventDefault: true
});

// ✅ 結合 useEffect 執行操作
useEffect(() => {
  if (savePressed) {
    // 執行保存操作
  }
}, [savePressed]);
```

**常見使用場景:**

1. **實現快捷鍵:**
```tsx
const copyPressed = useKeyPress(['Meta+c', 'Control+c']);
const pastePressed = useKeyPress(['Meta+v', 'Control+v']);
```

2. **刪除選中元素:**
```tsx
const deletePressed = useKeyPress(['Delete', 'Backspace']);
```

3. **撤銷/重做:**
```tsx
const undoPressed = useKeyPress(['Meta+z', 'Control+z']);
const redoPressed = useKeyPress(['Meta+Shift+z', 'Control+Shift+z']);
```

4. **切換模式:**
```tsx
const editMode = useKeyPress('e');
const selectMode = useKeyPress('s');
```

5. **多選:**
```tsx
const shiftPressed = useKeyPress('Shift');
const ctrlPressed = useKeyPress(['Meta', 'Control']);
```

---

## 總結

這六個 hooks 涵蓋了 React Flow 中連接管理、邊緣狀態、鍵盤交互和節點內部狀態的核心功能：

1. **useConnection**: 監聽當前連接交互狀態，適合實現連接驗證和視覺反饋
2. **useEdges**: 獲取所有邊緣，但要注意性能影響
3. **useEdgesState**: 簡化的邊緣狀態管理，適合原型和簡單應用
4. **useHandleConnections**: 獲取特定 handle 的連接（已棄用，建議使用 useNodeConnections）
5. **useInternalNode**: 訪問節點的內部表示和計算屬性
6. **useKeyPress**: 實現鍵盤快捷鍵和交互

所有這些 hooks 都支持 TypeScript 泛型，可以提供更好的類型安全性。在實際使用時，要注意性能優化，避免不必要的重新渲染。

## 參考資源

- [React Flow 官方文檔](https://reactflow.dev/)
- [GitHub 源碼](https://github.com/xyflow/xyflow)
- [TypeScript 使用指南](https://reactflow.dev/learn/advanced-use/typescript)
- [狀態管理指南](https://reactflow.dev/docs/guides/state-management)

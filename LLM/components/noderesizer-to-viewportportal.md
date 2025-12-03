# React Flow 組件文檔：NodeResizer to ViewportPortal

> 本文檔包含 React Flow 的進階組件 API 參考，包括 NodeResizer、NodeToolbar、Panel 和 ViewportPortal。

---

## 目錄

1. [NodeResizer](#noderesizer)
2. [NodeToolbar](#nodetoolbar)
3. [Panel](#panel)
4. [ViewportPortal](#viewportportal)

---

## NodeResizer

### 📝 組件描述

`<NodeResizer />` 組件可用於為節點添加調整大小功能。它在節點周圍渲染可拖動的控制點，允許在所有方向上調整大小。

**源碼位置**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/NodeResizer/NodeResizer.tsx)

### 🎯 主要用途

- 為自定義節點添加調整大小功能
- 提供可視化的調整大小控制點
- 支持限制最小/最大尺寸
- 支持保持縱橫比
- 支持隨視口縮放

### 📦 Props 參數

TypeScript 類型：`NodeResizerProps`

| 屬性               | 類型                                                                     | 描述                               | 默認值             |
| ------------------ | ------------------------------------------------------------------------ | ---------------------------------- | ------------------ |
| `nodeId?`          | `string`                                                                 | 正在調整大小的節點 ID              | -                  |
| `color?`           | `string`                                                                 | 調整大小控制點的顏色               | -                  |
| `handleClassName?` | `string`                                                                 | 應用於控制點的類名                 | -                  |
| `handleStyle?`     | `CSSProperties`                                                          | 應用於控制點的樣式                 | -                  |
| `lineClassName?`   | `string`                                                                 | 應用於線條的類名                   | -                  |
| `lineStyle?`       | `CSSProperties`                                                          | 應用於線條的樣式                   | -                  |
| `isVisible?`       | `boolean`                                                                | 控制點是否可見                     | `true`             |
| `minWidth?`        | `number`                                                                 | 節點的最小寬度（像素）             | `10`               |
| `minHeight?`       | `number`                                                                 | 節點的最小高度（像素）             | `10`               |
| `maxWidth?`        | `number`                                                                 | 節點的最大寬度（像素）             | `Number.MAX_VALUE` |
| `maxHeight?`       | `number`                                                                 | 節點的最大高度（像素）             | `Number.MAX_VALUE` |
| `keepAspectRatio?` | `boolean`                                                                | 調整大小時保持縱橫比               | `false`            |
| `autoScale?`       | `boolean`                                                                | 控制點隨縮放級別縮放               | `true`             |
| `shouldResize?`    | `(event: ResizeDragEvent, params: ResizeParamsWithDirection) => boolean` | 判斷節點是否應該調整大小的回調函數 | -                  |
| `onResizeStart?`   | `OnResizeStart`                                                          | 開始調整大小時的回調函數           | -                  |
| `onResize?`        | `OnResize`                                                               | 調整大小時的回調函數               | -                  |
| `onResizeEnd?`     | `OnResizeEnd`                                                            | 調整大小結束時的回調函數           | -                  |

### 💻 使用範例

#### 基本用法

```jsx
import { memo } from 'react';
import { Handle, Position, NodeResizer } from '@xyflow/react';

const ResizableNode = ({ data }) => {
  return (
    <>
      <NodeResizer minWidth={100} minHeight={30} />
      <Handle type="target" position={Position.Left} />
      <div style={{ padding: 10 }}>{data.label}</div>
      <Handle type="source" position={Position.Right} />
    </>
  );
};

export default memo(ResizableNode);
```

#### 完整示例

```jsx
import {
  ReactFlow,
  Background,
  BackgroundVariant,
  Controls,
} from '@xyflow/react';
import ResizableNode from './ResizableNode';
import ResizableNodeSelected from './ResizableNodeSelected';
import CustomResizerNode from './CustomResizerNode';

import '@xyflow/react/dist/style.css';

const nodeTypes = {
  ResizableNode,
  ResizableNodeSelected,
  CustomResizerNode,
};

const initialNodes = [
  {
    id: '1',
    type: 'ResizableNode',
    data: { label: 'NodeResizer' },
    position: { x: 0, y: 50 },
  },
  {
    id: '2',
    type: 'ResizableNodeSelected',
    data: { label: 'NodeResizer when selected' },
    position: { x: -100, y: 150 },
  },
  {
    id: '3',
    type: 'CustomResizerNode',
    data: { label: 'Custom Resize Icon' },
    position: { x: 150, y: 150 },
    style: {
      height: 100,
    },
  },
];

const initialEdges = [];

export default function NodeToolbarExample() {
  return (
    <ReactFlow
      defaultNodes={initialNodes}
      defaultEdges={initialEdges}
      minZoom={0.2}
      maxZoom={4}
      fitView
      nodeTypes={nodeTypes}
      fitViewOptions={{ padding: 0.5 }}
    >
      <Background variant={BackgroundVariant.Dots} />
      <Controls />
    </ReactFlow>
  );
}
```

### 🔧 自定義調整大小控制

如需建立自定義調整大小控制，可以使用 [NodeResizeControl](https://reactflow.dev/api-reference/components/node-resize-control) 組件進行自定義。

### ⚠️ 重要注意事項

- 查看 [NodeProps](https://reactflow.dev/api-reference/types/node-props) 類型文檔或 [自定義節點](https://reactflow.dev/learn/customization/custom-nodes) 指南，了解如何實現自己的節點
- 更多示例請訪問 [example page](https://reactflow.dev/examples/nodes/node-resizer)

---

## NodeToolbar

### 📝 組件描述

`<NodeToolbar />` 組件可以在自定義節點的一側渲染工具欄或工具提示。此工具欄不會隨視口縮放，因此內容始終可見。

**源碼位置**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/NodeToolbar/NodeToolbar.tsx)

### 🎯 主要用途

- 為節點添加工具欄或工具提示
- 提供始終可見的控制按鈕
- 支持單個節點或多個節點共享工具欄
- 可自定義位置和對齊方式

### 📦 Props 參數

TypeScript 類型：`NodeToolbarProps`

此組件還接受所有 HTML `<div />` 元素的 props。

| 屬性         | 類型                             | 描述                                           | 默認值         |
| ------------ | -------------------------------- | ---------------------------------------------- | -------------- |
| `nodeId?`    | `string \| string[]`             | 傳入節點 ID 數組可以為一組節點渲染單個工具提示 | -              |
| `isVisible?` | `boolean`                        | 如果為 true，即使節點未被選中，工具欄也可見    | -              |
| `position?`  | `Position`                       | 工具欄相對於節點的位置                         | `Position.Top` |
| `offset?`    | `number`                         | 節點和工具欄之間的間距（像素）                 | `10`           |
| `align?`     | `Align`                          | 工具欄相對於節點的對齊方式                     | `"center"`     |
| `...props`   | `HTMLAttributes<HTMLDivElement>` | HTML div 元素的其他屬性                        | -              |

### 💻 使用範例

#### 基本用法

```jsx
import { memo } from 'react';
import { Handle, Position, NodeToolbar } from '@xyflow/react';

const CustomNode = ({ data }) => {
  return (
    <>
      <NodeToolbar isVisible={data.toolbarVisible} position={data.toolbarPosition}>
        <button>delete</button>
        <button>copy</button>
        <button>expand</button>
      </NodeToolbar>

      <div style={{ padding: '10px 20px' }}>
        {data.label}
      </div>

      <Handle type="target" position={Position.Left} />
      <Handle type="source" position={Position.Right} />
    </>
  );
};

export default memo(CustomNode);
```

### ⚠️ 重要注意事項

- **默認行為**：工具欄僅在節點被選中時可見。如果選中了多個節點，工具欄將不可見，以防止工具欄重疊或混亂
- **覆蓋默認行為**：可以通過將 `isVisible` prop 設置為 `true` 來覆蓋此行為

### 📘 TypeScript 類型定義

```typescript
type NodeToolbarProps = {
  nodeId?: string | string[];
  isVisible?: boolean;
  position?: Position;
  offset?: number;
  align?: Align;
} & HTMLAttributes<HTMLDivElement>;
```

---

## Panel

### 📝 組件描述

`<Panel />` 組件幫助您在視口上方定位內容。它被 [<MiniMap />](https://reactflow.dev/api-reference/components/minimap) 和 [<Controls />](https://reactflow.dev/api-reference/components/controls) 組件內部使用。

**源碼位置**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/components/Panel/index.tsx)

### 🎯 主要用途

- 在視口上方定位內容
- 提供預定義的位置選項
- 用於創建自定義控制面板
- 支持所有標準 div 屬性

### 📦 Props 參數

TypeScript 類型：`PanelProps`

此組件還接受所有 HTML `<div />` 元素的 props。

| 屬性        | 類型                                                                | 描述                    | 默認值       |
| ----------- | ------------------------------------------------------------------- | ----------------------- | ------------ |
| `position?` | `PanelPosition`                                                     | 面板的位置              | `"top-left"` |
| `...props`  | `DetailedHTMLProps<HTMLAttributes<HTMLDivElement>, HTMLDivElement>` | HTML div 元素的其他屬性 | -            |

### 📍 可用位置選項（PanelPosition）

- `"top-left"`
- `"top-center"`
- `"top-right"`
- `"bottom-left"`
- `"bottom-center"`
- `"bottom-right"`
- `"center-left"`
- `"center-right"`

### 💻 使用範例

#### 基本用法

```jsx
import { ReactFlow, Panel } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} fitView>
      <Panel position="top-left">top-left</Panel>
      <Panel position="top-center">top-center</Panel>
      <Panel position="top-right">top-right</Panel>
      <Panel position="bottom-left">bottom-left</Panel>
      <Panel position="bottom-center">bottom-center</Panel>
      <Panel position="bottom-right">bottom-right</Panel>
      <Panel position="center-left">center-left</Panel>
      <Panel position="center-right">center-right</Panel>
    </ReactFlow>
  );
}
```

#### 實際應用示例

```jsx
import { ReactFlow, Panel, MiniMap, Controls } from '@xyflow/react';

export default function CustomFlow() {
  return (
    <ReactFlow nodes={nodes} edges={edges}>
      {/* 使用 Panel 創建自定義控制面板 */}
      <Panel position="top-left">
        <div className="custom-controls">
          <button onClick={handleSave}>Save</button>
          <button onClick={handleReset}>Reset</button>
        </div>
      </Panel>

      {/* 使用 Panel 顯示信息 */}
      <Panel position="top-right">
        <div className="info-panel">
          Nodes: {nodes.length} | Edges: {edges.length}
        </div>
      </Panel>

      <MiniMap />
      <Controls />
    </ReactFlow>
  );
}
```

### 📘 TypeScript 類型定義

```typescript
type PanelPosition =
  | 'top-left'
  | 'top-center'
  | 'top-right'
  | 'bottom-left'
  | 'bottom-center'
  | 'bottom-right'
  | 'center-left'
  | 'center-right';

type PanelProps = {
  position?: PanelPosition;
} & DetailedHTMLProps<HTMLAttributes<HTMLDivElement>, HTMLDivElement>;
```

---

## ViewportPortal

### 📝 組件描述

`<ViewportPortal />` 組件可用於將組件添加到節點和邊緣渲染的同一視口中。當您想要渲染遵循與節點和邊緣相同座標系統的自定義組件，並且也受縮放和平移影響時，這非常有用。

**源碼位置**: [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/components/ViewportPortal/index.tsx)

### 🎯 主要用途

- 在視口座標系統中渲染自定義組件
- 組件隨視口縮放和平移
- 與節點和邊緣共享相同的座標空間
- 適用於背景元素、裝飾性內容等

### 📦 Props 參數

| 屬性       | 類型        | 描述           | 默認值 |
| ---------- | ----------- | -------------- | ------ |
| `children` | `ReactNode` | 要渲染的子組件 | -      |

### 💻 使用範例

#### 基本用法

```jsx
import React from 'react';
import { ViewportPortal } from '@xyflow/react';

export default function () {
  return (
    <ViewportPortal>
      <div
        style={{
          transform: 'translate(100px, 100px)',
          position: 'absolute'
        }}
      >
        This div is positioned at [100, 100] on the flow.
      </div>
    </ViewportPortal>
  );
}
```

#### 高級示例：添加自定義背景元素

```jsx
import { ReactFlow, ViewportPortal } from '@xyflow/react';

function CustomBackgroundElement() {
  return (
    <ViewportPortal>
      <div
        style={{
          position: 'absolute',
          transform: 'translate(200px, 200px)',
          width: '100px',
          height: '100px',
          background: 'rgba(255, 0, 0, 0.1)',
          border: '2px dashed red',
          borderRadius: '50%',
          pointerEvents: 'none', // 不阻擋點擊事件
        }}
      >
        Custom Circle
      </div>
    </ViewportPortal>
  );
}

export default function Flow() {
  return (
    <ReactFlow nodes={nodes} edges={edges}>
      <CustomBackgroundElement />
    </ReactFlow>
  );
}
```

#### 示例：創建網格標記

```jsx
import { ReactFlow, ViewportPortal, useViewport } from '@xyflow/react';

function GridMarkers() {
  const viewport = useViewport();

  const markers = [];
  for (let i = 0; i < 10; i++) {
    markers.push(
      <div
        key={i}
        style={{
          position: 'absolute',
          transform: `translate(${i * 100}px, ${i * 100}px)`,
          width: '20px',
          height: '20px',
          background: 'blue',
          borderRadius: '50%',
        }}
      />
    );
  }

  return <ViewportPortal>{markers}</ViewportPortal>;
}

export default function Flow() {
  return (
    <ReactFlow nodes={nodes} edges={edges}>
      <GridMarkers />
    </ReactFlow>
  );
}
```

### 🔑 關鍵特性

1. **座標系統一致性**：ViewportPortal 內的元素使用與節點和邊緣相同的座標系統
2. **縮放和平移**：內容會隨著視口的縮放和平移而變換
3. **定位控制**：使用 CSS `transform` 和 `position: absolute` 來精確定位元素
4. **層級管理**：可以控制渲染順序和層級關係

### ⚠️ 重要注意事項

- ViewportPortal 內的元素會受到視口變換的影響
- 使用 `position: 'absolute'` 和 `transform` 來定位元素
- 如果不希望元素阻擋用戶交互，使用 `pointerEvents: 'none'`
- 元素的座標是相對於視口的，而不是相對於畫布

### 📘 TypeScript 類型定義

```typescript
type ViewportPortalProps = {
  children: ReactNode;
};
```

---

## 最佳實踐建議

### NodeResizer 最佳實踐

1. **性能優化**：對於大量可調整大小的節點，考慮使用 `memo` 包裝組件
2. **限制尺寸**：始終設置 `minWidth` 和 `minHeight` 防止節點變得太小
3. **用戶體驗**：使用 `keepAspectRatio` 保持特定節點的比例
4. **視覺反饋**：自定義 `handleStyle` 和 `lineStyle` 以匹配應用主題

### NodeToolbar 最佳實踐

1. **選擇狀態**：默認行為（僅在選中時顯示）通常是最佳選擇
2. **多節點工具欄**：使用 `nodeId` 數組為相關節點組提供共享工具欄
3. **位置選擇**：根據節點內容選擇合適的工具欄位置
4. **內容簡潔**：工具欄內容應簡潔明了，避免過多按鈕

### Panel 最佳實踐

1. **位置規劃**：合理規劃各個面板的位置，避免重疊
2. **響應式設計**：考慮不同屏幕尺寸下面板的顯示
3. **樣式一致性**：保持所有面板的視覺風格一致
4. **功能分組**：將相關功能放在同一個面板中

### ViewportPortal 最佳實踐

1. **性能考慮**：避免在 ViewportPortal 中渲染大量動態元素
2. **事件處理**：正確設置 `pointerEvents` 以避免阻擋用戶交互
3. **座標計算**：使用 `useViewport` hook 獲取當前視口狀態
4. **層級管理**：使用 CSS `z-index` 控制元素的顯示層級

---

## 相關資源

- [React Flow 官方文檔](https://reactflow.dev/)
- [React Flow GitHub](https://github.com/xyflow/xyflow)
- [React Flow 示例](https://reactflow.dev/examples)
- [React Flow Discord](https://discord.gg/RVmnytFmGW)

## 更新日誌

- 最後更新：2025年11月12日
- 文檔版本：基於 React Flow 最新版本

---

**注意**：本文檔由官方文檔整理而成，用於 LLM 理解和使用。如有疑問，請參考 [官方文檔](https://reactflow.dev/api-reference)。

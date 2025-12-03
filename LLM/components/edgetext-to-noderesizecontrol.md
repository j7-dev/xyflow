# React Flow Components API Reference
# EdgeText, EdgeToolbar, Handle, MiniMap, NodeResizeControl

本文檔包含五個 React Flow 組件的完整 API 參考資訊，用於 LLM 理解和使用。

---

## 1. `<EdgeText />`

### 組件描述
`<EdgeText />` 是一個輔助組件，用於在自定義邊緣（custom edges）中顯示文本標籤。它提供了豐富的樣式選項，包括背景、邊框和定位控制。

**GitHub 源碼**: [EdgeText.tsx](https://github.com/xyflow/xyflow/blob/main/packages/react/src/components/Edges/EdgeText.tsx)

### Props 參數

**TypeScript 類型**: `EdgeTextProps`

| 參數                  | 類型                                          | 必填 | 默認值 | 說明                                                           |
| --------------------- | --------------------------------------------- | ---- | ------ | -------------------------------------------------------------- |
| `x`                   | `number`                                      | ✅    | -      | 標籤渲染的 x 座標位置                                          |
| `y`                   | `number`                                      | ✅    | -      | 標籤渲染的 y 座標位置                                          |
| `label`               | `ReactNode`                                   | ❌    | -      | 要沿邊緣渲染的標籤或自定義元素，通常是文本標籤或某些自定義控件 |
| `labelStyle`          | `CSSProperties`                               | ❌    | -      | 應用於標籤的自定義樣式                                         |
| `labelShowBg`         | `boolean`                                     | ❌    | -      | 是否顯示標籤背景                                               |
| `labelBgStyle`        | `CSSProperties`                               | ❌    | -      | 標籤背景的自定義樣式                                           |
| `labelBgPadding`      | `[number, number]`                            | ❌    | -      | 標籤背景的內邊距 [水平, 垂直]                                  |
| `labelBgBorderRadius` | `number`                                      | ❌    | -      | 標籤背景的邊框圓角                                             |
| `...props`            | `Omit<SVGAttributes<SVGElement>, "x" \| "y">` | ❌    | -      | 其他標準 React SVG 屬性（如 `onClick`, `className` 等）        |

### 使用範例

```tsx
import { EdgeText } from '@xyflow/react';

export function CustomEdgeLabel({ label }) {
  return (
    <EdgeText
      x={100}
      y={100}
      label={label}
      labelStyle={{ fill: 'white' }}
      labelShowBg
      labelBgStyle={{ fill: 'red' }}
      labelBgPadding={[2, 4]}
      labelBgBorderRadius={2}
    />
  );
}
```

### 重要注意事項

1. **SVG 元素**: 這是一個 SVG 組件，應該在 SVG 上下文中使用
2. **坐標系統**: x 和 y 坐標是相對於邊緣路徑的絕對位置
3. **自定義樣式**: 支持所有標準 SVG 和 React 屬性
4. **背景控制**: 可以通過 `labelShowBg` 控制是否顯示背景

---

## 2. `<EdgeToolbar />`

### 組件描述
`<EdgeToolbar />` 組件可以在自定義邊緣的一側渲染工具欄。此工具欄不會隨視口縮放，因此在縮小時內容不會變得太小。

**GitHub 源碼**: [EdgeToolbar.tsx](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/EdgeToolbar/EdgeToolbar.tsx)

### Props 參數

| 參數        | 類型                             | 必填 | 默認值     | 說明                                          |
| ----------- | -------------------------------- | ---- | ---------- | --------------------------------------------- |
| `edgeId`    | `string`                         | ✅    | -          | 工具欄必須附加到的邊緣 ID                     |
| `x`         | `number`                         | ✅    | -          | 邊緣工具欄的 x 座標位置                       |
| `y`         | `number`                         | ✅    | -          | 邊緣工具欄的 y 座標位置                       |
| `isVisible` | `boolean`                        | ❌    | `false`    | 如果為 true，即使邊緣未被選中，工具欄也會顯示 |
| `alignX`    | `"left" \| "center" \| "right"`  | ❌    | `"center"` | 相對於傳遞的 x 位置對齊垂直工具欄位置         |
| `alignY`    | `"center" \| "top" \| "bottom"`  | ❌    | `"center"` | 相對於傳遞的 y 位置對齊水平工具欄位置         |
| `...props`  | `HTMLAttributes<HTMLDivElement>` | ❌    | -          | 其他 HTML div 屬性                            |

### 使用範例

```tsx
import { memo } from 'react';
import { EdgeToolbar, BaseEdge, getBezierPath, type EdgeProps } from '@xyflow/react';

function CustomEdge(props: EdgeProps) {
  const [edgePath, centerX, centerY] = getBezierPath(props);

  return (
    <>
      <BaseEdge id={props.id} path={edgePath} />
      <EdgeToolbar
        edgeId={props.id}
        x={centerX}
        y={centerY}
        isVisible
      >
        <button>
          some button
        </button>
      </EdgeToolbar>
    </>
  );
}

export default memo(CustomEdge);
```

### 重要注意事項

1. **默認行為**: 默認情況下，工具欄僅在選中邊緣時可見，可通過設置 `isVisible={true}` 覆蓋此行為
2. **不隨縮放**: 工具欄內容不會隨視口縮放而變化
3. **對齊選項**: 提供靈活的對齊選項以控制工具欄相對於指定位置的顯示
4. **自定義內容**: 可以在工具欄內放置任何 React 組件

---

## 3. `<Handle />`

### 組件描述
`<Handle />` 組件用於自定義節點中定義連接點。它允許你控制節點的輸入和輸出端點。

**GitHub 源碼**: [Handle/index.tsx](https://github.com/xyflow/xyflow/blob/main/packages/react/src/components/Handle/index.tsx)

### Props 參數

**TypeScript 類型**: `HandleProps`

| 參數                 | 類型                                                                            | 必填 | 默認值         | 說明                                                                                                                                          |
| -------------------- | ------------------------------------------------------------------------------- | ---- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`               | `'source' \| 'target'`                                                          | ✅    | `"source"`     | 句柄類型：source（源）或 target（目標）                                                                                                       |
| `position`           | `Position`                                                                      | ✅    | `Position.Top` | 句柄相對於節點的位置。在水平流中，源句柄通常是 `Position.Right`；在垂直流中通常是 `Position.Top`                                              |
| `id`                 | `string \| null`                                                                | ❌    | -              | 句柄的唯一 ID                                                                                                                                 |
| `isConnectable`      | `boolean`                                                                       | ❌    | `true`         | 是否可以連接到/從此句柄                                                                                                                       |
| `isConnectableStart` | `boolean`                                                                       | ❌    | `true`         | 連接是否可以從此句柄開始                                                                                                                      |
| `isConnectableEnd`   | `boolean`                                                                       | ❌    | `true`         | 連接是否可以在此句柄結束                                                                                                                      |
| `isValidConnection`  | `IsValidConnection`                                                             | ❌    | -              | 當連接拖動到此句柄時調用。可用於執行基於連接目標和源的自定義驗證邏輯。建議將此邏輯移至主 ReactFlow 組件的 `isValidConnection` prop 以提高性能 |
| `onConnect`          | `OnConnect`                                                                     | ❌    | -              | 建立連接時調用的回調函數                                                                                                                      |
| `...props`           | `Omit<DetailedHTMLProps<HTMLAttributes<HTMLDivElement>, HTMLDivElement>, "id">` | ❌    | -              | 其他標準 HTML div 屬性                                                                                                                        |

### 使用範例

```tsx
import { Handle, Position } from '@xyflow/react';

export const CustomNode = ({ data }) => {
  return (
    <>
      <div style={{ padding: '10px 20px' }}>
        {data.label}
      </div>
      <Handle type="target" position={Position.Left} />
      <Handle type="source" position={Position.Right} />
    </>
  );
};
```

### TypeScript 類型

```typescript
import { Position } from '@xyflow/react';

// Position 枚舉值
enum Position {
  Top = 'top',
  Right = 'right',
  Bottom = 'bottom',
  Left = 'left'
}
```

### 重要注意事項

1. **必須在自定義節點中使用**: Handle 組件必須在自定義節點組件內使用
2. **多個句柄**: 一個節點可以有多個 source 和 target 句柄
3. **唯一 ID**: 如果一個節點有多個相同類型的句柄，必須為每個句柄提供唯一的 `id`
4. **位置控制**: 使用 `Position` 枚舉來控制句柄在節點上的位置
5. **連接驗證**: 可以使用 `isValidConnection` 進行自定義連接驗證，但建議在 ReactFlow 主組件上設置以提高性能

---

## 4. `<MiniMap />`

### 組件描述
`<MiniMap />` 組件用於渲染流程圖的概覽視圖。它將每個節點渲染為 SVG 元素，並可視化當前視口相對於整個流程的位置。

**GitHub 源碼**: [MiniMap.tsx](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/MiniMap/MiniMap.tsx)

### Props 參數

**TypeScript 類型**: `MiniMapProps`

| 參數               | 類型                                                | 必填 | 默認值                       | 說明                                                          |
| ------------------ | --------------------------------------------------- | ---- | ---------------------------- | ------------------------------------------------------------- |
| `position`         | `PanelPosition`                                     | ❌    | `PanelPosition.BottomRight`  | 小地圖在畫布上的位置                                          |
| `nodeColor`        | `string \| GetMiniMapNodeAttribute<Node>`           | ❌    | `"#e2e2e2"`                  | 小地圖上節點的顏色。可以是字符串或返回顏色的函數              |
| `nodeStrokeColor`  | `string \| GetMiniMapNodeAttribute<Node>`           | ❌    | `"transparent"`              | 小地圖上節點的描邊顏色                                        |
| `nodeClassName`    | `string \| GetMiniMapNodeAttribute<Node>`           | ❌    | `""`                         | 應用於小地圖上節點的類名                                      |
| `nodeBorderRadius` | `number`                                            | ❌    | `5`                          | 小地圖上節點的邊框圓角                                        |
| `nodeStrokeWidth`  | `number`                                            | ❌    | `2`                          | 小地圖上節點的描邊寬度                                        |
| `nodeComponent`    | `ComponentType<MiniMapNodeProps>`                   | ❌    | -                            | 用於在小地圖中渲染節點的自定義組件。此組件必須渲染 SVG 元素！ |
| `bgColor`          | `string`                                            | ❌    | -                            | 小地圖的背景顏色                                              |
| `maskColor`        | `string`                                            | ❌    | `"rgba(240, 240, 240, 0.6)"` | 覆蓋視口外部分的遮罩顏色                                      |
| `maskStrokeColor`  | `string`                                            | ❌    | `"transparent"`              | 表示視口的遮罩描邊顏色                                        |
| `maskStrokeWidth`  | `number`                                            | ❌    | `1`                          | 表示視口的遮罩描邊寬度                                        |
| `onClick`          | `(event: MouseEvent, position: XYPosition) => void` | ❌    | -                            | 點擊小地圖時調用的回調                                        |
| `onNodeClick`      | `(event: MouseEvent, node: Node) => void`           | ❌    | -                            | 點擊小地圖上的節點時調用的回調                                |
| `pannable`         | `boolean`                                           | ❌    | `false`                      | 是否可以通過在小地圖內拖動來平移視口                          |
| `zoomable`         | `boolean`                                           | ❌    | `false`                      | 是否可以通過在小地圖內滾動來縮放視口                          |
| `ariaLabel`        | `string \| null`                                    | ❌    | `"Mini Map"`                 | 小地圖的無障礙標籤                                            |
| `inversePan`       | `boolean`                                           | ❌    | -                            | 平移小地圖視口時反轉方向                                      |
| `zoomStep`         | `number`                                            | ❌    | `10`                         | 在小地圖上放大/縮小的步長                                     |
| `offsetScale`      | `number`                                            | ❌    | `5`                          | 在小地圖上偏移視口，作為內邊距                                |
| `...props`         | `Omit<HTMLAttributes<SVGSVGElement>, "onClick">`    | ❌    | -                            | 其他 SVG 元素屬性                                             |

### 使用範例

#### 基本用法

```tsx
import { ReactFlow, MiniMap } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <MiniMap nodeStrokeWidth={3} />
    </ReactFlow>
  );
}
```

#### 使小地圖可交互

```tsx
import { ReactFlow, MiniMap } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <MiniMap pannable zoomable />
    </ReactFlow>
  );
}
```

#### 實現自定義小地圖節點

```tsx
import { ReactFlow, MiniMap } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <MiniMap nodeComponent={MiniMapNode} />
    </ReactFlow>
  );
}

function MiniMapNode({ x, y }) {
  return <circle cx={x} cy={y} r="50" />;
}
```

#### 自定義小地圖節點顏色

```tsx
import { ReactFlow, MiniMap } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <MiniMap nodeColor={nodeColor} />
    </ReactFlow>
  );
}

function nodeColor(node) {
  switch (node.type) {
    case 'input':
      return '#6ede87';
    case 'output':
      return '#6865A5';
    default:
      return '#ff0072';
  }
}
```

### TypeScript 支持

此組件接受自定義節點類型的泛型參數：

```tsx
<MiniMap<CustomNodeType> nodeColor={nodeColor} />
```

### 重要注意事項

1. **SVG 渲染**: 小地圖使用 SVG 渲染，自定義節點組件也必須使用 SVG 元素
2. **默認非交互**: 默認情況下小地圖是非交互的，需要設置 `pannable` 或 `zoomable` 使其可交互
3. **性能優化**: 對於大型圖表，可以使用簡化的節點渲染來提高性能
4. **動態著色**: 可以使用函數動態計算節點顏色、描邊和類名
5. **無障礙性**: 提供了 `ariaLabel` prop 以支持屏幕閱讀器

---

## 5. `<NodeResizeControl />`

### 組件描述
`<NodeResizeControl />` 組件用於創建自定義的節點調整大小 UI。你可以傳遞子元素（如圖標）來自定義調整大小控制的外觀。

**GitHub 源碼**: [NodeResizeControl.tsx](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/NodeResizer/NodeResizeControl.tsx)

### Props 參數

**TypeScript 類型**: `ResizeControlProps`

| 參數              | 類型                                                                                  | 必填 | 默認值             | 說明                                                               |
| ----------------- | ------------------------------------------------------------------------------------- | ---- | ------------------ | ------------------------------------------------------------------ |
| `nodeId`          | `string`                                                                              | ❌    | -                  | 正在調整大小的節點的 ID                                            |
| `color`           | `string`                                                                              | ❌    | -                  | 調整大小控制的顏色                                                 |
| `minWidth`        | `number`                                                                              | ❌    | `10`               | 節點的最小寬度                                                     |
| `minHeight`       | `number`                                                                              | ❌    | `10`               | 節點的最小高度                                                     |
| `maxWidth`        | `number`                                                                              | ❌    | `Number.MAX_VALUE` | 節點的最大寬度                                                     |
| `maxHeight`       | `number`                                                                              | ❌    | `Number.MAX_VALUE` | 節點的最大高度                                                     |
| `keepAspectRatio` | `boolean`                                                                             | ❌    | `false`            | 調整大小時是否保持縱橫比                                           |
| `shouldResize`    | `(event: ResizeDragEvent, params: ResizeParamsWithDirection) => boolean`              | ❌    | -                  | 用於確定節點是否應調整大小的回調                                   |
| `autoScale`       | `boolean`                                                                             | ❌    | `true`             | 是否根據縮放級別縮放控制項                                         |
| `onResizeStart`   | `OnResizeStart`                                                                       | ❌    | -                  | 開始調整大小時調用的回調                                           |
| `onResize`        | `OnResize`                                                                            | ❌    | -                  | 調整大小期間調用的回調                                             |
| `onResizeEnd`     | `OnResizeEnd`                                                                         | ❌    | -                  | 調整大小結束時調用的回調                                           |
| `position`        | `ControlLinePosition \| 'top-left' \| 'top-right' \| 'bottom-left' \| 'bottom-right'` | ❌    | -                  | 控制項的位置                                                       |
| `variant`         | `ResizeControlVariant`                                                                | ❌    | `"handle"`         | 控制項的變體樣式                                                   |
| `resizeDirection` | `'horizontal' \| 'vertical'`                                                          | ❌    | -                  | 用戶可以調整節點大小的方向。如果未提供，用戶可以在任何方向調整大小 |
| `className`       | `string`                                                                              | ❌    | -                  | 自定義 CSS 類名                                                    |
| `style`           | `CSSProperties`                                                                       | ❌    | -                  | 自定義樣式對象                                                     |
| `children`        | `ReactNode`                                                                           | ❌    | -                  | 自定義子元素（如圖標）                                             |

### TypeScript 類型定義

```typescript
// 調整大小事件類型
type ResizeDragEvent = MouseEvent | TouchEvent;

// 調整大小參數
interface ResizeParamsWithDirection extends ResizeParams {
  direction: [number, number];
}

interface ResizeParams {
  x: number;
  y: number;
  width: number;
  height: number;
}

// 回調類型
type OnResizeStart = (event: ResizeDragEvent, params: ResizeParams) => void;
type OnResize = (event: ResizeDragEvent, params: ResizeParams) => void;
type OnResizeEnd = (event: ResizeDragEvent, params: ResizeParams) => void;

// 控制項位置
type ControlLinePosition = 'top' | 'right' | 'bottom' | 'left';

// 控制項變體
type ResizeControlVariant = 'handle' | 'line';
```

### 使用範例

#### 基本用法

```tsx
import { NodeResizeControl } from '@xyflow/react';

function ResizableNode({ data }) {
  return (
    <>
      <NodeResizeControl
        minWidth={100}
        minHeight={50}
      />
      <div>{data.label}</div>
    </>
  );
}
```

#### 帶自定義圖標

```tsx
import { NodeResizeControl } from '@xyflow/react';
import { ResizeIcon } from './icons';

function ResizableNode({ data }) {
  return (
    <>
      <NodeResizeControl
        position="bottom-right"
        variant="handle"
      >
        <ResizeIcon />
      </NodeResizeControl>
      <div>{data.label}</div>
    </>
  );
}
```

#### 保持縱橫比

```tsx
import { NodeResizeControl } from '@xyflow/react';

function ResizableNode({ data }) {
  return (
    <>
      <NodeResizeControl
        keepAspectRatio
        minWidth={100}
        minHeight={100}
      />
      <div>{data.label}</div>
    </>
  );
}
```

#### 限制調整方向

```tsx
import { NodeResizeControl } from '@xyflow/react';

function ResizableNode({ data }) {
  return (
    <>
      <NodeResizeControl
        resizeDirection="horizontal"
        position="right"
      />
      <div>{data.label}</div>
    </>
  );
}
```

#### 使用回調函數

```tsx
import { NodeResizeControl } from '@xyflow/react';

function ResizableNode({ data }) {
  const handleResizeStart = (event, params) => {
    console.log('Resize started', params);
  };

  const handleResize = (event, params) => {
    console.log('Resizing', params);
  };

  const handleResizeEnd = (event, params) => {
    console.log('Resize ended', params);
  };

  return (
    <>
      <NodeResizeControl
        onResizeStart={handleResizeStart}
        onResize={handleResize}
        onResizeEnd={handleResizeEnd}
      />
      <div>{data.label}</div>
    </>
  );
}
```

### 重要注意事項

1. **必須在自定義節點中使用**: NodeResizeControl 必須在自定義節點組件內使用
2. **多個控制項**: 可以在一個節點上使用多個調整大小控制項，放置在不同位置
3. **縱橫比**: 使用 `keepAspectRatio` 時，節點會在調整大小時保持原始比例
4. **方向限制**: 可以通過 `resizeDirection` 限制只能水平或垂直調整大小
5. **自動縮放**: 默認情況下控制項會隨視口縮放而縮放（`autoScale={true}`）
6. **自定義驗證**: 使用 `shouldResize` 回調可以實現自定義調整大小邏輯
7. **最小/最大限制**: 始終設置合理的 `minWidth` 和 `minHeight` 以防止節點變得太小

---

## 最佳實踐總結

### EdgeText
- 在自定義邊緣中使用 `EdgeText` 來顯示標籤
- 使用 `labelShowBg` 提供背景以提高可讀性
- 通過 `labelBgPadding` 控制背景與文本的間距

### EdgeToolbar
- 默認將 `isVisible` 設為 `false`，僅在選中時顯示工具欄
- 使用 `getBezierPath` 等工具函數計算中心點位置
- 工具欄內容應簡潔，避免過於複雜的 UI

### Handle
- 為多個相同類型的句柄提供唯一的 `id`
- 使用合適的 `position` 以匹配流程方向（水平或垂直）
- 將驗證邏輯放在 ReactFlow 組件級別以提高性能
- 考慮使用 `isConnectable` 動態控制連接能力

### MiniMap
- 對於大型圖表，使用簡化的 `nodeComponent` 提高性能
- 根據節點類型使用函數動態設置顏色
- 僅在需要時啟用 `pannable` 和 `zoomable`
- 設置適當的 `ariaLabel` 以提高可訪問性

### NodeResizeControl
- 始終設置合理的 `minWidth` 和 `minHeight`
- 使用 `keepAspectRatio` 保持特定類型節點的比例
- 通過 `variant` 選擇合適的控制項樣式（handle 或 line）
- 使用回調函數（onResize 等）更新節點數據和 UI

---

## 相關資源

- [React Flow 官方文檔](https://reactflow.dev/)
- [React Flow API 參考](https://reactflow.dev/api-reference)
- [React Flow GitHub](https://github.com/xyflow/xyflow)
- [React Flow 示例](https://reactflow.dev/examples)
- [React Flow Discord 社群](https://discord.gg/RVmnytFmGW)

---

**文檔更新日期**: 2025年12月3日
**基於版本**: React Flow v11 (2025年11月12日更新)

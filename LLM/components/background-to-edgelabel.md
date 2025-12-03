# React Flow 組件 API 參考：Background 到 EdgeLabelRenderer

> 本文檔包含 React Flow 核心組件的完整 API 參考，包括 Background、BaseEdge、ControlButton、Controls 和 EdgeLabelRenderer。
>
> 最後更新：2025年11月12日

---

## 目錄

1. [Background 組件](#background-組件)
2. [BaseEdge 組件](#baseedge-組件)
3. [ControlButton 組件](#controlbutton-組件)
4. [Controls 組件](#controls-組件)
5. [EdgeLabelRenderer 組件](#edgelabelrenderer-組件)

---

## Background 組件

### 概述

`<Background />` 組件提供了一個便捷的方式來渲染節點式 UI 中常見的不同類型背景。它提供三種變體：`lines`（線條）、`dots`（點）和 `cross`（十字）。

**源代碼：** [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/Background/Background.tsx)

### 基本用法

```tsx
import { useState } from 'react';
import { ReactFlow, Background, BackgroundVariant } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow defaultNodes={[...]} defaultEdges={[...]}>
      <Background color="#ccc" variant={BackgroundVariant.Dots} />
    </ReactFlow>
  );
}
```

### Props 參數

| 參數                | 類型                         | 默認值                   | 說明                                                                                                                                             |
| ------------------- | ---------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id?`               | `string`                     | -                        | 當頁面上存在多個背景時，每個背景都應具有唯一的 id                                                                                                |
| `color?`            | `string`                     | -                        | 圖案的顏色                                                                                                                                       |
| `bgColor?`          | `string`                     | -                        | 背景的顏色                                                                                                                                       |
| `className?`        | `string`                     | -                        | 應用於容器的類名                                                                                                                                 |
| `patternClassName?` | `string`                     | -                        | 應用於圖案的類名                                                                                                                                 |
| `gap?`              | `number \| [number, number]` | `20`                     | 圖案之間的間隙。傳入元組可以獨立控制 x 和 y 間隙                                                                                                 |
| `size?`             | `number`                     | `1` (Dots) / `6` (Cross) | 每個點的半徑或每個矩形的大小（當使用 `BackgroundVariant.Dots` 或 `BackgroundVariant.Cross` 時）。當使用 `BackgroundVariant.Lines` 時此參數被忽略 |
| `offset?`           | `number \| [number, number]` | `0`                      | 圖案的偏移量                                                                                                                                     |
| `lineWidth?`        | `number`                     | `1`                      | 繪製圖案時使用的線條粗細                                                                                                                         |
| `variant?`          | `BackgroundVariant`          | `BackgroundVariant.Dots` | 圖案的變體                                                                                                                                       |
| `style?`            | `CSSProperties`              | -                        | 應用於容器的樣式                                                                                                                                 |

### TypeScript 類型定義

```typescript
enum BackgroundVariant {
  Lines = 'lines',
  Dots = 'dots',
  Cross = 'cross'
}

interface BackgroundProps {
  id?: string;
  color?: string;
  bgColor?: string;
  className?: string;
  patternClassName?: string;
  gap?: number | [number, number];
  size?: number;
  offset?: number | [number, number];
  lineWidth?: number;
  variant?: BackgroundVariant;
  style?: CSSProperties;
}
```

### 使用範例

#### 組合多個背景

可以將多個 `<Background />` 組件層疊在一起以創建更有趣的效果。以下範例展示如何渲染一個方格網格，每 10 條線強調一次。

```tsx
import { ReactFlow, Background, BackgroundVariant } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

export default function Flow() {
  return (
    <ReactFlow defaultNodes={[...]} defaultEdges={[...]}>
      <Background
        id="1"
        gap={10}
        color="#f1f1f1"
        variant={BackgroundVariant.Lines}
      />
      <Background
        id="2"
        gap={100}
        color="#ccc"
        variant={BackgroundVariant.Lines}
      />
    </ReactFlow>
  );
}
```

### 重要注意事項

- **唯一 ID**：當組合多個 `<Background />` 組件時，為每個組件提供唯一的 `id` prop 是非常重要的！
- **圖案變體**：使用 `BackgroundVariant` 枚舉來指定背景圖案類型
- **間隙控制**：可以使用單個數字或元組 `[x, y]` 來精確控制圖案間隙

---

## BaseEdge 組件

### 概述

`<BaseEdge />` 組件在內部用於所有邊緣。它可以在自定義邊緣中使用，並為您處理不可見的輔助邊緣和邊緣標籤。

**源代碼：** [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/components/Edges/BaseEdge.tsx)

### 基本用法

```tsx
import { BaseEdge } from '@xyflow/react';

export function CustomEdge({ sourceX, sourceY, targetX, targetY, ...props }) {
  const [edgePath] = getStraightPath({
    sourceX,
    sourceY,
    targetX,
    targetY,
  });

  const { label, labelStyle, markerStart, markerEnd, interactionWidth } = props;

  return (
    <BaseEdge
      path={edgePath}
      label={label}
      labelStyle={labelStyle}
      markerEnd={markerEnd}
      markerStart={markerStart}
      interactionWidth={interactionWidth}
    />
  );
}
```

### Props 參數

| 參數                   | 類型                                                                                 | 默認值     | 說明                                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `path`                 | `string`                                                                             | **(必需)** | 定義邊緣的 SVG 路徑字符串。應該類似於 `'M 0 0 L 100 100'` 的簡單線條。可以使用 `getSimpleBezierEdge` 等工具函數生成此字符串                   |
| `markerStart?`         | `string`                                                                             | -          | 邊緣起點使用的 SVG 標記 id。應在單獨的 SVG 文檔或元素的 `<defs>` 元素中定義。使用格式 `"url(#markerId)"`，其中 `markerId` 是您的標記定義的 id |
| `markerEnd?`           | `string`                                                                             | -          | 邊緣終點使用的 SVG 標記 id。格式同 `markerStart`                                                                                              |
| `label?`               | `ReactNode`                                                                          | -          | 沿邊緣渲染的標籤或自定義元素。通常是文本標籤或一些自定義控件                                                                                  |
| `labelStyle?`          | `CSSProperties`                                                                      | -          | 應用於標籤的自定義樣式                                                                                                                        |
| `labelShowBg?`         | `boolean`                                                                            | -          | 是否顯示標籤背景                                                                                                                              |
| `labelBgStyle?`        | `CSSProperties`                                                                      | -          | 標籤背景的樣式                                                                                                                                |
| `labelBgPadding?`      | `[number, number]`                                                                   | -          | 標籤背景的內邊距                                                                                                                              |
| `labelBgBorderRadius?` | `number`                                                                             | -          | 標籤背景的圓角半徑                                                                                                                            |
| `interactionWidth?`    | `number`                                                                             | `20`       | 用戶可以與之交互的邊緣周圍不可見區域的寬度。這對於使邊緣更容易點擊或懸停很有用                                                                |
| `labelX?`              | `number`                                                                             | -          | 邊緣標籤的 x 位置                                                                                                                             |
| `labelY?`              | `number`                                                                             | -          | 邊緣標籤的 y 位置                                                                                                                             |
| `...props`             | `Omit<SVGAttributes<SVGPathElement>, "d" \| "path" \| "markerStart" \| "markerEnd">` | -          | 其他 SVG 路徑元素屬性                                                                                                                         |

### TypeScript 類型定義

```typescript
interface BaseEdgeProps extends Omit<SVGAttributes<SVGPathElement>, "d" | "path" | "markerStart" | "markerEnd"> {
  path: string;
  markerStart?: string;
  markerEnd?: string;
  label?: ReactNode;
  labelStyle?: CSSProperties;
  labelShowBg?: boolean;
  labelBgStyle?: CSSProperties;
  labelBgPadding?: [number, number];
  labelBgBorderRadius?: number;
  interactionWidth?: number;
  labelX?: number;
  labelY?: number;
}
```

### 重要注意事項

- **邊緣標記**：如果要將邊緣標記與 `<BaseEdge />` 組件一起使用，可以將傳遞給自定義邊緣的 `markerStart` 或 `markerEnd` props 傳遞給 `<BaseEdge />` 組件
- **EdgeProps 類型**：可以通過查看 [EdgeProps](https://reactflow.dev/api-reference/types/edge-props) 類型來查看傳遞給自定義邊緣的所有 props
- **路徑生成**：使用 React Flow 提供的工具函數（如 `getStraightPath`、`getBezierPath`、`getSmoothStepPath` 等）來生成 `path` 字符串

---

## ControlButton 組件

### 概述

您可以通過使用 `<ControlButton />` 組件並將其作為子元素傳遞給 [<Controls />](https://reactflow.dev/api-reference/components/controls) 組件，向控制面板添加按鈕。

**源代碼：** [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/Controls/ControlButton.tsx)

### 基本用法

```tsx
import { MagicWand } from '@radix-ui/react-icons';
import { ReactFlow, Controls, ControlButton } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <Controls>
        <ControlButton onClick={() => alert('Something magical just happened. ✨')}>
          <MagicWand />
        </ControlButton>
      </Controls>
    </ReactFlow>
  );
}
```

### Props 參數

| 參數       | 類型                                      | 說明                                                                 |
| ---------- | ----------------------------------------- | -------------------------------------------------------------------- |
| `...props` | `ButtonHTMLAttributes<HTMLButtonElement>` | `<ControlButton />` 組件接受 HTML `<button />` 元素上的任何有效 prop |

### TypeScript 類型定義

```typescript
interface ControlButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  // 繼承所有標準 HTML button 屬性
}
```

### 使用場景

- 在控制面板中添加自定義功能按鈕
- 擴展默認控制面板的功能
- 創建特定於應用程序的快捷操作
- 集成第三方圖標庫（如 Radix UI、Font Awesome 等）

---

## Controls 組件

### 概述

`<Controls />` 組件渲染一個小面板，其中包含便捷的按鈕來放大、縮小、適配視圖和鎖定視口。

**源代碼：** [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/additional-components/Controls/Controls.tsx)

### 基本用法

```tsx
import { ReactFlow, Controls } from '@xyflow/react';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <Controls />
    </ReactFlow>
  );
}
```

### Props 參數

TypeScript 用戶注意：`<Controls />` 組件的 props 類型導出為 `ControlProps`。

| 參數                   | 類型                                   | 默認值                     | 說明                                                                   |
| ---------------------- | -------------------------------------- | -------------------------- | ---------------------------------------------------------------------- |
| `showZoom?`            | `boolean`                              | `true`                     | 是否顯示放大和縮小按鈕。這些按鈕每次按下都會按固定量調整視口縮放       |
| `showFitView?`         | `boolean`                              | `true`                     | 是否顯示適配視圖按鈕。默認情況下，此按鈕會調整視口以便一次看到所有節點 |
| `showInteractive?`     | `boolean`                              | `true`                     | 顯示用於切換交互性的按鈕（鎖定按鈕）                                   |
| `fitViewOptions?`      | `FitViewOptionsBase<NodeType>`         | -                          | 自定義適配視圖按鈕的選項。這些選項與您傳遞給 `fitView` 函數的選項相同  |
| `onZoomIn?`            | `() => void`                           | -                          | 點擊放大按鈕時除默認縮放行為外還會調用此函數                           |
| `onZoomOut?`           | `() => void`                           | -                          | 點擊縮小按鈕時除默認縮放行為外還會調用此函數                           |
| `onFitView?`           | `() => void`                           | -                          | 點擊適配視圖按鈕時調用。如果未提供此函數，視口將調整為所有節點可見     |
| `onInteractiveChange?` | `(interactiveStatus: boolean) => void` | -                          | 點擊交互（鎖定）按鈕時調用                                             |
| `position?`            | `PanelPosition`                        | `PanelPosition.BottomLeft` | 控件在面板上的位置                                                     |
| `children?`            | `ReactNode`                            | -                          | 自定義子元素（可以使用 `<ControlButton />` 添加自定義按鈕）            |
| `style?`               | `CSSProperties`                        | -                          | 應用於容器的樣式                                                       |
| `className?`           | `string`                               | -                          | 應用於容器的類名                                                       |
| `aria-label?`          | `string`                               | `'React Flow controls'`    | 無障礙標籤                                                             |
| `orientation?`         | `"horizontal" \| "vertical"`           | `'vertical'`               | 控件的方向                                                             |

### TypeScript 類型定義

```typescript
enum PanelPosition {
  TopLeft = 'top-left',
  TopCenter = 'top-center',
  TopRight = 'top-right',
  BottomLeft = 'bottom-left',
  BottomCenter = 'bottom-center',
  BottomRight = 'bottom-right',
}

interface ControlProps {
  showZoom?: boolean;
  showFitView?: boolean;
  showInteractive?: boolean;
  fitViewOptions?: FitViewOptionsBase<NodeType>;
  onZoomIn?: () => void;
  onZoomOut?: () => void;
  onFitView?: () => void;
  onInteractiveChange?: (interactiveStatus: boolean) => void;
  position?: PanelPosition;
  children?: ReactNode;
  style?: CSSProperties;
  className?: string;
  'aria-label'?: string;
  orientation?: 'horizontal' | 'vertical';
}
```

### 使用範例

#### 帶有自定義按鈕的控件

```tsx
import { ReactFlow, Controls, ControlButton } from '@xyflow/react';
import { MagicWand } from '@radix-ui/react-icons';

export default function Flow() {
  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <Controls position="top-right" orientation="horizontal">
        <ControlButton onClick={() => console.log('Custom action')}>
          <MagicWand />
        </ControlButton>
      </Controls>
    </ReactFlow>
  );
}
```

#### 自定義回調函數

```tsx
import { ReactFlow, Controls } from '@xyflow/react';

export default function Flow() {
  const handleZoomIn = () => {
    console.log('Zoomed in!');
  };

  const handleFitView = () => {
    console.log('Fit view triggered');
  };

  return (
    <ReactFlow nodes={[...]} edges={[...]}>
      <Controls
        onZoomIn={handleZoomIn}
        onFitView={handleFitView}
        fitViewOptions={{ padding: 0.2 }}
      />
    </ReactFlow>
  );
}
```

### 重要注意事項

- **擴展控件**：要擴展或自定義控件，可以使用 [<ControlButton />](https://reactflow.dev/api-reference/components/control-button) 組件
- **位置選項**：使用 `PanelPosition` 枚舉來設置控件面板的位置
- **方向**：可以設置為水平或垂直方向
- **自定義行為**：通過回調函數可以在執行默認操作的同時添加自定義行為

---

## EdgeLabelRenderer 組件

### 概述

邊緣是基於 SVG 的。如果您想渲染更複雜的標籤，可以使用 `<EdgeLabelRenderer />` 組件來訪問基於 div 的渲染器。此組件是一個門戶，將標籤渲染在位於邊緣頂部的 `<div />` 中。

**源代碼：** [GitHub](https://github.com/xyflow/xyflow/blob/main/packages/react/src/components/EdgeLabelRenderer/index.tsx)

**完整範例：** [edge label renderer example](https://reactflow.dev/examples/edges/edge-label-renderer)

### 基本用法

```tsx
import React from 'react';
import { getBezierPath, EdgeLabelRenderer, BaseEdge } from '@xyflow/react';

const CustomEdge = ({ id, data, ...props }) => {
  const [edgePath, labelX, labelY] = getBezierPath(props);

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      <EdgeLabelRenderer>
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${labelX}px,${labelY}px)`,
            background: '#ffcc00',
            padding: 10,
            borderRadius: 5,
            fontSize: 12,
            fontWeight: 700,
          }}
          className="nodrag nopan"
        >
          {data.label}
        </div>
      </EdgeLabelRenderer>
    </>
  );
};

export default CustomEdge;
```

### Props 參數

| 參數       | 類型        | 說明                      |
| ---------- | ----------- | ------------------------- |
| `children` | `ReactNode` | **(必需)** 要渲染的子元素 |

### TypeScript 類型定義

```typescript
interface EdgeLabelRendererProps {
  children: ReactNode;
}
```

### 詳細使用說明

#### 為什麼使用 EdgeLabelRenderer？

1. **SVG 限制**：邊緣默認是 SVG 元素，渲染複雜的 HTML 內容受限
2. **HTML 功能**：允許使用完整的 HTML/CSS 功能來創建豐富的邊緣標籤
3. **交互性**：可以在標籤中添加按鈕、表單等交互元素
4. **樣式靈活性**：使用標準 CSS 而不是 SVG 屬性

#### 位置計算

使用路徑工具函數（如 `getBezierPath`、`getStraightPath` 等）返回的 `labelX` 和 `labelY` 來定位標籤：

```tsx
const [edgePath, labelX, labelY] = getBezierPath({
  sourceX: props.sourceX,
  sourceY: props.sourceY,
  sourcePosition: props.sourcePosition,
  targetX: props.targetX,
  targetY: props.targetY,
  targetPosition: props.targetPosition,
});
```

#### 交互性設置

```tsx
<div
  style={{
    position: 'absolute',
    transform: `translate(-50%, -50%) translate(${labelX}px,${labelY}px)`,
    pointerEvents: 'all', // 啟用鼠標事件
  }}
  className="nodrag nopan" // 防止拖拽和平移
>
  <button onClick={handleClick}>Click me</button>
</div>
```

### 完整範例

#### 帶刪除按鈕的邊緣標籤

```tsx
import React from 'react';
import { getBezierPath, EdgeLabelRenderer, BaseEdge, useReactFlow } from '@xyflow/react';

const CustomEdgeWithButton = ({ id, data, ...props }) => {
  const [edgePath, labelX, labelY] = getBezierPath(props);
  const { setEdges } = useReactFlow();

  const onEdgeClick = () => {
    setEdges((edges) => edges.filter((edge) => edge.id !== id));
  };

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      <EdgeLabelRenderer>
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${labelX}px,${labelY}px)`,
            background: '#fff',
            padding: 8,
            borderRadius: 4,
            border: '1px solid #ddd',
            fontSize: 12,
            fontWeight: 500,
            pointerEvents: 'all',
          }}
          className="nodrag nopan"
        >
          <span>{data.label}</span>
          <button
            onClick={onEdgeClick}
            style={{
              marginLeft: 8,
              cursor: 'pointer',
              background: '#ff6b6b',
              color: 'white',
              border: 'none',
              borderRadius: 3,
              padding: '2px 6px',
            }}
          >
            ×
          </button>
        </div>
      </EdgeLabelRenderer>
    </>
  );
};

export default CustomEdgeWithButton;
```

#### 多個標籤的邊緣

```tsx
import React from 'react';
import { getBezierPath, EdgeLabelRenderer, BaseEdge } from '@xyflow/react';

const MultiLabelEdge = ({ id, data, ...props }) => {
  const [edgePath, labelX, labelY] = getBezierPath(props);

  // 計算起點和終點的標籤位置
  const startLabelX = props.sourceX;
  const startLabelY = props.sourceY;
  const endLabelX = props.targetX;
  const endLabelY = props.targetY;

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      <EdgeLabelRenderer>
        {/* 起點標籤 */}
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${startLabelX}px,${startLabelY}px)`,
            background: '#4CAF50',
            color: 'white',
            padding: 4,
            borderRadius: 3,
            fontSize: 10,
          }}
          className="nodrag nopan"
        >
          Start
        </div>

        {/* 中間標籤 */}
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${labelX}px,${labelY}px)`,
            background: '#2196F3',
            color: 'white',
            padding: 4,
            borderRadius: 3,
            fontSize: 10,
          }}
          className="nodrag nopan"
        >
          {data.label}
        </div>

        {/* 終點標籤 */}
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${endLabelX}px,${endLabelY}px)`,
            background: '#f44336',
            color: 'white',
            padding: 4,
            borderRadius: 3,
            fontSize: 10,
          }}
          className="nodrag nopan"
        >
          End
        </div>
      </EdgeLabelRenderer>
    </>
  );
};

export default MultiLabelEdge;
```

### 重要注意事項

- **無指針事件**：`<EdgeLabelRenderer />` 默認沒有指針事件。如果要添加鼠標交互，需要設置樣式 `pointerEvents: 'all'` 並在標籤或要交互的元素上添加 `nopan` 類
- **nopan 和 nodrag 類**：
  - `nopan`：防止在元素上開始平移操作
  - `nodrag`：防止在元素上開始拖拽操作
- **性能考慮**：由於這是基於 DOM 的渲染，大量使用可能會影響性能
- **z-index**：標籤會渲染在所有邊緣之上，但在節點之下
- **絕對定位**：必須使用 `position: 'absolute'` 和 `transform` 來正確定位標籤

### 常見使用場景

1. **交互式標籤**：帶有按鈕、下拉菜單或其他交互元素的標籤
2. **複雜格式**：包含多種字體、顏色或佈局的標籤
3. **動態內容**：根據數據顯示不同內容的標籤
4. **工具提示**：懸停時顯示額外信息
5. **表單輸入**：直接在邊緣上編輯數據

---

## 相關資源

### 官方文檔鏈接

- [React Flow 官方網站](https://reactflow.dev/)
- [Getting Started Guide](https://reactflow.dev/learn)
- [API Reference](https://reactflow.dev/api-reference)
- [Examples](https://reactflow.dev/examples)
- [GitHub Repository](https://github.com/xyflow/xyflow)

### 相關組件

- [EdgeText](https://reactflow.dev/api-reference/components/edge-text) - 簡單的邊緣文本組件
- [EdgeToolbar](https://reactflow.dev/api-reference/components/edge-toolbar) - 邊緣工具欄
- [Handle](https://reactflow.dev/api-reference/components/handle) - 節點連接點
- [Panel](https://reactflow.dev/api-reference/components/panel) - 自定義面板容器

### 工具函數

- [getBezierPath()](https://reactflow.dev/api-reference/utils/get-bezier-path)
- [getStraightPath()](https://reactflow.dev/api-reference/utils/get-straight-path)
- [getSmoothStepPath()](https://reactflow.dev/api-reference/utils/get-smooth-step-path)
- [getSimpleBezierPath()](https://reactflow.dev/api-reference/utils/get-simple-bezier-path)

### 社區支持

- [Discord](https://discord.gg/RVmnytFmGW)
- [GitHub Discussions](https://github.com/xyflow/xyflow/discussions)
- [Twitter / X](https://x.com/xyflowdev)
- [Bluesky](https://bsky.app/profile/xyflow.com)

---

## 最佳實踐總結

### Background 組件

1. 使用唯一 ID 避免多背景衝突
2. 合理使用間隙和偏移創建視覺層次
3. 選擇適合您的設計的變體類型

### BaseEdge 組件

1. 使用工具函數生成路徑而不是手動創建
2. 為更好的可訪問性設置適當的 `interactionWidth`
3. 利用標籤屬性進行簡單的文本標籤

### ControlButton 組件

1. 使用有意義的圖標提高可用性
2. 提供清晰的 `aria-label` 以實現無障礙訪問
3. 保持按鈕操作簡單直接

### Controls 組件

1. 根據應用佈局選擇合適的位置
2. 僅顯示用戶需要的控件（使用 `show*` props）
3. 自定義 `fitViewOptions` 以獲得更好的用戶體驗
4. 使用 `<ControlButton />` 擴展功能而不是重新實現整個面板

### EdgeLabelRenderer 組件

1. 始終包含 `nodrag nopan` 類以防止意外交互
2. 使用 `pointerEvents: 'all'` 啟用交互
3. 正確計算和應用 transform 以實現精確定位
4. 注意性能 - 不要過度使用複雜的標籤
5. 保持標籤簡潔以避免視覺混亂

---

**文檔版本：** 1.0
**生成日期：** 2025年12月3日
**適用於：** React Flow v11+
**許可證：** MIT License

# Custom Edges Examples

## Simple Custom Edge

Creating a basic custom edge component.

```jsx
import { memo } from 'react';
import { BaseEdge, getStraightPath } from '@xyflow/react';

function CustomEdge({ id, sourceX, sourceY, targetX, targetY, style }) {
  const [edgePath] = getStraightPath({
    sourceX,
    sourceY,
    targetX,
    targetY,
  });

  return (
    <BaseEdge
      id={id}
      path={edgePath}
      style={{ ...style, stroke: '#ff0072', strokeWidth: 2 }}
    />
  );
}

export default memo(CustomEdge);
```

**Usage:**

```jsx
import CustomEdge from './CustomEdge';

const edgeTypes = {
  custom: CustomEdge,
};

const edges = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    type: 'custom',
  },
];

<ReactFlow edgeTypes={edgeTypes} edges={edges} ... />
```

---

## Edge with Label

Custom edge with an inline label.

```jsx
import { memo } from 'react';
import { BaseEdge, EdgeText, getSmoothStepPath } from '@xyflow/react';

function LabeledEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  label,
}) {
  const [edgePath, labelX, labelY] = getSmoothStepPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      <EdgeText
        x={labelX}
        y={labelY}
        label={label}
        labelStyle={{ fill: 'white', fontWeight: 700 }}
        labelShowBg
        labelBgStyle={{ fill: '#555' }}
        labelBgPadding={[4, 8]}
        labelBgBorderRadius={4}
      />
    </>
  );
}

export default memo(LabeledEdge);
```

---

## Edge with Button

Interactive edge with a button in the middle.

```jsx
import { memo, useCallback } from 'react';
import { BaseEdge, EdgeLabelRenderer, getBezierPath, useReactFlow } from '@xyflow/react';

function ButtonEdge({ id, sourceX, sourceY, targetX, targetY, sourcePosition, targetPosition }) {
  const { setEdges } = useReactFlow();
  
  const [edgePath, labelX, labelY] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  const onEdgeClick = useCallback(() => {
    setEdges((edges) => edges.filter((edge) => edge.id !== id));
  }, [id, setEdges]);

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      <EdgeLabelRenderer>
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${labelX}px,${labelY}px)`,
            pointerEvents: 'all',
          }}
        >
          <button
            onClick={onEdgeClick}
            style={{
              width: '20px',
              height: '20px',
              background: '#ff6b6b',
              border: 'none',
              borderRadius: '50%',
              color: 'white',
              fontSize: '12px',
              cursor: 'pointer',
            }}
          >
            ×
          </button>
        </div>
      </EdgeLabelRenderer>
    </>
  );
}

export default memo(ButtonEdge);
```

---

## Animated Custom Edge

Edge with custom animation.

```jsx
import { memo } from 'react';
import { BaseEdge, getBezierPath } from '@xyflow/react';

function AnimatedEdge({ id, sourceX, sourceY, targetX, targetY, sourcePosition, targetPosition }) {
  const [edgePath] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return (
    <>
      <BaseEdge
        id={id}
        path={edgePath}
        style={{ stroke: '#6865FF', strokeWidth: 2 }}
      />
      <path
        d={edgePath}
        fill="none"
        stroke="#6865FF"
        strokeWidth="2"
        strokeDasharray="5 5"
        style={{
          animation: 'dashdraw 0.5s linear infinite',
        }}
      />
      <style>{`
        @keyframes dashdraw {
          from {
            stroke-dashoffset: 10;
          }
        }
      `}</style>
    </>
  );
}

export default memo(AnimatedEdge);
```

---

## Colored Edge Based on Data

Edge with dynamic styling based on data.

```jsx
import { memo } from 'react';
import { BaseEdge, getSmoothStepPath, MarkerType } from '@xyflow/react';

function DataDrivenEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  data,
}) {
  const [edgePath] = getSmoothStepPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  // Different colors based on data
  const getColor = () => {
    if (data?.status === 'success') return '#22c55e';
    if (data?.status === 'error') return '#ef4444';
    if (data?.status === 'warning') return '#f59e0b';
    return '#6b7280';
  };

  const color = getColor();

  return (
    <BaseEdge
      id={id}
      path={edgePath}
      style={{ stroke: color, strokeWidth: 3 }}
      markerEnd={{
        type: MarkerType.ArrowClosed,
        color: color,
      }}
    />
  );
}

export default memo(DataDrivenEdge);
```

**Usage:**

```jsx
const edges = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    type: 'dataDriven',
    data: { status: 'success' },
  },
  {
    id: 'e2-3',
    source: '2',
    target: '3',
    type: 'dataDriven',
    data: { status: 'error' },
  },
];
```

---

## Edge with Custom Path

Edge using custom SVG path.

```jsx
import { memo } from 'react';

function CustomPathEdge({ id, sourceX, sourceY, targetX, targetY }) {
  // Create a custom path - in this case, a stepped path
  const path = `M ${sourceX} ${sourceY} L ${sourceX} ${(sourceY + targetY) / 2} L ${targetX} ${(sourceY + targetY) / 2} L ${targetX} ${targetY}`;

  return (
    <path
      id={id}
      d={path}
      fill="none"
      stroke="#9ca3af"
      strokeWidth={2}
      markerEnd="url(#arrowclosed)"
    />
  );
}

export default memo(CustomPathEdge);
```

---

## Edge with Multiple Markers

Edge with markers at both ends.

```jsx
import { memo } from 'react';
import { BaseEdge, getStraightPath, MarkerType } from '@xyflow/react';

function DoubleMarkerEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
}) {
  const [edgePath] = getStraightPath({
    sourceX,
    sourceY,
    targetX,
    targetY,
  });

  return (
    <BaseEdge
      id={id}
      path={edgePath}
      style={{ stroke: '#333', strokeWidth: 2 }}
      markerStart={{
        type: MarkerType.ArrowClosed,
        color: '#333',
      }}
      markerEnd={{
        type: MarkerType.ArrowClosed,
        color: '#333',
      }}
    />
  );
}

export default memo(DoubleMarkerEdge);
```

---

## Edge with Gradient

Edge with gradient color.

```jsx
import { memo } from 'react';
import { getSmoothStepPath } from '@xyflow/react';

function GradientEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
}) {
  const [edgePath] = getSmoothStepPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return (
    <>
      <defs>
        <linearGradient id={`gradient-${id}`} x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" stopColor="#6865FF" />
          <stop offset="100%" stopColor="#FF6B6B" />
        </linearGradient>
      </defs>
      <path
        id={id}
        d={edgePath}
        fill="none"
        stroke={`url(#gradient-${id})`}
        strokeWidth={3}
        markerEnd="url(#arrowclosed)"
      />
    </>
  );
}

export default memo(GradientEdge);
```

---

## Edge with Floating Label (EdgeLabelRenderer)

Edge with a floating HTML label.

```jsx
import { memo } from 'react';
import { BaseEdge, EdgeLabelRenderer, getBezierPath } from '@xyflow/react';

function FloatingLabelEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  data,
}) {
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
      <BaseEdge id={id} path={edgePath} />
      <EdgeLabelRenderer>
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${labelX}px,${labelY}px)`,
            background: '#ffffff',
            padding: '8px 12px',
            borderRadius: '4px',
            boxShadow: '0 2px 4px rgba(0,0,0,0.1)',
            border: '1px solid #e5e7eb',
            fontSize: '12px',
            fontWeight: 500,
            pointerEvents: 'all',
          }}
        >
          {data?.label || 'Edge Label'}
        </div>
      </EdgeLabelRenderer>
    </>
  );
}

export default memo(FloatingLabelEdge);
```

---

## Conditional Edge (Different Styles)

Edge that changes style based on conditions.

```jsx
import { memo } from 'react';
import { BaseEdge, getBezierPath } from '@xyflow/react';

function ConditionalEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  selected,
  data,
}) {
  const [edgePath] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  const isActive = data?.active || false;

  return (
    <BaseEdge
      id={id}
      path={edgePath}
      style={{
        stroke: selected ? '#ff0072' : isActive ? '#22c55e' : '#9ca3af',
        strokeWidth: selected ? 3 : 2,
        opacity: isActive ? 1 : 0.5,
      }}
    />
  );
}

export default memo(ConditionalEdge);
```

---

## Edge with EdgeToolbar

Edge with contextual toolbar.

```jsx
import { memo } from 'react';
import { BaseEdge, EdgeToolbar, getBezierPath, useReactFlow } from '@xyflow/react';

function ToolbarEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  selected,
}) {
  const { setEdges } = useReactFlow();
  
  const [edgePath] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  const onDelete = () => {
    setEdges((edges) => edges.filter((edge) => edge.id !== id));
  };

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      <EdgeToolbar isVisible={selected}>
        <button onClick={onDelete}>Delete</button>
        <button>Add Label</button>
      </EdgeToolbar>
    </>
  );
}

export default memo(ToolbarEdge);
```

---

## Complete Example: Multiple Custom Edge Types

```jsx
import { ReactFlow, useNodesState, useEdgesState, Controls } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

import LabeledEdge from './LabeledEdge';
import ButtonEdge from './ButtonEdge';
import AnimatedEdge from './AnimatedEdge';
import DataDrivenEdge from './DataDrivenEdge';

const edgeTypes = {
  labeled: LabeledEdge,
  button: ButtonEdge,
  animated: AnimatedEdge,
  dataDriven: DataDrivenEdge,
};

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  { id: '2', position: { x: 200, y: 0 }, data: { label: 'Node 2' } },
  { id: '3', position: { x: 400, y: 0 }, data: { label: 'Node 3' } },
  { id: '4', position: { x: 600, y: 0 }, data: { label: 'Node 4' } },
];

const initialEdges = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    type: 'labeled',
    label: 'Labeled',
  },
  {
    id: 'e2-3',
    source: '2',
    target: '3',
    type: 'button',
  },
  {
    id: 'e3-4',
    source: '3',
    target: '4',
    type: 'dataDriven',
    data: { status: 'success' },
  },
];

function CustomEdgesFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        edgeTypes={edgeTypes}
        fitView
      >
        <Controls />
      </ReactFlow>
    </div>
  );
}

export default CustomEdgesFlow;
```

---

## Key Points

1. **Use memo**: Wrap custom edges with `memo` to prevent unnecessary re-renders
2. **Path functions**: Use helper functions like `getBezierPath`, `getStraightPath`, `getSmoothStepPath`
3. **BaseEdge**: Use `BaseEdge` component for standard SVG path rendering
4. **EdgeLabelRenderer**: Use for HTML-based labels that need pointer events
5. **EdgeText**: Use for SVG-based text labels
6. **Edge props**: Access `sourceX`, `sourceY`, `targetX`, `targetY` for positioning
7. **Position props**: Use `sourcePosition` and `targetPosition` for handle positions
8. **Markers**: Add arrow markers with `markerStart` and `markerEnd`
9. **Data prop**: Pass custom data via edge's `data` property
10. **Selected state**: Access `selected` prop to show different UI when selected
11. **EdgeToolbar**: Add contextual toolbar for edge actions
12. **Interactive elements**: Use `EdgeLabelRenderer` for clickable buttons/elements

# Quick Start Guide

## Installation

### For ReactFlow v12 (Latest)
```bash
npm install @xyflow/react
```

### For ReactFlow v11 (Legacy)
```bash
npm install reactflow
```

## Basic Setup

### 1. Import Required Modules

```jsx
import { ReactFlow, useNodesState, useEdgesState, addEdge, Controls, MiniMap, Background } from '@xyflow/react';
import '@xyflow/react/dist/style.css';
```

**Important**: Always import the CSS file for default styling.

### 2. Define Initial Nodes and Edges

```jsx
const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  { id: '2', position: { x: 0, y: 100 }, data: { label: 'Node 2' } },
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2' }
];
```

### 3. Create the Flow Component

```jsx
import { useCallback } from 'react';

function Flow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  const onConnect = useCallback((params) => setEdges((eds) => addEdge(params, eds)), [setEdges]);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
      >
        <Controls />
        <MiniMap />
        <Background />
      </ReactFlow>
    </div>
  );
}

export default Flow;
```

## Core Concepts

### Nodes

A node is an object with the following structure:

```typescript
{
  id: string;              // Unique identifier
  position: { x: number; y: number };  // Position in the flow
  data: any;               // Custom data (usually contains label)
  type?: string;           // Node type (default: 'default')
  style?: CSSProperties;   // Inline styles
  className?: string;      // CSS class
  sourcePosition?: Position;  // Where edges can connect from
  targetPosition?: Position;  // Where edges can connect to
  hidden?: boolean;        // Hide the node
  selected?: boolean;      // Selection state
  dragging?: boolean;      // Dragging state
  draggable?: boolean;     // Whether node can be dragged
  selectable?: boolean;    // Whether node can be selected
  connectable?: boolean;   // Whether edges can connect
  deletable?: boolean;     // Whether node can be deleted
  dragHandle?: string;     // CSS selector for drag handle
  width?: number;          // Node width (computed)
  height?: number;         // Node height (computed)
  parentId?: string;       // Parent node ID (for nested nodes)
  zIndex?: number;         // Z-index for layering
  extent?: 'parent' | [[number, number], [number, number]];  // Movement constraints
  expandParent?: boolean;  // Expand parent when dragging
  ariaLabel?: string;      // Accessibility label
}
```

### Edges

An edge is an object with the following structure:

```typescript
{
  id: string;              // Unique identifier
  source: string;          // Source node ID
  target: string;          // Target node ID
  sourceHandle?: string;   // Specific source handle ID
  targetHandle?: string;   // Specific target handle ID
  type?: string;           // Edge type (default: 'default')
  animated?: boolean;      // Animate the edge
  style?: CSSProperties;   // Inline styles
  className?: string;      // CSS class
  label?: string | ReactNode;  // Edge label
  labelStyle?: CSSProperties;  // Label styles
  labelShowBg?: boolean;   // Show label background
  labelBgStyle?: CSSProperties;  // Label background styles
  labelBgPadding?: [number, number];  // Label padding
  labelBgBorderRadius?: number;  // Label border radius
  markerStart?: EdgeMarker;  // Start marker
  markerEnd?: EdgeMarker;    // End marker
  hidden?: boolean;        // Hide the edge
  selected?: boolean;      // Selection state
  deletable?: boolean;     // Whether edge can be deleted
  focusable?: boolean;     // Whether edge can be focused
  data?: any;              // Custom data
  zIndex?: number;         // Z-index for layering
  ariaLabel?: string;      // Accessibility label
  interactionWidth?: number;  // Hit area width
}
```

### State Management

ReactFlow supports two approaches:

#### 1. Controlled (Recommended)

```jsx
const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

<ReactFlow
  nodes={nodes}
  edges={edges}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
/>
```

#### 2. Uncontrolled

```jsx
<ReactFlow
  defaultNodes={initialNodes}
  defaultEdges={initialEdges}
/>
```

### Container Requirements

**Critical**: ReactFlow requires a parent container with defined dimensions:

```jsx
// ✅ Good - Explicit dimensions
<div style={{ width: '100%', height: '600px' }}>
  <ReactFlow ... />
</div>

// ✅ Good - Full viewport
<div style={{ width: '100vw', height: '100vh' }}>
  <ReactFlow ... />
</div>

// ❌ Bad - No height defined
<div style={{ width: '100%' }}>
  <ReactFlow ... />
</div>
```

## Common Props

### ReactFlow Component Props

```typescript
interface ReactFlowProps {
  // Core
  nodes?: Node[];
  edges?: Edge[];
  defaultNodes?: Node[];
  defaultEdges?: Edge[];
  
  // Change handlers
  onNodesChange?: (changes: NodeChange[]) => void;
  onEdgesChange?: (changes: EdgeChange[]) => void;
  onConnect?: (connection: Connection) => void;
  
  // Node/Edge types
  nodeTypes?: NodeTypes;
  edgeTypes?: EdgeTypes;
  
  // Interaction
  nodesDraggable?: boolean;
  nodesConnectable?: boolean;
  elementsSelectable?: boolean;
  zoomOnScroll?: boolean;
  panOnScroll?: boolean;
  panOnDrag?: boolean;
  
  // Viewport
  defaultViewport?: Viewport;
  fitView?: boolean;
  fitViewOptions?: FitViewOptions;
  minZoom?: number;
  maxZoom?: number;
  
  // Styling
  style?: CSSProperties;
  className?: string;
  
  // And many more...
}
```

## Next Steps

- **Custom Nodes**: See `04-examples/custom-nodes.md`
- **Custom Edges**: See `04-examples/custom-edges.md`
- **Interactive Features**: See `04-examples/interactivity.md`
- **API Reference**: See `03-api-reference/` directory
- **Best Practices**: See `05-best-practices.md`

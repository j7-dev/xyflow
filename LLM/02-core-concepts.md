# Core Concepts

## Architecture Overview

ReactFlow is built on several key concepts that work together:

1. **Nodes & Edges**: Data models representing the graph
2. **ReactFlow Component**: Renders the flow canvas
3. **State Management**: Controls node and edge state
4. **Store**: Internal state management system
5. **Viewport**: Controls zoom and pan
6. **Handles**: Connection points on nodes
7. **Event System**: User interaction handling

## Data Flow

```
User Action → Event Handler → State Update → ReactFlow Re-render → DOM Update
```

### Example Flow
```
User drags node → onNodesChange → applyNodeChanges → setNodes → Re-render
```

## Node System

### Node Structure
Nodes are the primary elements in a flow. Each node has:
- **ID**: Unique identifier
- **Position**: X, Y coordinates
- **Data**: Custom payload
- **Type**: Determines rendering
- **Handles**: Connection points

### Node Types

ReactFlow includes built-in node types:

1. **default**: Standard rectangular node
2. **input**: Node with only source handles (output only)
3. **output**: Node with only target handles (input only)

```jsx
// Using built-in types
const nodes = [
  { id: '1', type: 'input', position: { x: 0, y: 0 }, data: { label: 'Input' } },
  { id: '2', type: 'default', position: { x: 0, y: 100 }, data: { label: 'Process' } },
  { id: '3', type: 'output', position: { x: 0, y: 200 }, data: { label: 'Output' } },
];
```

### Custom Node Types

Define custom node components and register them:

```jsx
import { Handle, Position } from '@xyflow/react';

// Custom node component
function CustomNode({ data }) {
  return (
    <div style={{ padding: 10, border: '1px solid #ddd' }}>
      <Handle type="target" position={Position.Top} />
      <div>{data.label}</div>
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}

// Register custom types
const nodeTypes = {
  custom: CustomNode,
};

// Use in ReactFlow
<ReactFlow nodeTypes={nodeTypes} ... />
```

## Edge System

### Edge Structure
Edges connect nodes together. Each edge has:
- **ID**: Unique identifier
- **Source**: Source node ID
- **Target**: Target node ID
- **Type**: Determines rendering
- **Handles**: Specific connection points (optional)

### Edge Types

Built-in edge types:

1. **default** (bezier): Smooth curved edge
2. **straight**: Straight line
3. **step**: Step-wise edge (right angles)
4. **smoothstep**: Smooth step edge
5. **simplebezier**: Simple bezier curve

```jsx
const edges = [
  { id: 'e1-2', source: '1', target: '2', type: 'default' },
  { id: 'e2-3', source: '2', target: '3', type: 'straight' },
  { id: 'e3-4', source: '3', target: '4', type: 'step' },
];
```

### Edge Markers

Add arrows or other markers to edges:

```jsx
import { MarkerType } from '@xyflow/react';

const edges = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    markerEnd: {
      type: MarkerType.ArrowClosed,
      width: 20,
      height: 20,
    },
  },
];
```

### Custom Edge Types

```jsx
import { BaseEdge, getStraightPath } from '@xyflow/react';

function CustomEdge({ id, sourceX, sourceY, targetX, targetY }) {
  const [edgePath] = getStraightPath({
    sourceX,
    sourceY,
    targetX,
    targetY,
  });

  return <BaseEdge id={id} path={edgePath} />;
}

const edgeTypes = {
  custom: CustomEdge,
};

<ReactFlow edgeTypes={edgeTypes} ... />
```

## State Management

### Controlled vs Uncontrolled

#### Controlled (Full Control)
```jsx
const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

// You manage state
const addNode = () => {
  const newNode = { id: '3', position: { x: 100, y: 100 }, data: { label: 'New' } };
  setNodes((nds) => [...nds, newNode]);
};

<ReactFlow
  nodes={nodes}
  edges={edges}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
/>
```

#### Uncontrolled (ReactFlow Manages)
```jsx
// ReactFlow manages state internally
<ReactFlow
  defaultNodes={initialNodes}
  defaultEdges={initialEdges}
/>
```

### Change Events

When nodes or edges change, ReactFlow generates change objects:

```typescript
// Node changes
type NodeChange =
  | NodeDimensionChange
  | NodePositionChange
  | NodeSelectionChange
  | NodeRemoveChange
  | NodeAddChange
  | NodeReplaceChange;

// Edge changes
type EdgeChange =
  | EdgeSelectionChange
  | EdgeRemoveChange
  | EdgeAddChange
  | EdgeReplaceChange;
```

Apply changes with utility functions:

```jsx
import { applyNodeChanges, applyEdgeChanges } from '@xyflow/react';

const onNodesChange = useCallback(
  (changes) => setNodes((nds) => applyNodeChanges(changes, nds)),
  [setNodes]
);

const onEdgesChange = useCallback(
  (changes) => setEdges((eds) => applyEdgeChanges(changes, eds)),
  [setEdges]
);
```

## Connection System

### Basic Connections

```jsx
import { addEdge } from '@xyflow/react';

const onConnect = useCallback(
  (connection) => setEdges((eds) => addEdge(connection, eds)),
  [setEdges]
);

<ReactFlow onConnect={onConnect} ... />
```

### Connection Validation

```jsx
const isValidConnection = (connection) => {
  // Prevent self-connections
  if (connection.source === connection.target) return false;
  
  // Custom validation logic
  return true;
};

<ReactFlow isValidConnection={isValidConnection} ... />
```

### Connection Modes

```jsx
import { ConnectionMode } from '@xyflow/react';

// Strict: Only target handles
<ReactFlow connectionMode={ConnectionMode.Strict} ... />

// Loose: Can connect to node directly
<ReactFlow connectionMode={ConnectionMode.Loose} ... />
```

## Handles

Handles are connection points on nodes.

### Handle Types
- **source**: Output handle (where edges start)
- **target**: Input handle (where edges end)

### Handle Positions
```jsx
import { Position } from '@xyflow/react';

// Position.Top, Position.Right, Position.Bottom, Position.Left
```

### Multiple Handles

```jsx
import { Handle, Position } from '@xyflow/react';

function CustomNode({ data }) {
  return (
    <div>
      {/* Multiple inputs */}
      <Handle type="target" position={Position.Left} id="a" />
      <Handle type="target" position={Position.Left} id="b" style={{ top: '70%' }} />
      
      <div>{data.label}</div>
      
      {/* Multiple outputs */}
      <Handle type="source" position={Position.Right} id="c" />
      <Handle type="source" position={Position.Right} id="d" style={{ top: '70%' }} />
    </div>
  );
}
```

## Viewport

The viewport controls the visible area of the flow.

### Viewport Object
```typescript
type Viewport = {
  x: number;      // Pan X
  y: number;      // Pan Y
  zoom: number;   // Zoom level (0.1 to 7)
};
```

### Controlling Viewport

```jsx
// Set initial viewport
<ReactFlow defaultViewport={{ x: 0, y: 0, zoom: 1 }} ... />

// Fit view on mount
<ReactFlow fitView ... />

// Programmatically control
const { setViewport, fitView } = useReactFlow();

setViewport({ x: 0, y: 0, zoom: 1.5 });
fitView({ padding: 0.2 });
```

## Store & Hooks

ReactFlow uses an internal store for state management.

### Accessing the Store

```jsx
import { useReactFlow, useNodes, useEdges, useViewport } from '@xyflow/react';

function MyComponent() {
  const reactFlowInstance = useReactFlow();
  const nodes = useNodes();
  const edges = useEdges();
  const viewport = useViewport();
  
  // Use the data
}
```

### Store API

```jsx
import { useStoreApi } from '@xyflow/react';

const store = useStoreApi();
const currentState = store.getState();
```

## ReactFlowProvider

For accessing ReactFlow instance outside the ReactFlow component:

```jsx
import { ReactFlowProvider, useReactFlow } from '@xyflow/react';

function Toolbar() {
  const { fitView, zoomIn, zoomOut } = useReactFlow();
  
  return (
    <div>
      <button onClick={() => fitView()}>Fit View</button>
      <button onClick={() => zoomIn()}>Zoom In</button>
      <button onClick={() => zoomOut()}>Zoom Out</button>
    </div>
  );
}

function App() {
  return (
    <ReactFlowProvider>
      <Toolbar />
      <ReactFlow ... />
    </ReactFlowProvider>
  );
}
```

## Selection

### Selection State

```jsx
const onSelectionChange = ({ nodes, edges }) => {
  console.log('Selected nodes:', nodes);
  console.log('Selected edges:', edges);
};

<ReactFlow onSelectionChange={onSelectionChange} ... />
```

### Selection Hook

```jsx
import { useOnSelectionChange } from '@xyflow/react';

useOnSelectionChange({
  onChange: ({ nodes, edges }) => {
    console.log('Selected:', nodes, edges);
  },
});
```

### Multi-Selection

```jsx
// Enable box selection
<ReactFlow selectionOnDrag ... />

// Disable multi-selection
<ReactFlow multiSelectionKeyCode={null} ... />
```

## Next Steps

- **API Reference**: See `03-api-reference/` for detailed API docs
- **Examples**: See `04-examples/` for practical implementations
- **Best Practices**: See `05-best-practices.md` for patterns and tips

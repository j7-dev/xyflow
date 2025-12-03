# Utility Functions API Reference

## Node and Edge Utilities

### addEdge

Add a new edge to an array of edges, preventing duplicates.

```typescript
import { addEdge } from '@xyflow/react';

function addEdge<EdgeType = Edge>(
  edgeParams: Edge | Connection,
  edges: EdgeType[]
): EdgeType[];
```

**Usage Example:**

```jsx
import { addEdge } from '@xyflow/react';

const onConnect = useCallback(
  (params) => setEdges((eds) => addEdge(params, eds)),
  [setEdges]
);

// Or manually
const newEdge = { source: '1', target: '2' };
const updatedEdges = addEdge(newEdge, edges);
```

---

### applyNodeChanges

Apply an array of node changes to nodes array.

```typescript
import { applyNodeChanges } from '@xyflow/react';

function applyNodeChanges<NodeType = Node>(
  changes: NodeChange[],
  nodes: NodeType[]
): NodeType[];
```

**Usage Example:**

```jsx
import { applyNodeChanges } from '@xyflow/react';

const onNodesChange = useCallback(
  (changes) => setNodes((nds) => applyNodeChanges(changes, nds)),
  [setNodes]
);
```

---

### applyEdgeChanges

Apply an array of edge changes to edges array.

```typescript
import { applyEdgeChanges } from '@xyflow/react';

function applyEdgeChanges<EdgeType = Edge>(
  changes: EdgeChange[],
  edges: EdgeType[]
): EdgeType[];
```

**Usage Example:**

```jsx
import { applyEdgeChanges } from '@xyflow/react';

const onEdgesChange = useCallback(
  (changes) => setEdges((eds) => applyEdgeChanges(changes, eds)),
  [setEdges]
);
```

---

### isNode

Type guard to check if an element is a node.

```typescript
import { isNode } from '@xyflow/react';

function isNode<NodeType = Node>(
  element: Node | Edge | undefined
): element is NodeType;
```

**Usage Example:**

```jsx
import { isNode } from '@xyflow/react';

const elements = [...nodes, ...edges];

elements.forEach((element) => {
  if (isNode(element)) {
    console.log('Node:', element.id);
  } else {
    console.log('Edge:', element.id);
  }
});
```

---

### isEdge

Type guard to check if an element is an edge.

```typescript
import { isEdge } from '@xyflow/react';

function isEdge<EdgeType = Edge>(
  element: Node | Edge | undefined
): element is EdgeType;
```

**Usage Example:**

```jsx
import { isEdge } from '@xyflow/react';

const elements = [...nodes, ...edges];

const onlyEdges = elements.filter(isEdge);
```

---

## Graph Utilities

### getConnectedEdges

Get all edges connected to a set of nodes.

```typescript
import { getConnectedEdges } from '@xyflow/react';

function getConnectedEdges<NodeType = Node, EdgeType = Edge>(
  nodes: NodeType[],
  edges: EdgeType[]
): EdgeType[];
```

**Usage Example:**

```jsx
import { getConnectedEdges } from '@xyflow/react';

const selectedNodes = nodes.filter((node) => node.selected);
const connectedEdges = getConnectedEdges(selectedNodes, edges);

console.log('Edges connected to selected nodes:', connectedEdges);
```

---

### getIncomers

Get all nodes that have edges pointing to the given node.

```typescript
import { getIncomers } from '@xyflow/react';

function getIncomers<NodeType = Node, EdgeType = Edge>(
  node: NodeType,
  nodes: NodeType[],
  edges: EdgeType[]
): NodeType[];
```

**Usage Example:**

```jsx
import { getIncomers } from '@xyflow/react';

const targetNode = nodes.find((n) => n.id === '3');
const incomingNodes = getIncomers(targetNode, nodes, edges);

console.log('Nodes pointing to this node:', incomingNodes);
```

---

### getOutgoers

Get all nodes that the given node has edges pointing to.

```typescript
import { getOutgoers } from '@xyflow/react';

function getOutgoers<NodeType = Node, EdgeType = Edge>(
  node: NodeType,
  nodes: NodeType[],
  edges: EdgeType[]
): NodeType[];
```

**Usage Example:**

```jsx
import { getOutgoers } from '@xyflow/react';

const sourceNode = nodes.find((n) => n.id === '1');
const outgoingNodes = getOutgoers(sourceNode, nodes, edges);

console.log('Nodes this node points to:', outgoingNodes);
```

---

### getNodesBounds

Calculate the bounding box of a set of nodes.

```typescript
import { getNodesBounds } from '@xyflow/react';

function getNodesBounds<NodeType = Node>(nodes: NodeType[]): Rect;

type Rect = {
  x: number;
  y: number;
  width: number;
  height: number;
};
```

**Usage Example:**

```jsx
import { getNodesBounds } from '@xyflow/react';

const selectedNodes = nodes.filter((node) => node.selected);
const bounds = getNodesBounds(selectedNodes);

console.log('Bounding box:', bounds);
// { x: 0, y: 0, width: 400, height: 300 }
```

---

### reconnectEdge

Update an edge's source or target when reconnecting.

```typescript
import { reconnectEdge } from '@xyflow/react';

function reconnectEdge<EdgeType = Edge>(
  oldEdge: EdgeType,
  newConnection: Connection,
  edges: EdgeType[]
): EdgeType[];
```

**Usage Example:**

```jsx
import { reconnectEdge } from '@xyflow/react';

const onReconnect = useCallback(
  (oldEdge, newConnection) => {
    setEdges((eds) => reconnectEdge(oldEdge, newConnection, eds));
  },
  [setEdges]
);

<ReactFlow onReconnect={onReconnect} edgesReconnectable />;
```

---

## Edge Path Utilities

### getBezierPath

Calculate the path for a bezier curve edge.

```typescript
import { getBezierPath } from '@xyflow/react';

type GetBezierPathParams = {
  sourceX: number;
  sourceY: number;
  sourcePosition?: Position;
  targetX: number;
  targetY: number;
  targetPosition?: Position;
  curvature?: number;
};

function getBezierPath(params: GetBezierPathParams): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
];
```

**Usage Example:**

```jsx
import { getBezierPath, BaseEdge } from '@xyflow/react';

function CustomEdge({ sourceX, sourceY, targetX, targetY, sourcePosition, targetPosition }) {
  const [edgePath, labelX, labelY] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return <BaseEdge path={edgePath} />;
}
```

---

### getStraightPath

Calculate the path for a straight edge.

```typescript
import { getStraightPath } from '@xyflow/react';

type GetStraightPathParams = {
  sourceX: number;
  sourceY: number;
  targetX: number;
  targetY: number;
};

function getStraightPath(params: GetStraightPathParams): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
];
```

**Usage Example:**

```jsx
import { getStraightPath, BaseEdge } from '@xyflow/react';

function StraightCustomEdge({ sourceX, sourceY, targetX, targetY }) {
  const [edgePath, labelX, labelY] = getStraightPath({
    sourceX,
    sourceY,
    targetX,
    targetY,
  });

  return <BaseEdge path={edgePath} />;
}
```

---

### getSmoothStepPath

Calculate the path for a smooth step edge.

```typescript
import { getSmoothStepPath } from '@xyflow/react';

type GetSmoothStepPathParams = {
  sourceX: number;
  sourceY: number;
  sourcePosition?: Position;
  targetX: number;
  targetY: number;
  targetPosition?: Position;
  borderRadius?: number;
  centerX?: number;
  centerY?: number;
  offset?: number;
};

function getSmoothStepPath(params: GetSmoothStepPathParams): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
];
```

**Usage Example:**

```jsx
import { getSmoothStepPath, BaseEdge } from '@xyflow/react';

function SmoothStepCustomEdge({ sourceX, sourceY, targetX, targetY, sourcePosition, targetPosition }) {
  const [edgePath, labelX, labelY] = getSmoothStepPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
    borderRadius: 10,
  });

  return <BaseEdge path={edgePath} />;
}
```

---

### getSimpleBezierPath

Calculate the path for a simple bezier curve.

```typescript
import { getSimpleBezierPath } from '@xyflow/react';

type GetSimpleBezierPathParams = {
  sourceX: number;
  sourceY: number;
  sourcePosition?: Position;
  targetX: number;
  targetY: number;
  targetPosition?: Position;
};

function getSimpleBezierPath(params: GetSimpleBezierPathParams): [
  path: string,
  labelX: number,
  labelY: number,
  offsetX: number,
  offsetY: number
];
```

**Usage Example:**

```jsx
import { getSimpleBezierPath, BaseEdge } from '@xyflow/react';

function SimpleBezierCustomEdge({ sourceX, sourceY, targetX, targetY, sourcePosition, targetPosition }) {
  const [edgePath] = getSimpleBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return <BaseEdge path={edgePath} />;
}
```

---

### getBezierEdgeCenter

Get the center point of a bezier edge.

```typescript
import { getBezierEdgeCenter } from '@xyflow/react';

function getBezierEdgeCenter(params: GetBezierPathParams): [
  centerX: number,
  centerY: number,
  offsetX: number,
  offsetY: number
];
```

**Usage Example:**

```jsx
import { getBezierEdgeCenter } from '@xyflow/react';

const [centerX, centerY] = getBezierEdgeCenter({
  sourceX: 0,
  sourceY: 0,
  targetX: 100,
  targetY: 100,
});
```

---

### getEdgeCenter

Get the center point of any edge.

```typescript
import { getEdgeCenter } from '@xyflow/react';

type GetEdgeCenterParams = {
  sourceX: number;
  sourceY: number;
  targetX: number;
  targetY: number;
};

function getEdgeCenter(params: GetEdgeCenterParams): [
  centerX: number,
  centerY: number,
  offsetX: number,
  offsetY: number
];
```

**Usage Example:**

```jsx
import { getEdgeCenter } from '@xyflow/react';

const [centerX, centerY] = getEdgeCenter({
  sourceX: 0,
  sourceY: 0,
  targetX: 100,
  targetY: 100,
});
```

---

## Viewport Utilities

### getViewportForBounds

Calculate viewport settings to fit specific bounds.

```typescript
import { getViewportForBounds } from '@xyflow/react';

function getViewportForBounds(
  bounds: Rect,
  width: number,
  height: number,
  minZoom: number,
  maxZoom: number,
  padding: number
): Viewport;
```

**Usage Example:**

```jsx
import { getViewportForBounds, getNodesBounds } from '@xyflow/react';

const bounds = getNodesBounds(nodes);
const viewport = getViewportForBounds(
  bounds,
  1000,  // viewport width
  800,   // viewport height
  0.5,   // minZoom
  2,     // maxZoom
  0.1    // padding
);

console.log('Calculated viewport:', viewport);
// { x: 0, y: 0, zoom: 1.2 }
```

---

## Utility Combinations

### Complete Example: Node Deletion with Connected Edges

```jsx
import { getConnectedEdges } from '@xyflow/react';

function deleteNodeAndEdges(nodeId: string) {
  setNodes((nds) => {
    const nodeToDelete = nds.find((n) => n.id === nodeId);
    if (!nodeToDelete) return nds;
    
    // Get connected edges
    const connectedEdges = getConnectedEdges([nodeToDelete], edges);
    
    // Remove connected edges
    setEdges((eds) => eds.filter(
      (edge) => !connectedEdges.find((ce) => ce.id === edge.id)
    ));
    
    // Remove node
    return nds.filter((n) => n.id !== nodeId);
  });
}
```

### Complete Example: Graph Navigation

```jsx
import { getIncomers, getOutgoers } from '@xyflow/react';

function findNodePath(startNodeId: string, endNodeId: string) {
  const visited = new Set();
  const queue = [startNodeId];
  const path = [];
  
  while (queue.length > 0) {
    const currentId = queue.shift();
    if (visited.has(currentId)) continue;
    
    visited.add(currentId);
    path.push(currentId);
    
    if (currentId === endNodeId) {
      return path;
    }
    
    const currentNode = nodes.find((n) => n.id === currentId);
    const outgoers = getOutgoers(currentNode, nodes, edges);
    
    outgoers.forEach((node) => {
      if (!visited.has(node.id)) {
        queue.push(node.id);
      }
    });
  }
  
  return null; // No path found
}
```

### Complete Example: Custom Edge with Path Calculation

```jsx
import { BaseEdge, EdgeText, getSmoothStepPath } from '@xyflow/react';

function CustomEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  label,
  data,
}) {
  const [edgePath, labelX, labelY] = getSmoothStepPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
    borderRadius: 20,
  });

  return (
    <>
      <BaseEdge
        id={id}
        path={edgePath}
        style={{ stroke: data?.color || '#b1b1b7', strokeWidth: 2 }}
      />
      <EdgeText
        x={labelX}
        y={labelY}
        label={label}
        labelStyle={{ fill: '#fff', fontSize: 12 }}
        labelShowBg
        labelBgStyle={{ fill: '#333' }}
        labelBgPadding={[4, 8]}
        labelBgBorderRadius={4}
      />
    </>
  );
}
```

---

## Utility Best Practices

1. **Use Type Guards**: Always use `isNode` and `isEdge` when working with mixed arrays
2. **Batch Updates**: Apply multiple changes at once using `applyNodeChanges` and `applyEdgeChanges`
3. **Graph Navigation**: Use `getIncomers` and `getOutgoers` for traversing the graph
4. **Bounds Calculation**: Use `getNodesBounds` for viewport calculations
5. **Edge Reconnection**: Use `reconnectEdge` with `edgesReconnectable` prop
6. **Path Calculation**: Choose the appropriate path function based on edge type
7. **Viewport Management**: Use `getViewportForBounds` for precise viewport control

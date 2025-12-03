# Hooks API Reference

## Core Hooks

### useReactFlow

Access the ReactFlow instance and its methods.

```typescript
import { useReactFlow } from '@xyflow/react';

interface ReactFlowInstance<NodeType = Node, EdgeType = Edge> {
  // Getters
  getNode: (id: string) => NodeType | undefined;
  getNodes: () => NodeType[];
  getEdge: (id: string) => EdgeType | undefined;
  getEdges: () => EdgeType[];
  getIntersectingNodes: (node: NodeType | { id: string } | Rect, partially?: boolean, nodes?: NodeType[]) => NodeType[];
  isNodeIntersecting: (node: NodeType | { id: string } | Rect, area: Rect, partially?: boolean) => boolean;
  
  // Setters
  setNodes: (nodes: NodeType[] | ((nodes: NodeType[]) => NodeType[])) => void;
  setEdges: (edges: EdgeType[] | ((edges: EdgeType[]) => EdgeType[])) => void;
  addNodes: (nodes: NodeType | NodeType[]) => void;
  addEdges: (edges: EdgeType | EdgeType[]) => void;
  deleteElements: (params: { nodes?: { id: string }[]; edges?: { id: string }[] }) => Promise<void>;
  
  // Viewport
  getViewport: () => Viewport;
  setViewport: (viewport: Viewport, options?: { duration?: number }) => Promise<boolean>;
  fitView: (options?: FitViewOptions) => Promise<boolean>;
  zoomIn: (options?: { duration?: number }) => Promise<boolean>;
  zoomOut: (options?: { duration?: number }) => Promise<boolean>;
  setCenter: (x: number, y: number, options?: { duration?: number; zoom?: number }) => Promise<boolean>;
  fitBounds: (bounds: Rect, options?: FitBoundsOptions) => Promise<boolean>;
  
  // Coordinate conversion
  screenToFlowPosition: (position: XYPosition) => XYPosition;
  flowToScreenPosition: (position: XYPosition) => XYPosition;
  
  // Utils
  toObject: () => ReactFlowJsonObject;
  updateNode: (id: string, nodeUpdate: Partial<NodeType> | ((node: NodeType) => Partial<NodeType>), options?: { replace?: boolean }) => void;
  updateNodeData: (id: string, dataUpdate: Partial<NodeType['data']> | ((node: NodeType) => Partial<NodeType['data']>), options?: { replace?: boolean }) => void;
  updateEdge: (id: string, edgeUpdate: Partial<EdgeType> | ((edge: EdgeType) => Partial<EdgeType>), options?: { replace?: boolean }) => void;
  updateEdgeData: (id: string, dataUpdate: Partial<EdgeType['data']> | ((edge: EdgeType) => Partial<EdgeType['data']>), options?: { replace?: boolean }) => void;
}
```

**Usage Example:**

```jsx
import { useReactFlow } from '@xyflow/react';

function MyComponent() {
  const reactFlowInstance = useReactFlow();
  
  const handleFitView = () => {
    reactFlowInstance.fitView({ padding: 0.2, duration: 800 });
  };
  
  const handleAddNode = () => {
    const newNode = {
      id: `node-${Date.now()}`,
      position: { x: Math.random() * 400, y: Math.random() * 400 },
      data: { label: 'New Node' },
    };
    reactFlowInstance.addNodes(newNode);
  };
  
  const handleGetNodes = () => {
    const nodes = reactFlowInstance.getNodes();
    console.log('Current nodes:', nodes);
  };
  
  return (
    <div>
      <button onClick={handleFitView}>Fit View</button>
      <button onClick={handleAddNode}>Add Node</button>
      <button onClick={handleGetNodes}>Log Nodes</button>
    </div>
  );
}
```

---

### useNodesState

Hook for managing node state with built-in change handlers.

```typescript
import { useNodesState } from '@xyflow/react';

function useNodesState<NodeType = Node>(
  initialNodes: NodeType[]
): [
  nodes: NodeType[],
  setNodes: Dispatch<SetStateAction<NodeType[]>>,
  onNodesChange: (changes: NodeChange[]) => void
];
```

**Usage Example:**

```jsx
import { useNodesState } from '@xyflow/react';

function Flow() {
  const initialNodes = [
    { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  ];
  
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  
  // Add a node
  const addNode = () => {
    const newNode = {
      id: `${nodes.length + 1}`,
      position: { x: Math.random() * 400, y: Math.random() * 400 },
      data: { label: `Node ${nodes.length + 1}` },
    };
    setNodes((nds) => [...nds, newNode]);
  };
  
  return (
    <ReactFlow 
      nodes={nodes} 
      onNodesChange={onNodesChange}
    />
  );
}
```

---

### useEdgesState

Hook for managing edge state with built-in change handlers.

```typescript
import { useEdgesState } from '@xyflow/react';

function useEdgesState<EdgeType = Edge>(
  initialEdges: EdgeType[]
): [
  edges: EdgeType[],
  setEdges: Dispatch<SetStateAction<EdgeType[]>>,
  onEdgesChange: (changes: EdgeChange[]) => void
];
```

**Usage Example:**

```jsx
import { useEdgesState, addEdge } from '@xyflow/react';

function Flow() {
  const initialEdges = [
    { id: 'e1-2', source: '1', target: '2' },
  ];
  
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  
  const onConnect = useCallback(
    (connection) => setEdges((eds) => addEdge(connection, eds)),
    [setEdges]
  );
  
  return (
    <ReactFlow 
      edges={edges} 
      onEdgesChange={onEdgesChange}
      onConnect={onConnect}
    />
  );
}
```

---

### useNodes

Access current nodes (read-only).

```typescript
import { useNodes } from '@xyflow/react';

function useNodes<NodeType = Node>(): NodeType[];
```

**Usage Example:**

```jsx
import { useNodes } from '@xyflow/react';

function NodeCounter() {
  const nodes = useNodes();
  
  return <div>Total nodes: {nodes.length}</div>;
}
```

---

### useEdges

Access current edges (read-only).

```typescript
import { useEdges } from '@xyflow/react';

function useEdges<EdgeType = Edge>(): EdgeType[];
```

**Usage Example:**

```jsx
import { useEdges } from '@xyflow/react';

function EdgeCounter() {
  const edges = useEdges();
  
  return <div>Total edges: {edges.length}</div>;
}
```

---

### useViewport

Access current viewport state.

```typescript
import { useViewport } from '@xyflow/react';

function useViewport(): Viewport;

type Viewport = {
  x: number;
  y: number;
  zoom: number;
};
```

**Usage Example:**

```jsx
import { useViewport } from '@xyflow/react';

function ViewportInfo() {
  const viewport = useViewport();
  
  return (
    <div>
      <div>X: {viewport.x.toFixed(2)}</div>
      <div>Y: {viewport.y.toFixed(2)}</div>
      <div>Zoom: {viewport.zoom.toFixed(2)}</div>
    </div>
  );
}
```

---

### useNodesData

Access data from multiple nodes.

```typescript
import { useNodesData } from '@xyflow/react';

function useNodesData<NodeType = Node>(
  nodeIds: string | string[]
): NodeType['data'] | NodeType['data'][] | null;
```

**Usage Example:**

```jsx
import { useNodesData } from '@xyflow/react';

function NodeDataDisplay({ nodeId }) {
  const data = useNodesData(nodeId);
  
  if (!data) return null;
  
  return <div>{data.label}</div>;
}

// Multiple nodes
function MultiNodeData({ nodeIds }) {
  const dataArray = useNodesData(nodeIds);
  
  return (
    <div>
      {dataArray?.map((data, i) => (
        <div key={i}>{data?.label}</div>
      ))}
    </div>
  );
}
```

---

### useNodeId

Access the ID of the current node (only inside custom node components).

```typescript
import { useNodeId } from '@xyflow/react';

function useNodeId(): string | null;
```

**Usage Example:**

```jsx
import { useNodeId, useReactFlow } from '@xyflow/react';

function CustomNode({ data }) {
  const nodeId = useNodeId();
  const { deleteElements } = useReactFlow();
  
  const handleDelete = () => {
    if (nodeId) {
      deleteElements({ nodes: [{ id: nodeId }] });
    }
  };
  
  return (
    <div>
      <div>{data.label}</div>
      <button onClick={handleDelete}>Delete</button>
    </div>
  );
}
```

---

### useHandleConnections

Get connections for a specific handle.

```typescript
import { useHandleConnections } from '@xyflow/react';

function useHandleConnections(params: {
  type: 'source' | 'target';
  id?: string;
  nodeId?: string;
}): HandleConnection[];

type HandleConnection = {
  source: string;
  target: string;
  sourceHandle: string | null;
  targetHandle: string | null;
};
```

**Usage Example:**

```jsx
import { useHandleConnections } from '@xyflow/react';

function CustomNode({ id, data }) {
  const connections = useHandleConnections({
    type: 'target',
    id: 'input-handle',
  });
  
  return (
    <div>
      <Handle type="target" position={Position.Top} id="input-handle" />
      <div>{data.label}</div>
      <div>Connected: {connections.length}</div>
    </div>
  );
}
```

---

### useNodeConnections

Get all connections for a node.

```typescript
import { useNodeConnections } from '@xyflow/react';

function useNodeConnections(nodeId?: string): NodeConnection[];

type NodeConnection = {
  source: string;
  target: string;
  sourceHandle: string | null;
  targetHandle: string | null;
};
```

**Usage Example:**

```jsx
import { useNodeConnections } from '@xyflow/react';

function CustomNode({ data }) {
  const connections = useNodeConnections();
  
  return (
    <div>
      <div>{data.label}</div>
      <div>Total connections: {connections.length}</div>
    </div>
  );
}
```

---

### useConnection

Access the current connection state (during connection drawing).

```typescript
import { useConnection } from '@xyflow/react';

function useConnection(): ConnectionState;

type ConnectionState = {
  startHandle: { nodeId: string; type: 'source' | 'target'; handleId: string | null } | null;
  endHandle: { nodeId: string; type: 'source' | 'target'; handleId: string | null } | null;
  status: 'valid' | 'invalid' | null;
  inProgress: boolean;
};
```

**Usage Example:**

```jsx
import { useConnection } from '@xyflow/react';

function ConnectionIndicator() {
  const connection = useConnection();
  
  if (!connection.inProgress) return null;
  
  return (
    <div>
      Connecting... Status: {connection.status}
    </div>
  );
}
```

---

### useNodesInitialized

Hook that triggers when all nodes have been measured and initialized.

```typescript
import { useNodesInitialized } from '@xyflow/react';

function useNodesInitialized(options?: {
  includeHiddenNodes?: boolean;
}): boolean;
```

**Usage Example:**

```jsx
import { useNodesInitialized, useReactFlow } from '@xyflow/react';
import { useEffect } from 'react';

function FitViewOnInit() {
  const nodesInitialized = useNodesInitialized();
  const { fitView } = useReactFlow();
  
  useEffect(() => {
    if (nodesInitialized) {
      fitView();
    }
  }, [nodesInitialized, fitView]);
  
  return null;
}
```

---

### useKeyPress

Detect when specific keys are pressed.

```typescript
import { useKeyPress } from '@xyflow/react';

function useKeyPress(
  keyCode: KeyCode,
  options?: { target?: Window | Document | HTMLElement }
): boolean;

type KeyCode = string | string[] | null;
```

**Usage Example:**

```jsx
import { useKeyPress, useReactFlow } from '@xyflow/react';

function KeyboardShortcuts() {
  const { fitView, zoomIn, zoomOut } = useReactFlow();
  const deletePressed = useKeyPress('Delete');
  const spacePressed = useKeyPress(' ');
  const plusPressed = useKeyPress('+');
  const minusPressed = useKeyPress('-');
  
  useEffect(() => {
    if (spacePressed) fitView();
    if (plusPressed) zoomIn();
    if (minusPressed) zoomOut();
  }, [spacePressed, plusPressed, minusPressed]);
  
  return null;
}
```

---

### useOnViewportChange

Listen to viewport changes.

```typescript
import { useOnViewportChange } from '@xyflow/react';

function useOnViewportChange(options: {
  onChange?: (viewport: Viewport) => void;
  onStart?: (viewport: Viewport) => void;
  onEnd?: (viewport: Viewport) => void;
}): void;
```

**Usage Example:**

```jsx
import { useOnViewportChange } from '@xyflow/react';

function ViewportLogger() {
  useOnViewportChange({
    onChange: (viewport) => {
      console.log('Viewport changed:', viewport);
    },
    onStart: (viewport) => {
      console.log('Viewport change started:', viewport);
    },
    onEnd: (viewport) => {
      console.log('Viewport change ended:', viewport);
    },
  });
  
  return null;
}
```

---

### useOnSelectionChange

Listen to selection changes.

```typescript
import { useOnSelectionChange } from '@xyflow/react';

function useOnSelectionChange(options: {
  onChange?: (params: { nodes: Node[]; edges: Edge[] }) => void;
}): void;
```

**Usage Example:**

```jsx
import { useOnSelectionChange } from '@xyflow/react';

function SelectionLogger() {
  useOnSelectionChange({
    onChange: ({ nodes, edges }) => {
      console.log('Selected nodes:', nodes);
      console.log('Selected edges:', edges);
    },
  });
  
  return null;
}
```

---

### useUpdateNodeInternals

Trigger recalculation of node internals (handles, dimensions).

```typescript
import { useUpdateNodeInternals } from '@xyflow/react';

function useUpdateNodeInternals(): (nodeId: string | string[]) => void;
```

**Usage Example:**

```jsx
import { useUpdateNodeInternals } from '@xyflow/react';

function CustomNode({ id, data }) {
  const updateNodeInternals = useUpdateNodeInternals();
  const [showHandle, setShowHandle] = useState(false);
  
  const toggleHandle = () => {
    setShowHandle(!showHandle);
    // Update internals after handle visibility changes
    setTimeout(() => updateNodeInternals(id), 0);
  };
  
  return (
    <div>
      <div>{data.label}</div>
      <button onClick={toggleHandle}>Toggle Handle</button>
      {showHandle && <Handle type="source" position={Position.Bottom} />}
    </div>
  );
}
```

---

### useInternalNode

Access the internal node object (includes computed properties).

```typescript
import { useInternalNode } from '@xyflow/react';

function useInternalNode<NodeType = Node>(nodeId: string): InternalNode<NodeType> | undefined;

type InternalNode<NodeType = Node> = NodeType & {
  internals: {
    positionAbsolute: XYPosition;
    z: number;
    handleBounds?: NodeHandleBounds;
  };
  width?: number;
  height?: number;
};
```

**Usage Example:**

```jsx
import { useInternalNode } from '@xyflow/react';

function NodeInfo({ nodeId }) {
  const node = useInternalNode(nodeId);
  
  if (!node) return null;
  
  return (
    <div>
      <div>Width: {node.width}</div>
      <div>Height: {node.height}</div>
      <div>Absolute Position: {node.internals.positionAbsolute.x}, {node.internals.positionAbsolute.y}</div>
    </div>
  );
}
```

---

### useStore

Direct access to the internal store with selector.

```typescript
import { useStore } from '@xyflow/react';

function useStore<T>(
  selector: (state: ReactFlowState) => T,
  equalityFn?: (a: T, b: T) => boolean
): T;
```

**Usage Example:**

```jsx
import { useStore } from '@xyflow/react';

function CustomComponent() {
  // Select specific state
  const nodeCount = useStore((state) => state.nodes.length);
  const edgeCount = useStore((state) => state.edges.length);
  const zoom = useStore((state) => state.transform[2]);
  
  return (
    <div>
      <div>Nodes: {nodeCount}</div>
      <div>Edges: {edgeCount}</div>
      <div>Zoom: {zoom.toFixed(2)}</div>
    </div>
  );
}
```

---

### useStoreApi

Access the store API for advanced use cases.

```typescript
import { useStoreApi } from '@xyflow/react';

interface StoreApi {
  getState: () => ReactFlowState;
  setState: (state: Partial<ReactFlowState>) => void;
  subscribe: (listener: (state: ReactFlowState) => void) => () => void;
}

function useStoreApi(): StoreApi;
```

**Usage Example:**

```jsx
import { useStoreApi } from '@xyflow/react';

function AdvancedComponent() {
  const store = useStoreApi();
  
  const logState = () => {
    const state = store.getState();
    console.log('Current state:', state);
  };
  
  useEffect(() => {
    // Subscribe to store changes
    const unsubscribe = store.subscribe((state) => {
      console.log('State changed:', state);
    });
    
    return unsubscribe;
  }, [store]);
  
  return <button onClick={logState}>Log State</button>;
}
```

---

## Hook Usage Notes

1. **Context Requirement**: Most hooks require being inside a `ReactFlowProvider` or `ReactFlow` component tree.

2. **Custom Node Hooks**: Hooks like `useNodeId`, `useHandleConnections`, and `useNodeConnections` are designed to be used inside custom node components.

3. **Performance**: Use selectors with `useStore` to avoid unnecessary re-renders by selecting only the data you need.

4. **Combining Hooks**: You can combine multiple hooks to create complex behaviors:

```jsx
function AdvancedNode({ data }) {
  const nodeId = useNodeId();
  const connections = useNodeConnections();
  const nodesData = useNodesData(connections.map(c => c.source));
  const { updateNodeData } = useReactFlow();
  
  // Complex logic using multiple hooks
  useEffect(() => {
    // Calculate something based on connected nodes
    const sum = nodesData.reduce((acc, data) => acc + (data?.value || 0), 0);
    updateNodeData(nodeId, { calculatedValue: sum });
  }, [nodesData, nodeId, updateNodeData]);
  
  return <div>{data.label}</div>;
}
```

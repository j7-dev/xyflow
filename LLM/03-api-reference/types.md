# Types API Reference

## Core Types

### Node

```typescript
type Node<T = any> = {
  id: string;
  position: XYPosition;
  data: T;
  type?: string;
  style?: CSSProperties;
  className?: string;
  sourcePosition?: Position;
  targetPosition?: Position;
  hidden?: boolean;
  selected?: boolean;
  dragging?: boolean;
  draggable?: boolean;
  selectable?: boolean;
  connectable?: boolean;
  deletable?: boolean;
  dragHandle?: string;
  width?: number;
  height?: number;
  parentId?: string;
  zIndex?: number;
  extent?: 'parent' | CoordinateExtent;
  expandParent?: boolean;
  ariaLabel?: string;
  focusable?: boolean;
  resizing?: boolean;
};
```

### Edge

```typescript
type Edge<T = any> = {
  id: string;
  source: string;
  target: string;
  sourceHandle?: string | null;
  targetHandle?: string | null;
  type?: string;
  animated?: boolean;
  style?: CSSProperties;
  className?: string;
  label?: string | ReactNode;
  labelStyle?: CSSProperties;
  labelShowBg?: boolean;
  labelBgStyle?: CSSProperties;
  labelBgPadding?: [number, number];
  labelBgBorderRadius?: number;
  markerStart?: EdgeMarker | string;
  markerEnd?: EdgeMarker | string;
  hidden?: boolean;
  selected?: boolean;
  deletable?: boolean;
  focusable?: boolean;
  data?: T;
  zIndex?: number;
  ariaLabel?: string;
  interactionWidth?: number;
};
```

### Connection

```typescript
type Connection = {
  source: string;
  target: string;
  sourceHandle?: string | null;
  targetHandle?: string | null;
};
```

### XYPosition

```typescript
type XYPosition = {
  x: number;
  y: number;
};
```

### Viewport

```typescript
type Viewport = {
  x: number;
  y: number;
  zoom: number;
};
```

### Dimensions

```typescript
type Dimensions = {
  width: number;
  height: number;
};
```

### Rect

```typescript
type Rect = {
  x: number;
  y: number;
  width: number;
  height: number;
};
```

### CoordinateExtent

```typescript
type CoordinateExtent = [[number, number], [number, number]];
// Example: [[0, 0], [1000, 1000]] restricts movement to this box
```

---

## Enums

### Position

```typescript
enum Position {
  Top = 'top',
  Right = 'right',
  Bottom = 'bottom',
  Left = 'left',
}
```

### MarkerType

```typescript
enum MarkerType {
  Arrow = 'arrow',
  ArrowClosed = 'arrowclosed',
}
```

### ConnectionMode

```typescript
enum ConnectionMode {
  Strict = 'strict',  // Only connect to handles
  Loose = 'loose',    // Can connect to nodes directly
}
```

### ConnectionLineType

```typescript
enum ConnectionLineType {
  Bezier = 'default',
  Straight = 'straight',
  Step = 'step',
  SmoothStep = 'smoothstep',
  SimpleBezier = 'simplebezier',
}
```

### PanOnScrollMode

```typescript
enum PanOnScrollMode {
  Free = 'free',
  Vertical = 'vertical',
  Horizontal = 'horizontal',
}
```

### SelectionMode

```typescript
enum SelectionMode {
  Partial = 'partial',  // Select nodes partially in selection box
  Full = 'full',        // Only select fully contained nodes
}
```

### BackgroundVariant

```typescript
enum BackgroundVariant {
  Lines = 'lines',
  Dots = 'dots',
  Cross = 'cross',
}
```

### ColorMode

```typescript
enum ColorMode {
  Light = 'light',
  Dark = 'dark',
  System = 'system',
}
```

---

## Node & Edge Changes

### NodeChange

```typescript
type NodeChange =
  | NodeDimensionChange
  | NodePositionChange
  | NodeSelectionChange
  | NodeRemoveChange
  | NodeAddChange
  | NodeReplaceChange;

type NodeDimensionChange = {
  id: string;
  type: 'dimensions';
  dimensions?: Dimensions;
  resizing?: boolean;
};

type NodePositionChange = {
  id: string;
  type: 'position';
  position?: XYPosition;
  dragging?: boolean;
};

type NodeSelectionChange = {
  id: string;
  type: 'select';
  selected: boolean;
};

type NodeRemoveChange = {
  id: string;
  type: 'remove';
};

type NodeAddChange<NodeType = Node> = {
  item: NodeType;
  type: 'add';
};

type NodeReplaceChange<NodeType = Node> = {
  id: string;
  item: NodeType;
  type: 'replace';
};
```

### EdgeChange

```typescript
type EdgeChange =
  | EdgeSelectionChange
  | EdgeRemoveChange
  | EdgeAddChange
  | EdgeReplaceChange;

type EdgeSelectionChange = {
  id: string;
  type: 'select';
  selected: boolean;
};

type EdgeRemoveChange = {
  id: string;
  type: 'remove';
};

type EdgeAddChange<EdgeType = Edge> = {
  item: EdgeType;
  type: 'add';
};

type EdgeReplaceChange<EdgeType = Edge> = {
  id: string;
  item: EdgeType;
  type: 'replace';
};
```

---

## Component Props

### NodeProps

```typescript
type NodeProps<T = any> = {
  id: string;
  data: T;
  type: string;
  selected: boolean;
  isConnectable: boolean;
  positionAbsoluteX: number;
  positionAbsoluteY: number;
  dragging: boolean;
  zIndex: number;
  sourcePosition?: Position;
  targetPosition?: Position;
  dragHandle?: string;
};
```

### EdgeProps

```typescript
type EdgeProps<T = any> = {
  id: string;
  source: string;
  target: string;
  sourceX: number;
  sourceY: number;
  targetX: number;
  targetY: number;
  sourcePosition: Position;
  targetPosition: Position;
  data?: T;
  selected: boolean;
  style?: CSSProperties;
  markerStart?: string;
  markerEnd?: string;
  label?: string | ReactNode;
  labelStyle?: CSSProperties;
  labelShowBg?: boolean;
  labelBgStyle?: CSSProperties;
  labelBgPadding?: [number, number];
  labelBgBorderRadius?: number;
  sourceHandleId?: string | null;
  targetHandleId?: string | null;
  interactionWidth?: number;
};
```

### HandleProps

```typescript
type HandleProps = {
  type: 'source' | 'target';
  position: Position;
  id?: string;
  isConnectable?: boolean | number;
  isConnectableStart?: boolean;
  isConnectableEnd?: boolean;
  onConnect?: (connection: Connection) => void;
  style?: CSSProperties;
  className?: string;
};
```

---

## Event Handlers

### Node Event Handlers

```typescript
type NodeMouseHandler = (event: MouseEvent, node: Node) => void;

type NodeDragHandler = (
  event: MouseEvent,
  node: Node,
  nodes: Node[]
) => void;
```

### Edge Event Handlers

```typescript
type EdgeMouseHandler = (event: MouseEvent, edge: Edge) => void;
```

### Selection Handlers

```typescript
type OnSelectionChangeFunc = (params: {
  nodes: Node[];
  edges: Edge[];
}) => void;

type SelectionDragHandler = (
  event: MouseEvent,
  nodes: Node[]
) => void;
```

### Connection Handlers

```typescript
type OnConnect = (connection: Connection) => void;

type OnConnectStart = (
  event: MouseEvent | TouchEvent,
  params: OnConnectStartParams
) => void;

type OnConnectStartParams = {
  nodeId: string | null;
  handleId: string | null;
  handleType: 'source' | 'target' | null;
};

type OnConnectEnd = (event: MouseEvent | TouchEvent) => void;

type OnReconnect = (oldEdge: Edge, newConnection: Connection) => void;
```

### Viewport Handlers

```typescript
type OnMove = (
  event: MouseEvent | TouchEvent | null,
  viewport: Viewport
) => void;

type OnMoveStart = (
  event: MouseEvent | TouchEvent | null,
  viewport: Viewport
) => void;

type OnMoveEnd = (
  event: MouseEvent | TouchEvent | null,
  viewport: Viewport
) => void;
```

### Delete Handlers

```typescript
type OnNodesDelete = (nodes: Node[]) => void;
type OnEdgesDelete = (edges: Edge[]) => void;

type OnDelete = (params: { nodes: Node[]; edges: Edge[] }) => void;

type OnBeforeDelete = (params: {
  nodes: Node[];
  edges: Edge[];
}) => Promise<boolean> | boolean;
```

### Error Handler

```typescript
type OnError = (code: string, message: string) => void;
```

### Init Handler

```typescript
type OnInit<NodeType = Node, EdgeType = Edge> = (
  instance: ReactFlowInstance<NodeType, EdgeType>
) => void;
```

---

## Custom Types

### NodeTypes

```typescript
type NodeTypes = {
  [key: string]: ComponentType<NodeProps>;
};

// Example
const nodeTypes: NodeTypes = {
  custom: CustomNode,
  special: SpecialNode,
};
```

### EdgeTypes

```typescript
type EdgeTypes = {
  [key: string]: ComponentType<EdgeProps>;
};

// Example
const edgeTypes: EdgeTypes = {
  custom: CustomEdge,
  animated: AnimatedEdge,
};
```

---

## Options Types

### FitViewOptions

```typescript
type FitViewOptions = {
  padding?: number;
  includeHiddenNodes?: boolean;
  minZoom?: number;
  maxZoom?: number;
  duration?: number;
  nodes?: Node[] | { id: string }[];
};
```

### FitBoundsOptions

```typescript
type FitBoundsOptions = {
  padding?: number;
  duration?: number;
};
```

### DefaultEdgeOptions

```typescript
type DefaultEdgeOptions = Partial<Edge>;

// Example
const defaultEdgeOptions: DefaultEdgeOptions = {
  animated: true,
  type: 'smoothstep',
  markerEnd: { type: MarkerType.ArrowClosed },
};
```

---

## Edge Marker

### EdgeMarker

```typescript
type EdgeMarker = {
  type: MarkerType;
  color?: string;
  width?: number;
  height?: number;
  markerUnits?: string;
  orient?: string;
  strokeWidth?: number;
};

// Example
const marker: EdgeMarker = {
  type: MarkerType.ArrowClosed,
  width: 20,
  height: 20,
  color: '#ff0000',
};
```

---

## Connection State

### ConnectionState

```typescript
type ConnectionState = {
  startHandle: {
    nodeId: string;
    type: 'source' | 'target';
    handleId: string | null;
  } | null;
  endHandle: {
    nodeId: string;
    type: 'source' | 'target';
    handleId: string | null;
  } | null;
  status: 'valid' | 'invalid' | null;
  inProgress: boolean;
};
```

---

## Handle Connection

### HandleConnection

```typescript
type HandleConnection = {
  source: string;
  target: string;
  sourceHandle: string | null;
  targetHandle: string | null;
};
```

### NodeConnection

```typescript
type NodeConnection = {
  source: string;
  target: string;
  sourceHandle: string | null;
  targetHandle: string | null;
};
```

---

## Snap Grid

```typescript
type SnapGrid = [number, number];

// Example: snap to 15x15 grid
const snapGrid: SnapGrid = [15, 15];
```

---

## Node Origin

```typescript
type NodeOrigin = [number, number];

// Examples:
const topLeft: NodeOrigin = [0, 0];      // Default
const center: NodeOrigin = [0.5, 0.5];   // Center origin
const bottomRight: NodeOrigin = [1, 1];  // Bottom-right origin
```

---

## Panel Position

```typescript
type PanelPosition = 
  | 'top-left' 
  | 'top-center' 
  | 'top-right' 
  | 'bottom-left' 
  | 'bottom-center' 
  | 'bottom-right';
```

---

## Pro Options

```typescript
type ProOptions = {
  hideAttribution?: boolean;
};
```

---

## ReactFlow JSON Object

```typescript
type ReactFlowJsonObject<NodeType = Node, EdgeType = Edge> = {
  nodes: NodeType[];
  edges: EdgeType[];
  viewport: Viewport;
};
```

---

## Resize Types

```typescript
type ResizeParams = {
  x: number;
  y: number;
  width: number;
  height: number;
};

type OnResizeStart = (
  event: MouseEvent | TouchEvent,
  params: ResizeParams
) => void;

type OnResize = (
  event: MouseEvent | TouchEvent,
  params: ResizeParams
) => void;

type OnResizeEnd = (
  event: MouseEvent | TouchEvent,
  params: ResizeParams
) => void;

type ShouldResize = (
  event: MouseEvent | TouchEvent,
  params: ResizeParams
) => boolean;
```

---

## KeyCode

```typescript
type KeyCode = string | string[] | null;

// Examples:
const deleteKey: KeyCode = 'Delete';
const multiKey: KeyCode = ['Backspace', 'Delete'];
const noKey: KeyCode = null;
```

---

## Internal Types

### InternalNode

```typescript
type InternalNode<T = any> = Node<T> & {
  internals: {
    positionAbsolute: XYPosition;
    z: number;
    handleBounds?: {
      source: HandleElement[] | null;
      target: HandleElement[] | null;
    };
  };
  width?: number;
  height?: number;
};
```

---

## Validation Types

### IsValidConnection

```typescript
type IsValidConnection = (connection: Connection) => boolean;

// Example
const isValidConnection: IsValidConnection = (connection) => {
  // Prevent self-connections
  if (connection.source === connection.target) return false;
  
  // Allow all other connections
  return true;
};
```

---

## Type Usage Examples

### Typed Nodes

```typescript
type CustomNodeData = {
  label: string;
  value: number;
  color: string;
};

type CustomNode = Node<CustomNodeData>;

const nodes: CustomNode[] = [
  {
    id: '1',
    position: { x: 0, y: 0 },
    data: { label: 'Node 1', value: 100, color: '#ff0000' },
  },
];
```

### Typed Edges

```typescript
type CustomEdgeData = {
  weight: number;
  type: 'strong' | 'weak';
};

type CustomEdge = Edge<CustomEdgeData>;

const edges: CustomEdge[] = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    data: { weight: 5, type: 'strong' },
  },
];
```

### Typed ReactFlow

```typescript
import { ReactFlow } from '@xyflow/react';

function TypedFlow() {
  const [nodes, setNodes] = useState<CustomNode[]>([]);
  const [edges, setEdges] = useState<CustomEdge[]>([]);
  
  return (
    <ReactFlow<CustomNode, CustomEdge>
      nodes={nodes}
      edges={edges}
    />
  );
}
```

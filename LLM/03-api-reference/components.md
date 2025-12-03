# Components API Reference

## Core Components

### ReactFlow

The main component that renders the flow canvas.

```typescript
import { ReactFlow } from '@xyflow/react';

interface ReactFlowProps<NodeType = Node, EdgeType = Edge> {
  // Nodes and Edges
  nodes?: NodeType[];
  edges?: EdgeType[];
  defaultNodes?: NodeType[];
  defaultEdges?: EdgeType[];
  
  // Change Handlers
  onNodesChange?: (changes: NodeChange[]) => void;
  onEdgesChange?: (changes: EdgeChange[]) => void;
  onConnect?: (connection: Connection) => void;
  
  // Node Types and Edge Types
  nodeTypes?: NodeTypes;
  edgeTypes?: EdgeTypes;
  
  // Connection
  connectionMode?: ConnectionMode;
  connectionLineType?: ConnectionLineType;
  connectionLineStyle?: CSSProperties;
  connectionLineComponent?: ComponentType<ConnectionLineComponentProps>;
  isValidConnection?: (connection: Connection) => boolean;
  
  // Viewport
  defaultViewport?: Viewport;
  viewport?: Viewport;
  onViewportChange?: (viewport: Viewport) => void;
  fitView?: boolean;
  fitViewOptions?: FitViewOptions;
  minZoom?: number;
  maxZoom?: number;
  
  // Interaction
  nodesDraggable?: boolean;
  nodesConnectable?: boolean;
  nodesFocusable?: boolean;
  edgesFocusable?: boolean;
  edgesReconnectable?: boolean;
  elementsSelectable?: boolean;
  selectNodesOnDrag?: boolean;
  selectionOnDrag?: boolean;
  selectionMode?: SelectionMode;
  panOnDrag?: boolean | number[];
  zoomOnScroll?: boolean;
  zoomOnPinch?: boolean;
  zoomOnDoubleClick?: boolean;
  panOnScroll?: boolean;
  panOnScrollSpeed?: number;
  panOnScrollMode?: PanOnScrollMode;
  preventScrolling?: boolean;
  
  // Delete
  deleteKeyCode?: KeyCode;
  onNodesDelete?: (nodes: Node[]) => void;
  onEdgesDelete?: (edges: Edge[]) => void;
  onDelete?: ({ nodes, edges }: { nodes: Node[]; edges: Edge[] }) => void;
  onBeforeDelete?: (params: { nodes: Node[]; edges: Edge[] }) => Promise<boolean> | boolean;
  
  // Event Handlers - Nodes
  onNodeClick?: NodeMouseHandler;
  onNodeDoubleClick?: NodeMouseHandler;
  onNodeMouseEnter?: NodeMouseHandler;
  onNodeMouseMove?: NodeMouseHandler;
  onNodeMouseLeave?: NodeMouseHandler;
  onNodeContextMenu?: NodeMouseHandler;
  onNodeDragStart?: NodeDragHandler;
  onNodeDrag?: NodeDragHandler;
  onNodeDragStop?: NodeDragHandler;
  
  // Event Handlers - Edges
  onEdgeClick?: EdgeMouseHandler;
  onEdgeDoubleClick?: EdgeMouseHandler;
  onEdgeMouseEnter?: EdgeMouseHandler;
  onEdgeMouseMove?: EdgeMouseHandler;
  onEdgeMouseLeave?: EdgeMouseHandler;
  onEdgeContextMenu?: EdgeMouseHandler;
  onEdgeUpdate?: (oldEdge: Edge, newConnection: Connection) => void;
  onEdgeUpdateStart?: (event: MouseEvent, edge: Edge, handleType: 'source' | 'target') => void;
  onEdgeUpdateEnd?: (event: MouseEvent | TouchEvent, edge: Edge, handleType: 'source' | 'target') => void;
  
  // Event Handlers - Connection
  onConnectStart?: (event: MouseEvent | TouchEvent, params: OnConnectStartParams) => void;
  onConnectEnd?: (event: MouseEvent | TouchEvent) => void;
  onReconnect?: OnReconnect;
  
  // Event Handlers - Pane
  onPaneClick?: (event: MouseEvent) => void;
  onPaneContextMenu?: (event: MouseEvent) => void;
  onPaneScroll?: (event: WheelEvent) => void;
  onPaneMouseEnter?: (event: MouseEvent) => void;
  onPaneMouseMove?: (event: MouseEvent) => void;
  onPaneMouseLeave?: (event: MouseEvent) => void;
  
  // Event Handlers - Selection
  onSelectionChange?: (params: { nodes: Node[]; edges: Edge[] }) => void;
  onSelectionDragStart?: SelectionDragHandler;
  onSelectionDrag?: SelectionDragHandler;
  onSelectionDragStop?: SelectionDragHandler;
  onSelectionContextMenu?: (event: MouseEvent, nodes: Node[]) => void;
  
  // Event Handlers - Move/Zoom
  onMove?: (event: MouseEvent | TouchEvent | null, viewport: Viewport) => void;
  onMoveStart?: (event: MouseEvent | TouchEvent | null, viewport: Viewport) => void;
  onMoveEnd?: (event: MouseEvent | TouchEvent | null, viewport: Viewport) => void;
  
  // Lifecycle
  onInit?: (instance: ReactFlowInstance) => void;
  onError?: OnError;
  
  // Snap Grid
  snapToGrid?: boolean;
  snapGrid?: SnapGrid;
  
  // Multi-selection
  multiSelectionKeyCode?: KeyCode;
  selectionKeyCode?: KeyCode;
  
  // Node Origin
  nodeOrigin?: NodeOrigin;
  
  // Default Edge Options
  defaultEdgeOptions?: DefaultEdgeOptions;
  
  // Styling
  style?: CSSProperties;
  className?: string;
  
  // Attribution
  proOptions?: ProOptions;
  
  // Other
  id?: string;
  autoPanOnConnect?: boolean;
  autoPanOnNodeDrag?: boolean;
  elevateNodesOnSelect?: boolean;
  elevateEdgesOnSelect?: boolean;
  disableKeyboardA11y?: boolean;
  nodeExtent?: CoordinateExtent;
  translateExtent?: CoordinateExtent;
  nodeDragThreshold?: number;
  colorMode?: ColorMode;
  onlyRenderVisibleElements?: boolean;
  noDragClassName?: string;
  noWheelClassName?: string;
  noPanClassName?: string;
  ariaLabel?: string;
  ariaLabelledBy?: string;
  ariaDescribedBy?: string;
}
```

**Usage Example:**

```jsx
import { ReactFlow, Controls, Background } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

function Flow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  
  return (
    <div style={{ width: '100%', height: '600px' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      >
        <Controls />
        <Background />
      </ReactFlow>
    </div>
  );
}
```

---

### ReactFlowProvider

Context provider for accessing ReactFlow instance outside the ReactFlow component.

```typescript
import { ReactFlowProvider } from '@xyflow/react';

interface ReactFlowProviderProps {
  children: ReactNode;
  initialNodes?: Node[];
  initialEdges?: Edge[];
  defaultNodes?: Node[];
  defaultEdges?: Edge[];
  initialWidth?: number;
  initialHeight?: number;
}
```

**Usage Example:**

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
      <ReactFlow nodes={nodes} edges={edges} />
    </ReactFlowProvider>
  );
}
```

---

## UI Components

### Background

Renders a background pattern for the flow.

```typescript
import { Background, BackgroundVariant } from '@xyflow/react';

interface BackgroundProps {
  id?: string;
  variant?: BackgroundVariant;  // 'dots' | 'lines' | 'cross'
  gap?: number | [number, number];
  size?: number;
  lineWidth?: number;
  offset?: number;
  color?: string;
  style?: CSSProperties;
  className?: string;
}
```

**Usage Example:**

```jsx
import { Background, BackgroundVariant } from '@xyflow/react';

<ReactFlow>
  <Background 
    variant={BackgroundVariant.Dots} 
    gap={12} 
    size={1} 
    color="#999"
  />
</ReactFlow>
```

---

### Controls

Renders zoom and fit-view controls.

```typescript
import { Controls } from '@xyflow/react';

interface ControlsProps {
  showZoom?: boolean;
  showFitView?: boolean;
  showInteractive?: boolean;
  fitViewOptions?: FitViewOptions;
  onZoomIn?: () => void;
  onZoomOut?: () => void;
  onFitView?: () => void;
  onInteractiveChange?: (interactiveStatus: boolean) => void;
  position?: PanelPosition;  // 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'
  style?: CSSProperties;
  className?: string;
  orientation?: 'horizontal' | 'vertical';
}
```

**Usage Example:**

```jsx
import { Controls } from '@xyflow/react';

<ReactFlow>
  <Controls 
    position="top-right"
    showInteractive={false}
  />
</ReactFlow>
```

---

### MiniMap

Renders a minimap overview of the flow.

```typescript
import { MiniMap } from '@xyflow/react';

interface MiniMapProps<NodeType = Node> {
  nodeColor?: string | ((node: NodeType) => string);
  nodeStrokeColor?: string | ((node: NodeType) => string);
  nodeClassName?: string | ((node: NodeType) => string);
  nodeBorderRadius?: number;
  nodeStrokeWidth?: number;
  maskColor?: string;
  maskStrokeColor?: string;
  maskStrokeWidth?: number;
  position?: PanelPosition;
  style?: CSSProperties;
  className?: string;
  ariaLabel?: string;
  inversePan?: boolean;
  zoomable?: boolean;
  pannable?: boolean;
  onClick?: (event: MouseEvent, position: XYPosition) => void;
  onNodeClick?: (event: MouseEvent, node: NodeType) => void;
}
```

**Usage Example:**

```jsx
import { MiniMap } from '@xyflow/react';

<ReactFlow>
  <MiniMap 
    nodeColor={(node) => {
      switch (node.type) {
        case 'input': return '#6865FF';
        case 'output': return '#FF6B6B';
        default: return '#1A192B';
      }
    }}
    position="bottom-right"
    zoomable
    pannable
  />
</ReactFlow>
```

---

### Panel

Container for custom UI elements positioned over the flow.

```typescript
import { Panel } from '@xyflow/react';

interface PanelProps {
  position?: PanelPosition;
  children: ReactNode;
  style?: CSSProperties;
  className?: string;
}
```

**Usage Example:**

```jsx
import { Panel } from '@xyflow/react';

<ReactFlow>
  <Panel position="top-left">
    <div>Custom toolbar content</div>
  </Panel>
  <Panel position="top-right">
    <button>Action</button>
  </Panel>
</ReactFlow>
```

---

### Handle

Connection point component for custom nodes.

```typescript
import { Handle, Position } from '@xyflow/react';

interface HandleProps {
  type: 'source' | 'target';
  position: Position;  // Position.Top | Position.Right | Position.Bottom | Position.Left
  id?: string;
  isConnectable?: boolean | number;
  isConnectableStart?: boolean;
  isConnectableEnd?: boolean;
  onConnect?: (params: Connection) => void;
  style?: CSSProperties;
  className?: string;
}
```

**Usage Example:**

```jsx
import { Handle, Position } from '@xyflow/react';

function CustomNode({ data }) {
  return (
    <div>
      <Handle 
        type="target" 
        position={Position.Top} 
        id="input"
      />
      <div>{data.label}</div>
      <Handle 
        type="source" 
        position={Position.Bottom} 
        id="output"
      />
    </div>
  );
}
```

---

### NodeToolbar

Toolbar that appears near a node when selected.

```typescript
import { NodeToolbar } from '@xyflow/react';

interface NodeToolbarProps {
  nodeId?: string;
  isVisible?: boolean;
  position?: Position;
  offset?: number;
  align?: Align;  // 'start' | 'center' | 'end'
  style?: CSSProperties;
  className?: string;
  children: ReactNode;
}
```

**Usage Example:**

```jsx
import { NodeToolbar } from '@xyflow/react';

function CustomNode({ data }) {
  return (
    <>
      <NodeToolbar isVisible={data.toolbarVisible} position={Position.Top}>
        <button>Delete</button>
        <button>Copy</button>
      </NodeToolbar>
      <div>{data.label}</div>
    </>
  );
}
```

---

### NodeResizer

Component for making nodes resizable.

```typescript
import { NodeResizer } from '@xyflow/react';

interface NodeResizerProps {
  nodeId?: string;
  color?: string;
  handleClassName?: string;
  handleStyle?: CSSProperties;
  lineClassName?: string;
  lineStyle?: CSSProperties;
  isVisible?: boolean;
  minWidth?: number;
  minHeight?: number;
  maxWidth?: number;
  maxHeight?: number;
  keepAspectRatio?: boolean;
  shouldResize?: ShouldResize;
  onResizeStart?: OnResizeStart;
  onResize?: OnResize;
  onResizeEnd?: OnResizeEnd;
}
```

**Usage Example:**

```jsx
import { NodeResizer } from '@xyflow/react';

function ResizableNode({ data }) {
  return (
    <>
      <NodeResizer 
        minWidth={100} 
        minHeight={50}
        keepAspectRatio
      />
      <div>{data.label}</div>
    </>
  );
}
```

---

### EdgeLabelRenderer

Portal for rendering edge labels outside the SVG context.

```typescript
import { EdgeLabelRenderer } from '@xyflow/react';

interface EdgeLabelRendererProps {
  children: ReactNode;
}
```

**Usage Example:**

```jsx
import { EdgeLabelRenderer, BaseEdge } from '@xyflow/react';

function CustomEdge({ id, sourceX, sourceY, targetX, targetY, label }) {
  const [edgePath, labelX, labelY] = getStraightPath({
    sourceX,
    sourceY,
    targetX,
    targetY,
  });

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
          {label}
        </div>
      </EdgeLabelRenderer>
    </>
  );
}
```

---

### EdgeText

Component for rendering text on edges.

```typescript
import { EdgeText } from '@xyflow/react';

interface EdgeTextProps {
  x: number;
  y: number;
  label?: string | ReactNode;
  labelStyle?: CSSProperties;
  labelShowBg?: boolean;
  labelBgStyle?: CSSProperties;
  labelBgPadding?: [number, number];
  labelBgBorderRadius?: number;
  className?: string;
}
```

**Usage Example:**

```jsx
import { EdgeText, BaseEdge, getStraightPath } from '@xyflow/react';

function CustomEdge({ id, sourceX, sourceY, targetX, targetY, label }) {
  const [edgePath, labelX, labelY] = getStraightPath({
    sourceX,
    sourceY,
    targetX,
    targetY,
  });

  return (
    <>
      <BaseEdge id={id} path={edgePath} />
      <EdgeText
        x={labelX}
        y={labelY}
        label={label}
        labelStyle={{ fill: 'white' }}
        labelShowBg
        labelBgStyle={{ fill: '#555' }}
      />
    </>
  );
}
```

---

### BaseEdge

Base component for creating custom edges.

```typescript
import { BaseEdge } from '@xyflow/react';

interface BaseEdgeProps {
  id: string;
  path: string;
  style?: CSSProperties;
  className?: string;
  markerStart?: string;
  markerEnd?: string;
  interactionWidth?: number;
}
```

**Usage Example:**

```jsx
import { BaseEdge, getStraightPath } from '@xyflow/react';

function CustomEdge(props) {
  const { id, sourceX, sourceY, targetX, targetY } = props;
  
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
      style={{ stroke: '#ff0000', strokeWidth: 2 }}
    />
  );
}
```

---

### ViewportPortal

Portal for rendering elements in the viewport (affected by zoom/pan).

```typescript
import { ViewportPortal } from '@xyflow/react';

interface ViewportPortalProps {
  children: ReactNode;
}
```

**Usage Example:**

```jsx
import { ViewportPortal } from '@xyflow/react';

<ReactFlow>
  <ViewportPortal>
    <div style={{ position: 'absolute', left: 100, top: 100 }}>
      This moves with viewport
    </div>
  </ViewportPortal>
</ReactFlow>
```

---

## Edge Components

Built-in edge components you can use:

### BezierEdge
```jsx
import { BezierEdge } from '@xyflow/react';
// Smooth curved edge (default type)
```

### StraightEdge
```jsx
import { StraightEdge } from '@xyflow/react';
// Straight line edge
```

### StepEdge
```jsx
import { StepEdge } from '@xyflow/react';
// Step-wise edge with right angles
```

### SmoothStepEdge
```jsx
import { SmoothStepEdge } from '@xyflow/react';
// Smooth step edge with rounded corners
```

### SimpleBezierEdge
```jsx
import { SimpleBezierEdge } from '@xyflow/react';
// Simple bezier curve edge
```

These are typically used when registering custom edge types or using built-in edge types.

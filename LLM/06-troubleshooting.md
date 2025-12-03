# Troubleshooting Guide

## Common Issues and Solutions

### 1. ReactFlow Not Rendering / No Height

**Problem**: ReactFlow component is not visible or has zero height.

**Cause**: Parent container doesn't have a defined height.

**Solution**:
```jsx
// ❌ Bad - No height
<div>
  <ReactFlow ... />
</div>

// ✅ Good - Explicit height
<div style={{ width: '100%', height: '600px' }}>
  <ReactFlow ... />
</div>

// ✅ Good - Full viewport
<div style={{ width: '100vw', height: '100vh' }}>
  <ReactFlow ... />
</div>

// ✅ Good - CSS class
<div className="flow-container">
  <ReactFlow ... />
</div>

/* CSS */
.flow-container {
  width: 100%;
  height: 100%;
}
```

---

### 2. Nodes Not Draggable

**Problem**: Cannot drag nodes even though dragging should be enabled.

**Possible Causes & Solutions**:

**A. Missing change handler**
```jsx
// ❌ Bad - No onNodesChange
<ReactFlow nodes={nodes} />

// ✅ Good - With onNodesChange
const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
<ReactFlow nodes={nodes} onNodesChange={onNodesChange} />
```

**B. Node is explicitly set as not draggable**
```jsx
// Check node configuration
const nodes = [
  {
    id: '1',
    draggable: false, // ❌ This disables dragging
    data: { label: 'Node' },
  },
];

// Remove or set to true
draggable: true, // ✅
```

**C. Parent container prevents dragging**
```jsx
// Check for CSS that prevents mouse events
.some-parent {
  pointer-events: none; /* ❌ This blocks all interactions */
}
```

---

### 3. Connections Not Working

**Problem**: Cannot create connections between nodes.

**Solutions**:

**A. Missing onConnect handler**
```jsx
// ❌ Bad
<ReactFlow nodes={nodes} edges={edges} />

// ✅ Good
const onConnect = useCallback(
  (params) => setEdges((eds) => addEdge(params, eds)),
  [setEdges]
);
<ReactFlow onConnect={onConnect} ... />
```

**B. Nodes not connectable**
```jsx
// ❌ Connections disabled
const nodes = [
  { id: '1', connectable: false, ... },
];

// ✅ Enable connections
const nodes = [
  { id: '1', connectable: true, ... },
];

// Or globally
<ReactFlow nodesConnectable={true} ... />
```

**C. Missing or misconfigured handles**
```jsx
// ❌ Bad - No handles
function CustomNode({ data }) {
  return <div>{data.label}</div>;
}

// ✅ Good - With handles
import { Handle, Position } from '@xyflow/react';

function CustomNode({ data }) {
  return (
    <div>
      <Handle type="target" position={Position.Top} />
      {data.label}
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}
```

---

### 4. Edges Not Appearing

**Problem**: Edges are defined but not visible.

**Solutions**:

**A. Missing edge change handler**
```jsx
// ❌ Bad
<ReactFlow edges={edges} />

// ✅ Good
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
<ReactFlow edges={edges} onEdgesChange={onEdgesChange} />
```

**B. Invalid source or target**
```jsx
// ❌ Bad - Non-existent node IDs
const edges = [
  { id: 'e1-2', source: '1', target: '999' }, // Node '999' doesn't exist
];

// ✅ Good - Valid node IDs
const edges = [
  { id: 'e1-2', source: '1', target: '2' },
];
```

**C. Edge is hidden**
```jsx
// Check edge configuration
const edges = [
  { id: 'e1-2', source: '1', target: '2', hidden: true }, // ❌
];

// Remove or set to false
hidden: false, // ✅
```

---

### 5. Custom Nodes Not Rendering

**Problem**: Custom node components don't appear.

**Solutions**:

**A. Not registered in nodeTypes**
```jsx
// ❌ Bad - Not registered
const CustomNode = ({ data }) => <div>{data.label}</div>;

<ReactFlow nodes={nodes} />

// ✅ Good - Registered
const nodeTypes = {
  custom: CustomNode,
};

<ReactFlow nodes={nodes} nodeTypes={nodeTypes} />
```

**B. Wrong type in node definition**
```jsx
// ❌ Bad - Type mismatch
const nodeTypes = { custom: CustomNode };
const nodes = [
  { id: '1', type: 'Custom', ... }, // Case sensitive!
];

// ✅ Good - Matching type
const nodes = [
  { id: '1', type: 'custom', ... },
];
```

**C. nodeTypes recreated on every render**
```jsx
// ❌ Bad - New object every render
function Flow() {
  const nodeTypes = { custom: CustomNode }; // Creates new object
  return <ReactFlow nodeTypes={nodeTypes} ... />;
}

// ✅ Good - Stable reference
const nodeTypes = { custom: CustomNode }; // Outside component

function Flow() {
  return <ReactFlow nodeTypes={nodeTypes} ... />;
}

// ✅ Also good - useMemo
function Flow() {
  const nodeTypes = useMemo(() => ({ custom: CustomNode }), []);
  return <ReactFlow nodeTypes={nodeTypes} ... />;
}
```

---

### 6. Handles Not Clickable in Custom Nodes

**Problem**: Cannot connect to handles in custom nodes.

**Solution**:
```jsx
// ❌ Bad - Handle covered by other elements
function CustomNode({ data }) {
  return (
    <div style={{ position: 'relative', zIndex: 1000 }}> {/* High z-index blocks handle */}
      <Handle type="source" position={Position.Right} />
      {data.label}
    </div>
  );
}

// ✅ Good - Proper positioning
function CustomNode({ data }) {
  return (
    <div style={{ position: 'relative' }}>
      <Handle type="source" position={Position.Right} />
      {data.label}
    </div>
  );
}
```

---

### 7. useReactFlow Hook Not Working

**Problem**: `useReactFlow` returns undefined or throws error.

**Cause**: Component is not wrapped in `ReactFlowProvider` or not inside `ReactFlow`.

**Solution**:
```jsx
// ❌ Bad - Outside provider
function Toolbar() {
  const { fitView } = useReactFlow(); // ❌ Error!
  return <button onClick={fitView}>Fit</button>;
}

function App() {
  return (
    <>
      <Toolbar />
      <ReactFlow ... />
    </>
  );
}

// ✅ Good - Inside provider
function Toolbar() {
  const { fitView } = useReactFlow(); // ✅ Works!
  return <button onClick={fitView}>Fit</button>;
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

---

### 8. Performance Issues / Laggy Interactions

**Problem**: Flow is slow with many nodes.

**Solutions**:

**A. Enable only visible elements**
```jsx
<ReactFlow
  nodes={nodes}
  edges={edges}
  onlyRenderVisibleElements={true} // ✅ Improves performance
/>
```

**B. Memoize components**
```jsx
// ❌ Bad - No memoization
const CustomNode = ({ data }) => <div>{data.label}</div>;

// ✅ Good - Memoized
const CustomNode = memo(({ data }) => <div>{data.label}</div>);
```

**C. Reduce re-renders**
```jsx
// ❌ Bad - Inline functions
<ReactFlow
  onNodeClick={(e, node) => console.log(node)}
  onNodeDrag={(e, node) => console.log(node)}
/>

// ✅ Good - Memoized callbacks
const onNodeClick = useCallback((e, node) => console.log(node), []);
const onNodeDrag = useCallback((e, node) => console.log(node), []);

<ReactFlow
  onNodeClick={onNodeClick}
  onNodeDrag={onNodeDrag}
/>
```

**D. Optimize node updates**
```jsx
// ❌ Bad - Updates all nodes
setNodes(nodes.map(n => ({ ...n, data: { ...n.data } })));

// ✅ Good - Update specific node
const { updateNodeData } = useReactFlow();
updateNodeData(nodeId, { key: value });
```

---

### 9. Viewport Not Fitting to Nodes

**Problem**: `fitView` doesn't work or nodes are cut off.

**Solutions**:

**A. Call fitView after nodes are initialized**
```jsx
// ❌ Bad - Immediate call
useEffect(() => {
  fitView();
}, [fitView]);

// ✅ Good - Wait for nodes to be initialized
const nodesInitialized = useNodesInitialized();

useEffect(() => {
  if (nodesInitialized) {
    fitView();
  }
}, [nodesInitialized, fitView]);
```

**B. Add padding**
```jsx
// ❌ No padding - nodes at edges
fitView();

// ✅ With padding
fitView({ padding: 0.2 }); // 20% padding
```

**C. Use fitView prop**
```jsx
// ✅ Fit on mount
<ReactFlow nodes={nodes} fitView />
```

---

### 10. Edge Updates Not Reflecting

**Problem**: Edge changes don't update visually.

**Solution**: Ensure edge IDs are unique and stable
```jsx
// ❌ Bad - Duplicate IDs
const edges = [
  { id: 'e1', source: '1', target: '2' },
  { id: 'e1', source: '2', target: '3' }, // ❌ Duplicate ID
];

// ✅ Good - Unique IDs
const edges = [
  { id: 'e1-2', source: '1', target: '2' },
  { id: 'e2-3', source: '2', target: '3' },
];
```

---

### 11. Styles Not Applied

**Problem**: Custom styles or the default React Flow styles are not working.

**Solutions**:

**A. Import CSS file**
```jsx
// ❌ Bad - CSS not imported
import { ReactFlow } from '@xyflow/react';

// ✅ Good - CSS imported
import { ReactFlow } from '@xyflow/react';
import '@xyflow/react/dist/style.css';
```

**B. CSS specificity issues**
```css
/* ❌ Bad - Not specific enough */
.react-flow__node {
  background: red;
}

/* ✅ Good - More specific */
.react-flow .react-flow__node.custom-node {
  background: red;
}
```

---

### 12. TypeScript Errors

**Problem**: Type errors when using ReactFlow with TypeScript.

**Solutions**:

**A. Define custom types**
```typescript
import { Node, Edge } from '@xyflow/react';

type CustomData = {
  label: string;
  value: number;
};

type CustomNode = Node<CustomData>;

const nodes: CustomNode[] = [
  {
    id: '1',
    position: { x: 0, y: 0 },
    data: { label: 'Node', value: 100 },
  },
];
```

**B. Type the ReactFlow component**
```typescript
<ReactFlow<CustomNode, CustomEdge>
  nodes={nodes}
  edges={edges}
/>
```

---

### 13. Events Not Firing

**Problem**: Event handlers not being called.

**Solutions**:

**A. Check event name spelling**
```jsx
// ❌ Bad - Wrong prop name
<ReactFlow onNodeClicked={handler} /> // Wrong!

// ✅ Good - Correct prop name
<ReactFlow onNodeClick={handler} />
```

**B. Ensure handler is a function**
```jsx
// ❌ Bad - Not a function
<ReactFlow onNodeClick={undefined} />

// ✅ Good - Valid function
<ReactFlow onNodeClick={(e, node) => console.log(node)} />
```

---

### 14. Nodes Disappearing After Adding

**Problem**: Newly added nodes disappear or don't persist.

**Solution**: Use functional updates
```jsx
// ❌ Bad - Potential race condition
const addNode = () => {
  const newNode = { id: '3', ... };
  setNodes([...nodes, newNode]); // Uses stale nodes
};

// ✅ Good - Functional update
const addNode = () => {
  const newNode = { id: '3', ... };
  setNodes((nds) => [...nds, newNode]);
};
```

---

## Debugging Tips

### 1. Enable Debug Mode

```jsx
// Add to see internal state
useEffect(() => {
  console.log('Nodes:', nodes);
  console.log('Edges:', edges);
}, [nodes, edges]);
```

### 2. Check Browser Console

Look for React Flow warnings and errors in the browser console.

### 3. Use React DevTools

Install React DevTools to inspect component hierarchy and props.

### 4. Validate Data Structure

```jsx
const validateNodes = (nodes) => {
  nodes.forEach((node) => {
    if (!node.id) console.error('Node missing ID:', node);
    if (!node.position) console.error('Node missing position:', node);
    if (!node.data) console.error('Node missing data:', node);
  });
};

validateNodes(nodes);
```

### 5. Check for Conflicting CSS

```jsx
// Temporarily remove custom styles to isolate issue
<ReactFlow className="debug-flow" ... />
```

---

## Getting Help

If you're still stuck:

1. **Check the documentation**: https://reactflow.dev/
2. **Search GitHub issues**: https://github.com/xyflow/xyflow/issues
3. **Ask in Discord**: https://discord.gg/Bqt6xrs
4. **Create a minimal reproduction**: Use CodeSandbox or StackBlitz
5. **Check the examples**: https://reactflow.dev/examples

---

## Common Error Messages

### "Cannot read property 'nodeInternals' of undefined"
- Cause: Using ReactFlow hooks outside of ReactFlow context
- Solution: Wrap component in `ReactFlowProvider`

### "A node needs a position property"
- Cause: Node missing `position` property
- Solution: Ensure all nodes have `position: { x, y }`

### "Node id already exists"
- Cause: Duplicate node IDs
- Solution: Ensure all node IDs are unique

### "Please make sure to only use edge types for edges"
- Cause: Using node component as edge type
- Solution: Register edge components in `edgeTypes`, not `nodeTypes`

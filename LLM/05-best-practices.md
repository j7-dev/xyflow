# Best Practices

## Project Structure

### Recommended File Organization

```
src/
├── components/
│   ├── Flow/
│   │   ├── index.jsx
│   │   ├── CustomNodes/
│   │   │   ├── index.js
│   │   │   ├── InputNode.jsx
│   │   │   ├── ProcessNode.jsx
│   │   │   └── OutputNode.jsx
│   │   ├── CustomEdges/
│   │   │   ├── index.js
│   │   │   ├── AnimatedEdge.jsx
│   │   │   └── ButtonEdge.jsx
│   │   └── Controls/
│   │       ├── Toolbar.jsx
│   │       └── Sidebar.jsx
│   ├── hooks/
│   │   ├── useAutoSave.js
│   │   └── useFlowValidation.js
│   └── utils/
│       ├── flowHelpers.js
│       └── validators.js
└── styles/
    └── flow.css
```

---

## Performance Optimization

### 1. Use Memo for Custom Components

```jsx
import { memo } from 'react';

// ✅ Good - Memoized component
const CustomNode = memo(({ data }) => {
  return <div>{data.label}</div>;
});

// ❌ Bad - Not memoized
const CustomNode = ({ data }) => {
  return <div>{data.label}</div>;
};
```

### 2. Optimize Re-renders with useCallback

```jsx
import { useCallback } from 'react';

function Flow() {
  // ✅ Good - Memoized callback
  const onConnect = useCallback(
    (params) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  // ❌ Bad - New function on every render
  const onConnect = (params) => setEdges((eds) => addEdge(params, eds));

  return <ReactFlow onConnect={onConnect} />;
}
```

### 3. Use Selective Store Access

```jsx
import { useStore } from '@xyflow/react';

// ✅ Good - Select only what you need
const nodeCount = useStore((state) => state.nodes.length);

// ❌ Bad - Selecting entire state
const state = useStore((state) => state);
const nodeCount = state.nodes.length;
```

### 4. Enable Only Visible Elements Rendering

```jsx
// For large graphs (1000+ nodes)
<ReactFlow
  nodes={nodes}
  edges={edges}
  onlyRenderVisibleElements={true}
/>
```

### 5. Debounce Expensive Operations

```jsx
import { useCallback } from 'react';
import debounce from 'lodash/debounce';

const debouncedSave = useCallback(
  debounce((flowData) => {
    localStorage.setItem('flow', JSON.stringify(flowData));
  }, 1000),
  []
);

const onNodesChange = useCallback(
  (changes) => {
    onNodesChangeInternal(changes);
    debouncedSave({ nodes, edges });
  },
  [nodes, edges, onNodesChangeInternal]
);
```

---

## State Management

### Controlled vs Uncontrolled

```jsx
// ✅ Controlled - Recommended for most cases
const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

<ReactFlow
  nodes={nodes}
  edges={edges}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
/>

// ⚠️ Uncontrolled - Use only for simple, static flows
<ReactFlow
  defaultNodes={initialNodes}
  defaultEdges={initialEdges}
/>
```

### Updating Node Data

```jsx
// ✅ Good - Using updateNodeData
const { updateNodeData } = useReactFlow();
updateNodeData(nodeId, { value: newValue });

// ✅ Also good - Functional update
setNodes((nds) =>
  nds.map((node) =>
    node.id === nodeId
      ? { ...node, data: { ...node.data, value: newValue } }
      : node
  )
);

// ❌ Bad - Mutating state
nodes.find((n) => n.id === nodeId).data.value = newValue;
```

---

## Type Safety (TypeScript)

### Define Custom Types

```typescript
import { Node, Edge } from '@xyflow/react';

// Define data types
type CustomNodeData = {
  label: string;
  value: number;
  color?: string;
};

type CustomEdgeData = {
  weight: number;
  label?: string;
};

// Create typed nodes and edges
type CustomNode = Node<CustomNodeData>;
type CustomEdge = Edge<CustomEdgeData>;

// Use in component
const initialNodes: CustomNode[] = [
  {
    id: '1',
    position: { x: 0, y: 0 },
    data: { label: 'Node 1', value: 100 },
  },
];
```

### Typed ReactFlow Component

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

---

## Accessibility

### Provide ARIA Labels

```jsx
<ReactFlow
  ariaLabel="Workflow diagram"
  nodes={nodes.map((node) => ({
    ...node,
    ariaLabel: `${node.type} node: ${node.data.label}`,
  }))}
  edges={edges.map((edge) => ({
    ...edge,
    ariaLabel: `Connection from ${edge.source} to ${edge.target}`,
  }))}
/>
```

### Keyboard Navigation

```jsx
// Enable keyboard navigation (enabled by default)
<ReactFlow
  deleteKeyCode="Delete"
  selectionKeyCode="Shift"
  multiSelectionKeyCode="Meta"
/>
```

---

## Error Handling

### Implement Error Boundaries

```jsx
import { Component } from 'react';

class FlowErrorBoundary extends Component {
  state = { hasError: false };

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Flow error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <div>Something went wrong in the flow.</div>;
    }
    return this.props.children;
  }
}

// Usage
<FlowErrorBoundary>
  <ReactFlow ... />
</FlowErrorBoundary>
```

### Handle Connection Errors

```jsx
const onConnect = useCallback((params) => {
  try {
    setEdges((eds) => addEdge(params, eds));
  } catch (error) {
    console.error('Connection failed:', error);
    // Show error message to user
  }
}, [setEdges]);
```

### Use onError Handler

```jsx
const onError = useCallback((code, message) => {
  console.error(`ReactFlow error [${code}]:`, message);
  // Handle specific errors
  if (code === '001') {
    // Handle missing parent node
  }
}, []);

<ReactFlow onError={onError} ... />
```

---

## Styling Best Practices

### Use CSS Variables

```css
/* styles/flow.css */
:root {
  --node-border-color: #1a192b;
  --node-bg-color: #fff;
  --edge-color: #b1b1b7;
  --selected-color: #ff0072;
}

.react-flow__node {
  border-color: var(--node-border-color);
  background: var(--node-bg-color);
}

.react-flow__edge-path {
  stroke: var(--edge-color);
}

.react-flow__node.selected {
  box-shadow: 0 0 0 2px var(--selected-color);
}
```

### Avoid Inline Styles for Large Flows

```jsx
// ❌ Bad - Inline styles
const nodes = data.map((item) => ({
  id: item.id,
  style: { background: '#fff', border: '1px solid #ddd' },
  data: item,
}));

// ✅ Good - CSS classes
const nodes = data.map((item) => ({
  id: item.id,
  className: 'custom-node',
  data: item,
}));
```

---

## Data Management

### Separate Data from Presentation

```jsx
// ✅ Good - Separation of concerns
const flowData = {
  nodes: [...],
  edges: [...],
};

const transformToReactFlow = (data) => ({
  nodes: data.nodes.map(node => ({
    id: node.id,
    position: node.position,
    data: { ...node.data },
  })),
  edges: data.edges.map(edge => ({
    id: edge.id,
    source: edge.source,
    target: edge.target,
  })),
});

const { nodes, edges } = transformToReactFlow(flowData);
```

### Persist Flow State

```jsx
import { useCallback, useEffect } from 'react';

function useAutoSave(nodes, edges, viewport) {
  const saveFlow = useCallback(() => {
    const flowData = {
      nodes,
      edges,
      viewport,
    };
    localStorage.setItem('flow', JSON.stringify(flowData));
  }, [nodes, edges, viewport]);

  useEffect(() => {
    const timer = setTimeout(saveFlow, 1000);
    return () => clearTimeout(timer);
  }, [saveFlow]);
}

// Usage
const viewport = useViewport();
useAutoSave(nodes, edges, viewport);
```

---

## Testing

### Test Node Interactions

```jsx
import { render, fireEvent } from '@testing-library/react';
import { ReactFlow, ReactFlowProvider } from '@xyflow/react';

test('node click handler', () => {
  const onNodeClick = jest.fn();
  const nodes = [{ id: '1', position: { x: 0, y: 0 }, data: { label: 'Test' } }];

  const { container } = render(
    <ReactFlowProvider>
      <ReactFlow nodes={nodes} onNodeClick={onNodeClick} />
    </ReactFlowProvider>
  );

  const node = container.querySelector('.react-flow__node');
  fireEvent.click(node);

  expect(onNodeClick).toHaveBeenCalled();
});
```

---

## Security

### Sanitize User Input

```jsx
import DOMPurify from 'dompurify';

// ✅ Good - Sanitize HTML content
const CustomNode = ({ data }) => {
  const sanitizedLabel = DOMPurify.sanitize(data.label);
  
  return (
    <div dangerouslySetInnerHTML={{ __html: sanitizedLabel }} />
  );
};
```

### Validate External Data

```jsx
const validateFlowData = (data) => {
  if (!data.nodes || !Array.isArray(data.nodes)) {
    throw new Error('Invalid nodes data');
  }
  
  if (!data.edges || !Array.isArray(data.edges)) {
    throw new Error('Invalid edges data');
  }

  // Validate node structure
  data.nodes.forEach((node) => {
    if (!node.id || !node.position || !node.data) {
      throw new Error('Invalid node structure');
    }
  });

  return true;
};

// Usage
try {
  const flowData = JSON.parse(externalData);
  validateFlowData(flowData);
  setNodes(flowData.nodes);
  setEdges(flowData.edges);
} catch (error) {
  console.error('Invalid flow data:', error);
}
```

---

## Common Patterns

### 1. Node Factory Pattern

```jsx
const createNode = (type, position, label) => ({
  id: `${type}-${Date.now()}`,
  type,
  position,
  data: { label },
});

// Usage
const newNode = createNode('input', { x: 100, y: 100 }, 'New Input');
setNodes((nds) => [...nds, newNode]);
```

### 2. Edge Connection Middleware

```jsx
const connectionMiddleware = (params) => {
  // Add custom properties
  return {
    ...params,
    animated: true,
    style: { stroke: '#ff0072' },
  };
};

const onConnect = useCallback(
  (params) => {
    const enhancedParams = connectionMiddleware(params);
    setEdges((eds) => addEdge(enhancedParams, eds));
  },
  [setEdges]
);
```

### 3. Custom Hook for Flow Operations

```jsx
function useFlowOperations() {
  const { setNodes, setEdges, deleteElements } = useReactFlow();

  const addNode = useCallback((nodeData) => {
    const newNode = createNode(nodeData);
    setNodes((nds) => [...nds, newNode]);
  }, [setNodes]);

  const removeNode = useCallback((nodeId) => {
    deleteElements({ nodes: [{ id: nodeId }] });
  }, [deleteElements]);

  const duplicateNode = useCallback((nodeId) => {
    setNodes((nds) => {
      const node = nds.find((n) => n.id === nodeId);
      if (!node) return nds;
      
      const newNode = {
        ...node,
        id: `${node.id}-copy`,
        position: { x: node.position.x + 50, y: node.position.y + 50 },
      };
      
      return [...nds, newNode];
    });
  }, [setNodes]);

  return { addNode, removeNode, duplicateNode };
}
```

---

## Key Takeaways

1. **Performance**: Memoize components and callbacks
2. **Type Safety**: Use TypeScript for better developer experience
3. **State**: Prefer controlled components
4. **Accessibility**: Provide ARIA labels and keyboard navigation
5. **Error Handling**: Implement error boundaries
6. **Testing**: Test user interactions
7. **Security**: Sanitize and validate external data
8. **Organization**: Keep code modular and maintainable
9. **Optimization**: Use selective rendering for large flows
10. **Persistence**: Implement auto-save for better UX

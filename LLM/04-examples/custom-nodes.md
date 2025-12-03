# Custom Nodes Examples

## Simple Custom Node

Creating a basic custom node component.

```jsx
import { memo } from 'react';
import { Handle, Position } from '@xyflow/react';

// Custom node component
function CustomNode({ data, isConnectable }) {
  return (
    <div style={{
      padding: '10px 20px',
      borderRadius: '3px',
      background: '#fff',
      border: '1px solid #ddd',
      boxShadow: '0 2px 4px rgba(0,0,0,0.1)',
    }}>
      <Handle
        type="target"
        position={Position.Top}
        isConnectable={isConnectable}
      />
      <div>{data.label}</div>
      <Handle
        type="source"
        position={Position.Bottom}
        isConnectable={isConnectable}
      />
    </div>
  );
}

export default memo(CustomNode);
```

**Usage:**

```jsx
import { ReactFlow, useNodesState, useEdgesState } from '@xyflow/react';
import CustomNode from './CustomNode';

const nodeTypes = {
  custom: CustomNode,
};

const initialNodes = [
  {
    id: '1',
    type: 'custom',
    position: { x: 0, y: 0 },
    data: { label: 'Custom Node' },
  },
];

function Flow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);

  return (
    <ReactFlow
      nodes={nodes}
      edges={edges}
      onNodesChange={onNodesChange}
      onEdgesChange={onEdgesChange}
      nodeTypes={nodeTypes}
    />
  );
}
```

---

## Node with Multiple Handles

Node with multiple input and output handles.

```jsx
import { memo } from 'react';
import { Handle, Position } from '@xyflow/react';

function MultiHandleNode({ data }) {
  return (
    <div style={{
      padding: '20px',
      background: '#fff',
      border: '2px solid #1a192b',
      borderRadius: '8px',
      minWidth: '150px',
    }}>
      {/* Input handles on the left */}
      <Handle
        type="target"
        position={Position.Left}
        id="a"
        style={{ top: '30%' }}
      />
      <Handle
        type="target"
        position={Position.Left}
        id="b"
        style={{ top: '70%' }}
      />
      
      <div style={{ textAlign: 'center' }}>
        <strong>{data.label}</strong>
      </div>
      
      {/* Output handles on the right */}
      <Handle
        type="source"
        position={Position.Right}
        id="c"
        style={{ top: '30%' }}
      />
      <Handle
        type="source"
        position={Position.Right}
        id="d"
        style={{ top: '70%' }}
      />
    </div>
  );
}

export default memo(MultiHandleNode);
```

**Usage with specific handles:**

```jsx
const edges = [
  { id: 'e1-2', source: '1', sourceHandle: 'c', target: '2', targetHandle: 'a' },
  { id: 'e1-3', source: '1', sourceHandle: 'd', target: '3', targetHandle: 'b' },
];
```

---

## Interactive Node with State

Node with internal state and interactions.

```jsx
import { memo, useState } from 'react';
import { Handle, Position } from '@xyflow/react';

function InteractiveNode({ data, isConnectable }) {
  const [count, setCount] = useState(0);
  const [color, setColor] = useState('#fff');

  const handleClick = () => {
    setCount(count + 1);
    setColor(count % 2 === 0 ? '#ffeb3b' : '#fff');
  };

  return (
    <div style={{
      padding: '15px',
      background: color,
      border: '2px solid #333',
      borderRadius: '5px',
      transition: 'background 0.3s',
    }}>
      <Handle type="target" position={Position.Top} isConnectable={isConnectable} />
      
      <div>
        <div><strong>{data.label}</strong></div>
        <div>Count: {count}</div>
        <button onClick={handleClick} style={{ marginTop: '5px' }}>
          Click me
        </button>
      </div>
      
      <Handle type="source" position={Position.Bottom} isConnectable={isConnectable} />
    </div>
  );
}

export default memo(InteractiveNode);
```

---

## Node with Form Inputs

Node containing input fields.

```jsx
import { memo, useCallback } from 'react';
import { Handle, Position, useReactFlow } from '@xyflow/react';

function FormNode({ id, data }) {
  const { updateNodeData } = useReactFlow();

  const onChange = useCallback((evt) => {
    updateNodeData(id, { value: evt.target.value });
  }, [id, updateNodeData]);

  return (
    <div style={{
      padding: '15px',
      background: '#f7f7f7',
      border: '1px solid #ddd',
      borderRadius: '5px',
      minWidth: '200px',
    }}>
      <Handle type="target" position={Position.Top} />
      
      <div>
        <label>
          <strong>{data.label}</strong>
        </label>
        <input
          type="text"
          onChange={onChange}
          value={data.value || ''}
          style={{
            width: '100%',
            marginTop: '5px',
            padding: '5px',
          }}
        />
      </div>
      
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}

export default memo(FormNode);
```

---

## Node with Delete Button

Node with built-in delete functionality.

```jsx
import { memo, useCallback } from 'react';
import { Handle, Position, useReactFlow } from '@xyflow/react';

function DeletableNode({ id, data }) {
  const { deleteElements } = useReactFlow();

  const onDelete = useCallback(() => {
    deleteElements({ nodes: [{ id }] });
  }, [id, deleteElements]);

  return (
    <div style={{
      padding: '10px',
      background: '#fff',
      border: '1px solid #ddd',
      borderRadius: '3px',
      position: 'relative',
    }}>
      <Handle type="target" position={Position.Top} />
      
      <button
        onClick={onDelete}
        style={{
          position: 'absolute',
          right: '5px',
          top: '5px',
          border: 'none',
          background: '#ff6b6b',
          color: '#fff',
          borderRadius: '3px',
          cursor: 'pointer',
          padding: '2px 5px',
          fontSize: '12px',
        }}
      >
        ×
      </button>
      
      <div style={{ paddingRight: '20px' }}>
        {data.label}
      </div>
      
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}

export default memo(DeletableNode);
```

---

## Node with NodeToolbar

Using NodeToolbar for actions.

```jsx
import { memo } from 'react';
import { Handle, Position, NodeToolbar } from '@xyflow/react';

function ToolbarNode({ data, selected }) {
  return (
    <>
      <NodeToolbar isVisible={selected} position={Position.Top}>
        <button>Copy</button>
        <button>Delete</button>
        <button>Expand</button>
      </NodeToolbar>
      
      <div style={{
        padding: '10px 20px',
        background: '#fff',
        border: selected ? '2px solid #1a192b' : '1px solid #ddd',
        borderRadius: '3px',
      }}>
        <Handle type="target" position={Position.Top} />
        <div>{data.label}</div>
        <Handle type="source" position={Position.Bottom} />
      </div>
    </>
  );
}

export default memo(ToolbarNode);
```

---

## Resizable Node

Node that can be resized by the user.

```jsx
import { memo } from 'react';
import { Handle, Position, NodeResizer } from '@xyflow/react';

function ResizableNode({ data, selected }) {
  return (
    <>
      <NodeResizer
        color="#ff0071"
        isVisible={selected}
        minWidth={100}
        minHeight={50}
      />
      
      <div style={{
        padding: '10px',
        background: '#fff',
        border: '1px solid #ddd',
        borderRadius: '3px',
        height: '100%',
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'center',
      }}>
        <Handle type="target" position={Position.Top} />
        <div>{data.label}</div>
        <Handle type="source" position={Position.Bottom} />
      </div>
    </>
  );
}

export default memo(ResizableNode);
```

---

## Node with Custom Handle Styling

Custom styled handles.

```jsx
import { memo } from 'react';
import { Handle, Position } from '@xyflow/react';

const handleStyle = {
  width: '12px',
  height: '12px',
  borderRadius: '50%',
  background: '#784be8',
  border: '2px solid #fff',
};

function StyledHandleNode({ data }) {
  return (
    <div style={{
      padding: '20px',
      background: '#fff',
      border: '2px solid #784be8',
      borderRadius: '10px',
    }}>
      <Handle
        type="target"
        position={Position.Top}
        style={handleStyle}
      />
      
      <div style={{ textAlign: 'center' }}>
        <strong style={{ color: '#784be8' }}>{data.label}</strong>
      </div>
      
      <Handle
        type="source"
        position={Position.Bottom}
        style={handleStyle}
      />
    </div>
  );
}

export default memo(StyledHandleNode);
```

---

## Node Using useNodeId Hook

Access node ID inside custom node.

```jsx
import { memo } from 'react';
import { Handle, Position, useNodeId } from '@xyflow/react';

function NodeWithIdDisplay({ data }) {
  const nodeId = useNodeId();

  return (
    <div style={{
      padding: '10px',
      background: '#fff',
      border: '1px solid #ddd',
      borderRadius: '3px',
    }}>
      <Handle type="target" position={Position.Top} />
      
      <div>
        <div><strong>{data.label}</strong></div>
        <div style={{ fontSize: '10px', color: '#999' }}>ID: {nodeId}</div>
      </div>
      
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}

export default memo(NodeWithIdDisplay);
```

---

## Complete Example: Multiple Custom Node Types

```jsx
import { ReactFlow, useNodesState, useEdgesState, Controls } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

import CustomNode from './CustomNode';
import MultiHandleNode from './MultiHandleNode';
import InteractiveNode from './InteractiveNode';
import FormNode from './FormNode';

const nodeTypes = {
  custom: CustomNode,
  multiHandle: MultiHandleNode,
  interactive: InteractiveNode,
  form: FormNode,
};

const initialNodes = [
  {
    id: '1',
    type: 'custom',
    position: { x: 0, y: 0 },
    data: { label: 'Custom Node' },
  },
  {
    id: '2',
    type: 'multiHandle',
    position: { x: 200, y: 0 },
    data: { label: 'Multi Handle' },
  },
  {
    id: '3',
    type: 'interactive',
    position: { x: 0, y: 150 },
    data: { label: 'Interactive Node' },
  },
  {
    id: '4',
    type: 'form',
    position: { x: 200, y: 150 },
    data: { label: 'Form Node', value: '' },
  },
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2' },
  { id: 'e3-4', source: '3', target: '4' },
];

function CustomNodesFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        nodeTypes={nodeTypes}
        fitView
      >
        <Controls />
      </ReactFlow>
    </div>
  );
}

export default CustomNodesFlow;
```

---

## Key Points

1. **Use memo**: Wrap custom nodes with `memo` to prevent unnecessary re-renders
2. **Handle positioning**: Use `Position` enum for handle placement
3. **isConnectable**: Pass through to handles to respect connection settings
4. **Multiple handles**: Use unique `id` prop for each handle
5. **Node updates**: Use `useReactFlow().updateNodeData()` to update node data
6. **Delete nodes**: Use `useReactFlow().deleteElements()` for programmatic deletion
7. **Node selection**: Access `selected` prop to show different UI when selected
8. **NodeResizer**: Add resizing capability with `NodeResizer` component
9. **NodeToolbar**: Add contextual toolbar with `NodeToolbar` component
10. **useNodeId**: Access current node ID inside node component

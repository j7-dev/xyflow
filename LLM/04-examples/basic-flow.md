# Basic Flow Example

## Simple Flow Setup

This is the most basic ReactFlow implementation.

```jsx
import { useCallback } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  addEdge,
  Controls,
  MiniMap,
  Background,
  BackgroundVariant,
} from '@xyflow/react';

import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  { id: '2', position: { x: 0, y: 100 }, data: { label: 'Node 2' } },
  { id: '3', position: { x: 200, y: 50 }, data: { label: 'Node 3' } },
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2' },
  { id: 'e2-3', source: '2', target: '3', animated: true },
];

function BasicFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  const onConnect = useCallback(
    (params) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        fitView
      >
        <Controls />
        <MiniMap />
        <Background variant={BackgroundVariant.Dots} />
      </ReactFlow>
    </div>
  );
}

export default BasicFlow;
```

---

## Flow with Node Types

Using different built-in node types.

```jsx
import { ReactFlow, useNodesState, useEdgesState } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  {
    id: '1',
    type: 'input',  // Input node (only outputs)
    position: { x: 0, y: 0 },
    data: { label: 'Input Node' },
  },
  {
    id: '2',
    type: 'default',  // Default node
    position: { x: 0, y: 100 },
    data: { label: 'Default Node' },
  },
  {
    id: '3',
    type: 'output',  // Output node (only inputs)
    position: { x: 0, y: 200 },
    data: { label: 'Output Node' },
  },
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2' },
  { id: 'e2-3', source: '2', target: '3' },
];

function NodeTypesFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      />
    </div>
  );
}

export default NodeTypesFlow;
```

---

## Flow with Edge Types

Using different built-in edge types.

```jsx
import { ReactFlow, useNodesState, useEdgesState, MarkerType } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Start' } },
  { id: '2', position: { x: 200, y: 0 }, data: { label: 'Bezier' } },
  { id: '3', position: { x: 400, y: 0 }, data: { label: 'Step' } },
  { id: '4', position: { x: 600, y: 0 }, data: { label: 'Smooth Step' } },
  { id: '5', position: { x: 800, y: 0 }, data: { label: 'Straight' } },
];

const initialEdges = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    type: 'default',  // Bezier (default)
    label: 'bezier',
  },
  {
    id: 'e2-3',
    source: '2',
    target: '3',
    type: 'step',
    label: 'step',
  },
  {
    id: 'e3-4',
    source: '3',
    target: '4',
    type: 'smoothstep',
    label: 'smooth step',
  },
  {
    id: 'e4-5',
    source: '4',
    target: '5',
    type: 'straight',
    label: 'straight',
    markerEnd: {
      type: MarkerType.ArrowClosed,
    },
  },
];

function EdgeTypesFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      />
    </div>
  );
}

export default EdgeTypesFlow;
```

---

## Flow with Styled Nodes and Edges

Custom styling for nodes and edges.

```jsx
import { ReactFlow, useNodesState, useEdgesState, MarkerType } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  {
    id: '1',
    position: { x: 0, y: 0 },
    data: { label: 'Custom Styled Node' },
    style: {
      background: '#D6D5E6',
      color: '#333',
      border: '1px solid #222138',
      width: 180,
      fontSize: 14,
      fontWeight: 'bold',
    },
  },
  {
    id: '2',
    position: { x: 0, y: 150 },
    data: { label: 'Another Node' },
    style: {
      background: '#6865A5',
      color: '#fff',
      border: '2px solid #4A4875',
      borderRadius: 15,
      padding: 20,
    },
  },
];

const initialEdges = [
  {
    id: 'e1-2',
    source: '1',
    target: '2',
    type: 'smoothstep',
    animated: true,
    style: { stroke: '#6865A5', strokeWidth: 3 },
    markerEnd: {
      type: MarkerType.ArrowClosed,
      color: '#6865A5',
    },
    label: 'Custom Edge',
    labelStyle: { fill: '#6865A5', fontWeight: 700 },
  },
];

function StyledFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      />
    </div>
  );
}

export default StyledFlow;
```

---

## Flow with Dynamic Node Addition

Add and remove nodes dynamically.

```jsx
import { useState, useCallback } from 'react';
import { ReactFlow, useNodesState, useEdgesState, addEdge, Panel } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

let id = 0;
const getId = () => `node_${id++}`;

function DynamicFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState([]);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);

  const onConnect = useCallback(
    (params) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  const addNode = useCallback(() => {
    const newNode = {
      id: getId(),
      position: {
        x: Math.random() * 500,
        y: Math.random() * 500,
      },
      data: { label: `Node ${id}` },
    };
    setNodes((nds) => [...nds, newNode]);
  }, [setNodes]);

  const removeNode = useCallback(() => {
    setNodes((nds) => nds.slice(0, -1));
  }, [setNodes]);

  const clearAll = useCallback(() => {
    setNodes([]);
    setEdges([]);
  }, [setNodes, setEdges]);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        fitView
      >
        <Panel position="top-left">
          <button onClick={addNode}>Add Node</button>
          <button onClick={removeNode}>Remove Node</button>
          <button onClick={clearAll}>Clear All</button>
        </Panel>
      </ReactFlow>
    </div>
  );
}

export default DynamicFlow;
```

---

## Flow with Snap to Grid

Snap nodes to a grid when dragging.

```jsx
import { useCallback } from 'react';
import { ReactFlow, useNodesState, useEdgesState, addEdge, Background } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Snap to Grid' } },
  { id: '2', position: { x: 0, y: 100 }, data: { label: 'Node 2' } },
];

const initialEdges = [{ id: 'e1-2', source: '1', target: '2' }];

function SnapToGridFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  const onConnect = useCallback(
    (params) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        snapToGrid={true}
        snapGrid={[15, 15]}
        fitView
      >
        <Background gap={15} />
      </ReactFlow>
    </div>
  );
}

export default SnapToGridFlow;
```

---

## Flow with Event Handlers

Handling various events.

```jsx
import { useCallback } from 'react';
import { ReactFlow, useNodesState, useEdgesState, addEdge } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Click me!' } },
  { id: '2', position: { x: 0, y: 100 }, data: { label: 'Or me!' } },
];

const initialEdges = [{ id: 'e1-2', source: '1', target: '2' }];

function EventHandlingFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);

  const onConnect = useCallback(
    (params) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  const onNodeClick = useCallback((event, node) => {
    console.log('Node clicked:', node);
  }, []);

  const onNodeDoubleClick = useCallback((event, node) => {
    console.log('Node double clicked:', node);
  }, []);

  const onEdgeClick = useCallback((event, edge) => {
    console.log('Edge clicked:', edge);
  }, []);

  const onPaneClick = useCallback((event) => {
    console.log('Pane clicked');
  }, []);

  const onSelectionChange = useCallback((elements) => {
    console.log('Selection changed:', elements);
  }, []);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        onNodeClick={onNodeClick}
        onNodeDoubleClick={onNodeDoubleClick}
        onEdgeClick={onEdgeClick}
        onPaneClick={onPaneClick}
        onSelectionChange={onSelectionChange}
        fitView
      />
    </div>
  );
}

export default EventHandlingFlow;
```

---

## Key Concepts

1. **Always import CSS**: `import '@xyflow/react/dist/style.css';`
2. **Container dimensions**: ReactFlow needs a parent with defined width and height
3. **State management**: Use `useNodesState` and `useEdgesState` for controlled components
4. **Connections**: Handle `onConnect` to allow users to create edges
5. **Change handlers**: Pass `onNodesChange` and `onEdgesChange` to enable interactions
6. **Fit view**: Use `fitView` prop to automatically zoom to show all nodes

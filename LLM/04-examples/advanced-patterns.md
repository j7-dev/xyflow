# Advanced Patterns Examples

## Nested Nodes (Sub-flows)

Creating parent-child node relationships.

```jsx
import { ReactFlow, useNodesState, useEdgesState } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  {
    id: 'parent-1',
    position: { x: 0, y: 0 },
    data: { label: 'Parent Node' },
    style: {
      width: 400,
      height: 300,
      background: 'rgba(240, 240, 240, 0.5)',
      border: '2px dashed #ddd',
    },
  },
  {
    id: 'child-1',
    position: { x: 50, y: 50 },
    data: { label: 'Child 1' },
    parentId: 'parent-1',
    extent: 'parent', // Constrain to parent
  },
  {
    id: 'child-2',
    position: { x: 200, y: 50 },
    data: { label: 'Child 2' },
    parentId: 'parent-1',
    extent: 'parent',
  },
  {
    id: 'child-3',
    position: { x: 125, y: 150 },
    data: { label: 'Child 3' },
    parentId: 'parent-1',
    extent: 'parent',
  },
];

const initialEdges = [
  { id: 'e1-2', source: 'child-1', target: 'child-2' },
  { id: 'e1-3', source: 'child-1', target: 'child-3' },
  { id: 'e2-3', source: 'child-2', target: 'child-3' },
];

function NestedNodesFlow() {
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

export default NestedNodesFlow;
```

---

## Validation Flow

Validate connections before allowing them.

```jsx
import { useCallback } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  addEdge,
  getIncomers,
  getOutgoers,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', type: 'input', position: { x: 0, y: 0 }, data: { label: 'Source' } },
  { id: '2', position: { x: 0, y: 100 }, data: { label: 'Process' } },
  { id: '3', type: 'output', position: { x: 0, y: 200 }, data: { label: 'Target' } },
];

function ValidationFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);

  const isValidConnection = useCallback(
    (connection) => {
      // Prevent self-connections
      if (connection.source === connection.target) {
        return false;
      }

      // Prevent duplicate connections
      const exists = edges.some(
        (edge) =>
          edge.source === connection.source &&
          edge.target === connection.target
      );
      if (exists) return false;

      // Prevent cycles
      const sourceNode = nodes.find((n) => n.id === connection.source);
      const targetNode = nodes.find((n) => n.id === connection.target);
      
      const hasCycle = (node, visited = new Set()) => {
        if (visited.has(node.id)) return true;
        visited.add(node.id);
        
        const outgoers = getOutgoers(node, nodes, edges);
        for (const outgoer of outgoers) {
          if (outgoer.id === connection.source) return true;
          if (hasCycle(outgoer, visited)) return true;
        }
        
        return false;
      };

      return !hasCycle(targetNode);
    },
    [nodes, edges]
  );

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
        isValidConnection={isValidConnection}
        fitView
      />
    </div>
  );
}

export default ValidationFlow;
```

---

## Auto-Layout (Dagre)

Automatic node positioning using dagre library.

```jsx
import { useCallback } from 'react';
import dagre from 'dagre';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  Panel,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const dagreGraph = new dagre.graphlib.Graph();
dagreGraph.setDefaultEdgeLabel(() => ({}));

const nodeWidth = 172;
const nodeHeight = 36;

const getLayoutedElements = (nodes, edges, direction = 'TB') => {
  const isHorizontal = direction === 'LR';
  dagreGraph.setGraph({ rankdir: direction });

  nodes.forEach((node) => {
    dagreGraph.setNode(node.id, { width: nodeWidth, height: nodeHeight });
  });

  edges.forEach((edge) => {
    dagreGraph.setEdge(edge.source, edge.target);
  });

  dagre.layout(dagreGraph);

  nodes.forEach((node) => {
    const nodeWithPosition = dagreGraph.node(node.id);
    node.targetPosition = isHorizontal ? 'left' : 'top';
    node.sourcePosition = isHorizontal ? 'right' : 'bottom';
    node.position = {
      x: nodeWithPosition.x - nodeWidth / 2,
      y: nodeWithPosition.y - nodeHeight / 2,
    };

    return node;
  });

  return { nodes, edges };
};

const initialNodes = [
  { id: '1', data: { label: 'Node 1' } },
  { id: '2', data: { label: 'Node 2' } },
  { id: '3', data: { label: 'Node 3' } },
  { id: '4', data: { label: 'Node 4' } },
  { id: '5', data: { label: 'Node 5' } },
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2' },
  { id: 'e1-3', source: '1', target: '3' },
  { id: 'e2-4', source: '2', target: '4' },
  { id: 'e3-4', source: '3', target: '4' },
  { id: 'e4-5', source: '4', target: '5' },
];

const { nodes: layoutedNodes, edges: layoutedEdges } = getLayoutedElements(
  initialNodes,
  initialEdges
);

function AutoLayoutFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(layoutedNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(layoutedEdges);

  const onLayout = useCallback(
    (direction) => {
      const { nodes: layoutedNodes, edges: layoutedEdges } = getLayoutedElements(
        nodes,
        edges,
        direction
      );

      setNodes([...layoutedNodes]);
      setEdges([...layoutedEdges]);
    },
    [nodes, edges, setNodes, setEdges]
  );

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      >
        <Panel position="top-right">
          <button onClick={() => onLayout('TB')}>Vertical Layout</button>
          <button onClick={() => onLayout('LR')}>Horizontal Layout</button>
        </Panel>
      </ReactFlow>
    </div>
  );
}

export default AutoLayoutFlow;
```

---

## Computing Flow Results

Data flow through connected nodes.

```jsx
import { memo, useEffect } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  useNodesData,
  useReactFlow,
  Handle,
  Position,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const ComputeNode = memo(({ id, data }) => {
  const { updateNodeData } = useReactFlow();
  const connectedNodes = useNodesData(data.inputs || []);

  useEffect(() => {
    // Compute sum of inputs
    const sum = connectedNodes.reduce((acc, node) => {
      return acc + (node?.data?.value || 0);
    }, 0);
    
    updateNodeData(id, { value: sum });
  }, [connectedNodes, id, updateNodeData]);

  return (
    <div style={{ padding: '10px', background: '#fff', border: '1px solid #ddd' }}>
      <Handle type="target" position={Position.Top} />
      <div>
        <div><strong>{data.label}</strong></div>
        <div>Value: {data.value || 0}</div>
      </div>
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
});

ComputeNode.displayName = 'ComputeNode';

const InputNode = memo(({ id, data }) => {
  const { updateNodeData } = useReactFlow();

  const onChange = (evt) => {
    updateNodeData(id, { value: parseInt(evt.target.value) || 0 });
  };

  return (
    <div style={{ padding: '10px', background: '#fff', border: '1px solid #ddd' }}>
      <div><strong>{data.label}</strong></div>
      <input
        type="number"
        value={data.value || 0}
        onChange={onChange}
        style={{ width: '50px' }}
      />
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
});

InputNode.displayName = 'InputNode';

const nodeTypes = {
  input: InputNode,
  compute: ComputeNode,
};

const initialNodes = [
  {
    id: '1',
    type: 'input',
    position: { x: 0, y: 0 },
    data: { label: 'Input A', value: 5 },
  },
  {
    id: '2',
    type: 'input',
    position: { x: 150, y: 0 },
    data: { label: 'Input B', value: 3 },
  },
  {
    id: '3',
    type: 'compute',
    position: { x: 75, y: 150 },
    data: { label: 'Sum', value: 0, inputs: ['1', '2'] },
  },
];

const initialEdges = [
  { id: 'e1-3', source: '1', target: '3' },
  { id: 'e2-3', source: '2', target: '3' },
];

function ComputeFlow() {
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
      />
    </div>
  );
}

export default ComputeFlow;
```

---

## Dynamic Edge Types

Change edge type based on conditions.

```jsx
import { useCallback, useState } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  Panel,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  { id: '2', position: { x: 200, y: 0 }, data: { label: 'Node 2' } },
  { id: '3', position: { x: 400, y: 0 }, data: { label: 'Node 3' } },
];

const initialEdges = [
  { id: 'e1-2', source: '1', target: '2', type: 'default' },
  { id: 'e2-3', source: '2', target: '3', type: 'default' },
];

function DynamicEdgeTypeFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
  const [edgeType, setEdgeType] = useState('default');

  const changeEdgeType = useCallback(
    (type) => {
      setEdgeType(type);
      setEdges((eds) =>
        eds.map((edge) => ({
          ...edge,
          type,
        }))
      );
    },
    [setEdges]
  );

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      >
        <Panel position="top-right">
          <button onClick={() => changeEdgeType('default')}>Bezier</button>
          <button onClick={() => changeEdgeType('straight')}>Straight</button>
          <button onClick={() => changeEdgeType('step')}>Step</button>
          <button onClick={() => changeEdgeType('smoothstep')}>Smooth Step</button>
        </Panel>
      </ReactFlow>
    </div>
  );
}

export default DynamicEdgeTypeFlow;
```

---

## Undo/Redo Functionality

Implement undo/redo for node and edge changes.

```jsx
import { useState, useCallback } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  addEdge,
  Panel,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

function UndoRedoFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState([
    { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  ]);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);
  
  const [past, setPast] = useState([]);
  const [future, setFuture] = useState([]);

  const takeSnapshot = useCallback(() => {
    setPast((past) => [
      ...past,
      {
        nodes: nodes.map((n) => ({ ...n })),
        edges: edges.map((e) => ({ ...e })),
      },
    ]);
    setFuture([]);
  }, [nodes, edges]);

  const onConnect = useCallback(
    (params) => {
      takeSnapshot();
      setEdges((eds) => addEdge(params, eds));
    },
    [setEdges, takeSnapshot]
  );

  const undo = useCallback(() => {
    if (past.length === 0) return;

    const previous = past[past.length - 1];
    const newPast = past.slice(0, past.length - 1);

    setPast(newPast);
    setFuture([{ nodes, edges }, ...future]);
    setNodes(previous.nodes);
    setEdges(previous.edges);
  }, [past, future, nodes, edges, setNodes, setEdges]);

  const redo = useCallback(() => {
    if (future.length === 0) return;

    const next = future[0];
    const newFuture = future.slice(1);

    setFuture(newFuture);
    setPast([...past, { nodes, edges }]);
    setNodes(next.nodes);
    setEdges(next.edges);
  }, [past, future, nodes, edges, setNodes, setEdges]);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={(changes) => {
          takeSnapshot();
          onNodesChange(changes);
        }}
        onEdgesChange={(changes) => {
          takeSnapshot();
          onEdgesChange(changes);
        }}
        onConnect={onConnect}
        fitView
      >
        <Panel position="top-right">
          <button onClick={undo} disabled={past.length === 0}>
            Undo
          </button>
          <button onClick={redo} disabled={future.length === 0}>
            Redo
          </button>
        </Panel>
      </ReactFlow>
    </div>
  );
}

export default UndoRedoFlow;
```

---

## Key Advanced Concepts

1. **Nested Nodes**: Use `parentId` and `extent: 'parent'` for sub-flows
2. **Validation**: Implement `isValidConnection` to validate connections
3. **Auto-Layout**: Use libraries like `dagre` for automatic positioning
4. **Data Flow**: Use `useNodesData` to create computed nodes
5. **Dynamic Types**: Change node/edge types dynamically
6. **State Management**: Implement undo/redo with history tracking
7. **Graph Traversal**: Use `getIncomers` and `getOutgoers` for graph algorithms
8. **Performance**: Use `onlyRenderVisibleElements` for large graphs

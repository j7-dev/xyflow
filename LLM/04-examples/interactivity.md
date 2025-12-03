# Interactive Features Examples

## Drag and Drop from Sidebar

Adding nodes by dragging from a sidebar.

```jsx
import { useState, useRef, useCallback } from 'react';
import {
  ReactFlow,
  ReactFlowProvider,
  useNodesState,
  useEdgesState,
  useReactFlow,
  Controls,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [];

let id = 0;
const getId = () => `dndnode_${id++}`;

const Sidebar = () => {
  const onDragStart = (event, nodeType) => {
    event.dataTransfer.setData('application/reactflow', nodeType);
    event.dataTransfer.effectAllowed = 'move';
  };

  return (
    <aside style={{
      padding: '15px',
      borderRight: '1px solid #ddd',
      background: '#f7f7f7',
    }}>
      <div>Drag nodes to canvas:</div>
      <div
        onDragStart={(event) => onDragStart(event, 'default')}
        draggable
        style={{
          padding: '10px',
          margin: '10px 0',
          background: '#1a192b',
          color: '#fff',
          cursor: 'grab',
        }}
      >
        Default Node
      </div>
      <div
        onDragStart={(event) => onDragStart(event, 'input')}
        draggable
        style={{
          padding: '10px',
          margin: '10px 0',
          background: '#6865FF',
          color: '#fff',
          cursor: 'grab',
        }}
      >
        Input Node
      </div>
      <div
        onDragStart={(event) => onDragStart(event, 'output')}
        draggable
        style={{
          padding: '10px',
          margin: '10px 0',
          background: '#FF6B6B',
          color: '#fff',
          cursor: 'grab',
        }}
      >
        Output Node
      </div>
    </aside>
  );
};

const DnDFlow = () => {
  const reactFlowWrapper = useRef(null);
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);
  const { screenToFlowPosition } = useReactFlow();

  const onDragOver = useCallback((event) => {
    event.preventDefault();
    event.dataTransfer.dropEffect = 'move';
  }, []);

  const onDrop = useCallback(
    (event) => {
      event.preventDefault();

      const type = event.dataTransfer.getData('application/reactflow');
      
      const position = screenToFlowPosition({
        x: event.clientX,
        y: event.clientY,
      });
      
      const newNode = {
        id: getId(),
        type,
        position,
        data: { label: `${type} node` },
      };

      setNodes((nds) => nds.concat(newNode));
    },
    [screenToFlowPosition, setNodes]
  );

  return (
    <div style={{ display: 'flex', height: '100vh' }}>
      <Sidebar />
      <div style={{ flexGrow: 1 }} ref={reactFlowWrapper}>
        <ReactFlow
          nodes={nodes}
          edges={edges}
          onNodesChange={onNodesChange}
          onEdgesChange={onEdgesChange}
          onDrop={onDrop}
          onDragOver={onDragOver}
          fitView
        >
          <Controls />
        </ReactFlow>
      </div>
    </div>
  );
};

export default () => (
  <ReactFlowProvider>
    <DnDFlow />
  </ReactFlowProvider>
);
```

---

## Context Menu

Right-click context menu for nodes and pane.

```jsx
import { useState, useCallback } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  useReactFlow,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const ContextMenu = ({ id, top, left, right, bottom, onClose, onDelete, onDuplicate }) => (
  <div
    style={{
      position: 'absolute',
      top,
      left,
      right,
      bottom,
      background: '#fff',
      boxShadow: '0 2px 10px rgba(0,0,0,0.2)',
      borderRadius: '4px',
      padding: '5px',
      zIndex: 10,
    }}
  >
    <button
      onClick={onDuplicate}
      style={{ display: 'block', width: '100%', padding: '5px', border: 'none', background: 'none', textAlign: 'left', cursor: 'pointer' }}
    >
      Duplicate
    </button>
    <button
      onClick={onDelete}
      style={{ display: 'block', width: '100%', padding: '5px', border: 'none', background: 'none', textAlign: 'left', cursor: 'pointer', color: 'red' }}
    >
      Delete
    </button>
  </div>
);

function ContextMenuFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState([
    { id: '1', position: { x: 0, y: 0 }, data: { label: 'Right-click me!' } },
  ]);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);
  const [menu, setMenu] = useState(null);
  const { deleteElements } = useReactFlow();

  const onNodeContextMenu = useCallback(
    (event, node) => {
      event.preventDefault();
      setMenu({
        id: node.id,
        top: event.clientY,
        left: event.clientX,
      });
    },
    [setMenu]
  );

  const onPaneClick = useCallback(() => setMenu(null), [setMenu]);

  const onDelete = useCallback(() => {
    deleteElements({ nodes: [{ id: menu.id }] });
    setMenu(null);
  }, [menu, deleteElements]);

  const onDuplicate = useCallback(() => {
    const node = nodes.find((n) => n.id === menu.id);
    const newNode = {
      ...node,
      id: `${node.id}-copy`,
      position: { x: node.position.x + 50, y: node.position.y + 50 },
    };
    setNodes((nds) => [...nds, newNode]);
    setMenu(null);
  }, [menu, nodes, setNodes]);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onNodeContextMenu={onNodeContextMenu}
        onPaneClick={onPaneClick}
        fitView
      />
      {menu && (
        <ContextMenu
          onClick={onPaneClick}
          {...menu}
          onClose={() => setMenu(null)}
          onDelete={onDelete}
          onDuplicate={onDuplicate}
        />
      )}
    </div>
  );
}

export default ContextMenuFlow;
```

---

## Save and Restore Flow

Save and load flow state.

```jsx
import { useCallback } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  addEdge,
  useReactFlow,
  Panel,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
];

function SaveRestoreFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);
  const { toObject, setViewport } = useReactFlow();

  const onConnect = useCallback(
    (params) => setEdges((eds) => addEdge(params, eds)),
    [setEdges]
  );

  const onSave = useCallback(() => {
    const flow = toObject();
    localStorage.setItem('flow', JSON.stringify(flow));
    alert('Flow saved!');
  }, [toObject]);

  const onRestore = useCallback(() => {
    const restoreFlow = async () => {
      const flowString = localStorage.getItem('flow');
      if (flowString) {
        const flow = JSON.parse(flowString);
        setNodes(flow.nodes || []);
        setEdges(flow.edges || []);
        if (flow.viewport) {
          setViewport(flow.viewport);
        }
      }
    };
    restoreFlow();
  }, [setNodes, setEdges, setViewport]);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
      >
        <Panel position="top-right">
          <button onClick={onSave}>Save</button>
          <button onClick={onRestore}>Restore</button>
        </Panel>
      </ReactFlow>
    </div>
  );
}

export default SaveRestoreFlow;
```

---

## Selection and Bulk Operations

Select multiple nodes and perform operations.

```jsx
import { useCallback } from 'react';
import {
  ReactFlow,
  useNodesState,
  useEdgesState,
  useReactFlow,
  Panel,
} from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
  { id: '2', position: { x: 0, y: 100 }, data: { label: 'Node 2' } },
  { id: '3', position: { x: 200, y: 0 }, data: { label: 'Node 3' } },
];

function BulkOperationsFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);
  const { deleteElements } = useReactFlow();

  const deleteSelected = useCallback(() => {
    const selectedNodes = nodes.filter((node) => node.selected);
    const selectedEdges = edges.filter((edge) => edge.selected);
    deleteElements({ nodes: selectedNodes, edges: selectedEdges });
  }, [nodes, edges, deleteElements]);

  const changeColor = useCallback(() => {
    setNodes((nds) =>
      nds.map((node) => {
        if (node.selected) {
          return {
            ...node,
            style: { ...node.style, background: '#FF6B6B', color: '#fff' },
          };
        }
        return node;
      })
    );
  }, [setNodes]);

  const alignHorizontally = useCallback(() => {
    const selectedNodes = nodes.filter((node) => node.selected);
    if (selectedNodes.length < 2) return;

    const avgY = selectedNodes.reduce((acc, node) => acc + node.position.y, 0) / selectedNodes.length;

    setNodes((nds) =>
      nds.map((node) => {
        if (node.selected) {
          return { ...node, position: { ...node.position, y: avgY } };
        }
        return node;
      })
    );
  }, [nodes, setNodes]);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        selectionOnDrag
        fitView
      >
        <Panel position="top-right">
          <div>
            <button onClick={deleteSelected}>Delete Selected</button>
            <button onClick={changeColor}>Change Color</button>
            <button onClick={alignHorizontally}>Align Horizontally</button>
          </div>
        </Panel>
      </ReactFlow>
    </div>
  );
}

export default BulkOperationsFlow;
```

---

## Minimap with Custom Node Colors

Minimap with colored nodes based on type.

```jsx
import { ReactFlow, useNodesState, useEdgesState, MiniMap, Controls } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', type: 'input', position: { x: 0, y: 0 }, data: { label: 'Input' } },
  { id: '2', type: 'default', position: { x: 0, y: 100 }, data: { label: 'Process' } },
  { id: '3', type: 'output', position: { x: 0, y: 200 }, data: { label: 'Output' } },
];

function MinimapFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState([]);

  const nodeColor = (node) => {
    switch (node.type) {
      case 'input':
        return '#6865FF';
      case 'output':
        return '#FF6B6B';
      default:
        return '#1a192b';
    }
  };

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      >
        <MiniMap nodeColor={nodeColor} zoomable pannable />
        <Controls />
      </ReactFlow>
    </div>
  );
}

export default MinimapFlow;
```

---

## Zoom and Pan Controls

Custom zoom and pan controls.

```jsx
import { ReactFlowProvider, ReactFlow, useNodesState, useReactFlow, Panel } from '@xyflow/react';
import '@xyflow/react/dist/style.css';

const initialNodes = [
  { id: '1', position: { x: 0, y: 0 }, data: { label: 'Node 1' } },
];

function ControlsPanel() {
  const { zoomIn, zoomOut, setCenter, fitView } = useReactFlow();

  return (
    <Panel position="top-left">
      <button onClick={() => zoomIn()}>Zoom In</button>
      <button onClick={() => zoomOut()}>Zoom Out</button>
      <button onClick={() => setCenter(0, 0, { zoom: 1, duration: 800 })}>Center</button>
      <button onClick={() => fitView({ padding: 0.2, duration: 800 })}>Fit View</button>
    </Panel>
  );
}

function ZoomPanFlow() {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);

  return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow nodes={nodes} onNodesChange={onNodesChange}>
        <ControlsPanel />
      </ReactFlow>
    </div>
  );
}

export default () => (
  <ReactFlowProvider>
    <ZoomPanFlow />
  </ReactFlowProvider>
);
```

---

## Node with Connection Limit

Limit the number of connections to a handle.

```jsx
import { memo, useCallback } from 'react';
import { Handle, Position, useHandleConnections } from '@xyflow/react';

function LimitedConnectionNode({ id, data }) {
  const connections = useHandleConnections({
    type: 'target',
    id: 'input',
  });

  const maxConnections = 3;
  const isConnectable = connections.length < maxConnections;

  return (
    <div style={{ padding: '10px', background: '#fff', border: '1px solid #ddd' }}>
      <Handle
        type="target"
        position={Position.Top}
        id="input"
        isConnectable={isConnectable}
      />
      <div>{data.label}</div>
      <div style={{ fontSize: '10px', color: '#999' }}>
        Connections: {connections.length}/{maxConnections}
      </div>
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}

export default memo(LimitedConnectionNode);
```

---

## Key Points

1. **Drag and Drop**: Use `screenToFlowPosition` to convert screen coordinates to flow coordinates
2. **Context Menu**: Use `onNodeContextMenu` and `onPaneContextMenu` events
3. **Save/Restore**: Use `toObject()` to serialize the flow state
4. **Bulk Operations**: Filter nodes/edges by `selected` property
5. **Custom Controls**: Access ReactFlow instance with `useReactFlow` hook
6. **Connection Limits**: Use `useHandleConnections` to count connections
7. **Event Handling**: Use various event handlers for interactivity
8. **ReactFlowProvider**: Wrap components that need access to ReactFlow instance outside the flow

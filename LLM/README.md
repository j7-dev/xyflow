# ReactFlow (xyflow) - LLM Documentation

This directory contains structured documentation for ReactFlow (also known as xyflow) designed specifically for Large Language Models (LLMs) to understand and reference when helping developers build node-based UIs.

## 📁 Directory Structure

```
LLM/
├── README.md                          # This file - overview and navigation guide
├── 01-quick-start.md                  # Getting started and basic concepts
├── 02-core-concepts.md                # Core concepts and architecture
├── 03-api-reference/                  # Complete API reference
│   ├── components.md                  # Core and UI components
│   ├── hooks.md                       # React hooks reference
│   ├── types.md                       # TypeScript types and interfaces
│   └── utils.md                       # Utility functions
├── 04-examples/                       # Practical code examples
│   ├── basic-flow.md                  # Basic flow setup
│   ├── custom-nodes.md                # Creating custom nodes
│   ├── custom-edges.md                # Creating custom edges
│   ├── interactivity.md               # Interactive features
│   └── advanced-patterns.md           # Advanced usage patterns
├── 05-best-practices.md               # Best practices and patterns
└── 06-troubleshooting.md              # Common issues and solutions
```

## 🎯 Purpose

This documentation is optimized for:
- Quick reference by LLMs during code generation
- Understanding ReactFlow architecture and patterns
- Finding correct API usage and type definitions
- Learning from practical examples
- Troubleshooting common issues

## 🚀 Quick Navigation

### For Basic Setup
Start with: `01-quick-start.md` → `04-examples/basic-flow.md`

### For API Reference
See: `03-api-reference/` directory (components, hooks, types, utils)

### For Custom Components
See: `04-examples/custom-nodes.md` and `04-examples/custom-edges.md`

### For Advanced Features
See: `04-examples/advanced-patterns.md` → `05-best-practices.md`

### For Issues
See: `06-troubleshooting.md`

## 📖 About ReactFlow

ReactFlow is a powerful library for building node-based UIs with React. It provides:
- Drag and drop node positioning
- Edge connections between nodes
- Zoom and pan capabilities
- Custom node and edge types
- Mini-map and controls
- TypeScript support
- Extensive customization options

**Package Name**: `@xyflow/react` (v12.x) or `reactflow` (v11.x)
**Website**: https://reactflow.dev/
**Repository**: https://github.com/xyflow/xyflow

## 🔑 Key Concepts

1. **Nodes**: Elements in the flow that can be connected
2. **Edges**: Connections between nodes
3. **ReactFlow Component**: Main component that renders the flow
4. **State Management**: Controlled or uncontrolled node/edge state
5. **Hooks**: React hooks for accessing and manipulating flow state
6. **Custom Components**: Custom node and edge implementations

## 📝 How to Use This Documentation

When helping developers with ReactFlow:

1. **Understand the requirement** - What are they trying to build?
2. **Check quick start** - For basic setup and installation
3. **Reference API docs** - For specific component/hook usage
4. **Use examples** - For implementation patterns
5. **Apply best practices** - For production-ready code
6. **Troubleshoot** - For common issues

## 🔄 Version Note

This documentation primarily covers ReactFlow v12 (`@xyflow/react`). For v11 (`reactflow`), most concepts apply but some API differences exist.

# React

---
tags: [概念, 前端, React]
---

## 一句话定义

React 是一个用于构建用户界面的 JavaScript 库，它的核心思想是用组件描述界面，并通过状态变化驱动视图更新。

## 为什么重要

现代前端应用通常不再是少量静态页面，而是包含复杂交互、状态变化、接口请求和组件复用的应用。React 通过组件化把界面拆成可复用的小单元，让开发者可以围绕数据和状态组织页面。

React 的价值不只是“写组件”，更重要的是建立一种思维方式：界面是状态的函数。也就是说，同一份状态应该对应同一种 UI，当状态变化时，React 负责重新计算并更新界面。

## 核心概念

组件是 React 的基本组织单位。一个组件通常接收 props，维护或使用 state，并返回一段 UI 描述。

props 是父组件传给子组件的数据。props 应该被视为只读，子组件不应该直接修改 props。

state 是组件内部或应用层维护的状态。状态变化会触发组件重新渲染。

JSX 是 JavaScript 的语法扩展，用来在代码中描述 UI。它看起来像 HTML，但本质上仍然会被转换成 JavaScript 表达式。

Hooks 是函数组件中使用状态、副作用和其他 React 能力的方式。常见 Hooks 包括 `useState`、`useEffect`、`useMemo`、`useCallback` 和 `useRef`。

## 示例

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      点击次数：{count}
    </button>
  );
}
```

这个组件用 `useState` 保存计数状态。点击按钮时状态改变，React 重新渲染组件，页面显示新的计数。

## 副作用

副作用是指渲染 UI 之外的操作，例如请求接口、订阅事件、操作浏览器 API、设置定时器等。

`useEffect` 用于处理副作用。理解 `useEffect` 的关键是依赖数组：依赖变化时副作用会重新执行。如果依赖写错，可能导致重复请求、状态不同步或无限循环。

## 状态管理

小组件内部状态可以用 `useState`。跨多个组件共享的状态可以先考虑状态提升或 Context。更复杂的应用可能需要 Zustand、Redux、Pinia 等状态管理库。

状态管理的重点不是选库，而是区分哪些状态是本地状态、哪些是页面状态、哪些是服务端数据缓存、哪些是全局业务状态。

## 常见误区

第一个误区是把所有数据都放进全局状态。这样会让状态来源混乱，组件之间产生不必要耦合。

第二个误区是滥用 `useEffect`。很多派生数据可以直接通过计算得到，不需要放进 effect 再 setState。

第三个误区是过早优化。`useMemo` 和 `useCallback` 不是默认必须使用，只有在计算昂贵、引用稳定性影响子组件渲染或依赖判断时才有明显价值。

## 学习检查清单

- 能解释组件、props、state 和 JSX 的关系。
- 能写出一个带状态和事件的函数组件。
- 能说明 `useEffect` 适合处理什么问题。
- 能区分本地状态、共享状态和服务端数据。
- 能避免把所有状态都放进全局状态。

## 相关链接

- [[JavaScript 基础]]
- [[TypeScript]]
- [[前端性能优化]]
- [[前端测试]]

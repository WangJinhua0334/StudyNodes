

> [vuex 优秀笔记](https://xiabing.blog.csdn.net/article/details/80668263?fromshare=blogdetail&sharetype=blogdetail&sharerId=80668263&sharerefer=PC&sharesource=Happy_lifer&sharefrom=from_link)

>Vuex 是一个专为 Vue 开发的应用程序的**状态管理模式**，它采用**集中式存储**管理应用的所有组件的状态，并以相应的规则保证状态以一种可预测的方式发生变化

Vuex 是一个专为 Vue 开发的应用程序的**状态管理模式**，它采用**集中式存储**管理应用的所有组件的状态，并以相应的规则保证状态以一种可预测的方式发生变化

> 优点

Vuex状态管理跟使用传统全局变量的不同之处：
- `Vuex的状态存储是响应式的`： 当你的组件使用到了这个 Vuex 的状态，一旦它改变了，所有关联的组件都会自动更新相对应的数据，这样开发者省事很多。
- `不能直接修改Vuex的状态`： 如果是个全局对象变量，要修改很容易，但是在 Vuex 中不能这样做，想修改就得使用 Vuex 提供的唯一途径：显示地提交（commint）mutations来实现修改。这样做的好处就是方便我们跟踪每一个状态的变化，在开发过程中调试的时候，非常实用。


## 5.1 简单入门

### 1. 安装 Vuex
```
npm install vuex --save
```


### 2. 引用Vuex

在App.vue 文件中：
```
import Vue from `vue`
import Vuex from `vuex`
Vue.use(Vuex)
```

### 3. 创建仓库Store

要使用 Vuex，我们要创建一个实例 `store`，我们称之为仓库，利用这个仓库 `store` 来对我们的状态进行管理。
```
 //创建一个 store
 const store = new Vuex.Store({});
```

## 5.2 包含的模块

### 1. State 模块

state 声明并初始化了项目中全局使用的数据


- State：声明并初始化项目中全局使用的数据。
- Mutations：存放用于修改 state 数据的方法
	- 只存放用于`同步修改数据`的方法
	- 每个方法接收两个形参：
		- `state`：object 类型（仓库中的数据）
		- `payload`（可选）：任意类型，用于修改数据的数据源
	- 函数不需要 return，所有的操作都是基于 state 直接修改

- Actions：存放用于修改 state 数据的方法
	- 只存放同于**异步**修改数据的方法
	- 每个方法接收俩个形参，依次是：
	    - context：object，指的是仓库对象（上下文对象）（由于 Actions内部的方法不能直接操作 state，故传入的是 context不是 state）
	    - payload：any类型，用于修改数据的数据源（可选）

- Getters：允许组件从 store 中获取数据，mapGetters 辅助函数仅仅是将 store 中的 getter 映射到局部计算属性。
	- 

- Module：可以将 store 分割成模块（module）。每个模块拥有自己的 state、mutation、action、getter、甚至是嵌套子模块




---

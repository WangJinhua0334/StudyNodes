
# 一、简单入门

1. 安装

```
npm install vue-router@4
```

2. 

3. 在 `main.js`中引入`vue-router`

```

```



#  二、

## 2.1 `<router-link>`讲解
`<router-link>` 是 Vue Router 提供的一个组件，用于在 Vue 应用中创建导航链接。它使得页面之间的导航更加容易，并且支持路由的前进与后退，而不需要手动处理浏览器的历史记录。下面是一些常用的 `<router-link>` 属性：

### 常用属性

1. **to**
   - 类型: `string | Location`
   - 描述: 表示目标路由的链接。可以是一个字符串路径（例如 `/user`）或者一个描述路由的对象（例如 `{ path: '/user', query: { id: 123 }}`）。
   
2. **replace**
   - 类型: `boolean`
   - 默认值: `false`
   - 描述: 设置为 `true` 时，点击链接后将使用新地址替换当前历史记录条目，而不是添加一个新的记录。
> [[router-link 中的 replace属性讲解]]

3. **append**
   - 类型: `boolean`
   - 默认值: `false`
   - 描述: 设置为 `true` 时，在当前路径后追加 `to` 属性指定的路径，而非完全替代。


4. **tag**
   - 类型: `string`
   - 默认值: `"a"`
   - 描述: 自定义渲染的标签类型。默认情况下，`<router-link>` 渲染为 `<a>` 标签，但你可以通过此属性指定其他标签如 `'div'` 或 `'button'` 等。

5. **active-class**
   - 类型: `string`
   - 默认值: `"router-link-active"`
   - 描述: 当链接激活时应用的 CSS 类名。可以通过这个属性自定义激活时使用的样式类。

6. **exact**
   - 类型: `boolean`
   - 默认值: `false`
   - 描述: 设置为 `true` 以启用精确匹配模式。如果启用，则只有当位置完全匹配时才会应用 `active-class` 和默认的激活状态。

7. **event**
   - 类型: `string | Array<string>`
   - 默认值: `"click"`
   - 描述: 触发导航的事件名称或数组。默认是点击事件，但也可以设置为其他事件如 `mouseover`。



8. **ariaCurrentValue**
   - 类型: `string`
   - 默认值: `"page"`
   - 描述: 当链接激活时应用于元素上的 ARIA 属性 `aria-current` 的值。

### 示例

```vue
<router-link 
  to="/profile" 
  tag="button" 
  active-class="custom-active-class" 
  exact
>
  Go To Profile
</router-link>
```

在这个例子中：
- `to="/profile"` 指定了导航的目标路径。
- `tag="button"` 将 `<router-link>` 渲染为一个按钮而不是默认的 `<a>` 标签。
- `active-class="custom-active-class"` 定义了当链接激活时应用的自定义CSS类。
- `exact` 确保只有当路径完全匹配 `/profile` 时才应用激活样式。

这些属性提供了灵活性和控制力，使得开发者可以根据需要定制链接的行为和外观。

## 2.2 `<router-view>`讲解

`<router-view> </router-view>`是 Vue Router 中的一个关键组件，它在你的 Vue 应用中扮演着非常重要的角色。这个组件用于渲染与当前 URL 匹配的组件。你可以把它想象成一个占位符，Vue Router 会根据当前路由将相应的组件加载到这个位置。

`<router-view>`标签有如下属性：
1. **name**：字符串类型。允许你命名视图，当你有多个视图时非常有用。默认情况下，没有指定名称的 `<router-view>` 名称为 `default`。使用命名视图可以在同一时刻展示多个视图，这在布局设计中特别有用。
	1. **定义路由配置**： 首先，在你的路由配置文件（通常是 `router/index.js` 或类似的文件）中为每个需要命名的视图指定一个名称，并关联相应的组件。例如：
    ```
	const routes = [
      {
        path: '/',
        components: { // 注意这里使用的是 'components' 而不是 'component'
          default: Home, // 默认视图对应 Home 组件
          a: Sidebar,    // 名为 'a' 的视图对应 Sidebar 组件
          b: Header      // 名为 'b' 的视图对应 Header 组件
        }
      }
    ];
    ```
    
	2. **在模板中使用 `<router-view>`**： 接下来，在你的 Vue 模板中，你可以通过 `name` 属性来指定哪个组件应该渲染到哪个位置。例如：
    ```
    <div>
      <!-- 这里会渲染与 'default' 关联的组件 -->
      <router-view></router-view>
    
      <!-- 这里会渲染与 'a' 关联的组件 -->
      <router-view name="a"></router-view>
    
      <!-- 这里会渲染与 'b' 关联的组件 -->
      <router-view name="b"></router-view>
    </div>
    ```
   
2. **keep-alive**：虽然这不是 `<router-view>` 的直接属性，但你可以将 `<router-view>` 包裹在 `<keep-alive>` 标签内使用，以缓存不活动的组件实例，而不是销毁它们。这对于需要保持组件状态或避免重复初始化的情况很有用。
   示例：
   ```html
   <keep-alive>
     <router-view></router-view>
   </keep-alive>
   ```

3. **transition** 和 **mode**：通过将 `<router-view>` 放置在 `<transition>` 组件内部，可以为进入/离开的视图添加过渡效果。你可以指定过渡的模式（如 `in-out` 或 `out-in`），来进一步控制动画的行为。

   示例：
   ```html
   <transition mode="out-in">
     <router-view></router-view>
   </transition>
   ```

4. **key**：为了强制 `<router-view>` 重新渲染（例如，当路由参数变化时），你可以给 `<router-view>` 添加一个唯一的 `key` 属性。这样，当 `key` 变化时，Vue 会认为这是一个新的组件并触发重新渲染。

   示例：
   ```html
   <router-view :key="$route.fullPath"></router-view>
   ```

## 2.3  Vue Router对象讲解

`router` 对象是 Vue Router 的核心部分，它负责管理应用的路由系统。通过 `router` 对象，你可以定义路由规则、导航到不同的页面、获取当前路由信息等。

当然可以，让我们详细讲解一下 Vue Router 中 `router` 对象的关键内容及其方法。

### 2.3.1. 核心属性

- **mode**: 定义路由的工作模式。Vue Router 支持三种模式：
  - `"hash"`：使用 URL hash 值来模拟一个完整的 URL，当 URL 改变时，页面不会重新加载。
  - `"history"`：依赖 HTML5 History API，允许你更改浏览器的地址栏而不触发页面刷新。
  - `"abstract"`：支持非浏览器环境下的路由管理（例如在 Node.js 环境中）。

- **routes**: 这是你的路由配置数组，定义了所有应用中的路由映射规则。每个路由规则通常包含 `path`（路径）、`component`（组件）、`name`（可选的名字标识符）等信息。它还可以包括嵌套路由、重定向规则等。

### 2.3.2. 导航方法

在 Vue Router 中，导航方法主要用于控制页面的跳转以及管理浏览器历史记录。

- **push(location)**: 导航到一个新的URL地址，并将这次导航加入历史记录栈中。`location` 可以是一个字符串或描述目标位置的对象。
  
- **replace(location)**: 类似于 `push` 方法，但会替换当前的历史记录条目而不是添加新的记录。
  
- **go(n)**: 在浏览器历史记录中前进或后退 n 步。
  
- **back()**: 等同于调用 `router.go(-1)`，即返回到上一页面。
  
- **forward()**: 等同于调用 `router.go(1)`，即前进到下一个页面。

### 2.3.3. 路由匹配相关的方法

在 Vue Router 中，导航方法主要用于控制页面的跳转以及管理浏览器历史记录。

- **getMatchedComponents(location?)**: 返回与给定路由位置相匹配的所有组件数组。如果未提供 `location` 参数，则默认使用当前的路由位置。
  
- **resolve(location, current?, append?)**: 解析给定的位置对象并返回一个包含完整解析后的 URL 的对象。这个方法对于处理复杂导航逻辑特别有用。

### 2.3.4. 动态路由管理

- **addRoute(route | name, route)**: 允许你在应用运行时动态地添加新的路由记录。这在需要根据用户权限或其他条件动态调整可用路由的情况下非常有用。
> 和`push(location)`方法的区别： `addRoute()` 目的是修改路由配置，即动态增加路由；而 `push()` 的目的是执行页面跳转，即导航到指定的路由。

- **removeRoute(name)**: 根据路由名称移除一条路由记录。
  
- **hasRoute(name)**: 检查是否存在指定名称的路由。
  
- **getRoutes()**: 获取一个包含所有路由记录的数组，可用于遍历和检查所有已注册的路由。

### 2.3.5. 导航守卫

导航守卫（Navigation Guards）是 Vue Router 提供的一种机制，用于在导航触发时执行特定逻辑，比如权限验证、页面加载状态管理等。它们允许你在跳转前、跳转过程中以及跳转完成后执行一些操作或判断，从而控制路由的导航行为。Vue Router 支持三种类型的导航守卫：**全局前置守卫**、**路由独享的守卫**和**组件内的守卫**。

#### 1. 全局的守卫
- **全局前置守卫**
	- **定义**：通过`router.beforeEach`注册，它会在每次路由跳转前触发
	- **用途**：可以用来做权限验证、设置页面标题等。
	- **参数**:
	    - `to`: 即将进入的目标路由对象。
	    - `from`: 当前导航正要离开的路由对象。
	    - `next`: 必须调用此函数来resolve守卫。可以传递参数给 `next` 来控制导航行为：
	        - `next()`: 继续导航。
	        - `next(false)`: 中断当前导航。
	        - `next('/path')` 或 `next({ path: '/path' })`: 重定向到不同的地址。
	        - `next(error)`: 如果传递了一个 `Error` 实例给 `next`，则导航会被终止，并且错误会被传递给路由器的 `errorCallback`。
- **全局解析守卫**
	- **定义**：通过`router.beforeResolve`注册，它在导航被确认之前触发，但在所有组件内守卫和异步路由组件被解析之后触发
	- **使用场景**: 适合于需要确保一些异步操作（例如数据获取、权限验证等）完成后才能进行页面跳转的情况。与 `beforeEach` 不同的是，`beforeResolve` 只有在所有的异步任务都已完成之后才会触发。
	- **参数**：同 `beforeEach`，包括 `to`, `from`, 和 `next`。

- **全局后置守卫**
	- **定义**：使用 `router.afterEach` 注册，在导航成功完成后触发。
	- **使用场景**：常用于更新页面标题、分析页面访问等不需要中断导航的操作。
	- **参数**：参数只有`to`、`from`，没有`next`


####  2. 路由独享的守卫

路由独享的守卫是指直接在路由配置中定义的导航守卫，仅适用于特定的路由。这种守卫允许你针对某些特定路由添加额外的逻辑处理，如权限验证或数据预加载等，而不需要对整个应用的所有路由都应用相同的规则。Vue Router 支持的路由独享守卫主要是 `beforeEnter` 守卫。
- **定义**: 在路由配置对象中通过 `beforeEnter` 字段定义。
- **作用**: 仅当导航到该特定路由时触发，可以用来执行一些特定于该路由的操作，比如权限检查或者数据获取。
- **参数**:
    - `to`: 即将进入的目标路由对象。
    - `from`: 当前导航正要离开的路由对象。
    - `next`: 必须调用此函数来 resolve 守卫。通过传递不同的参数给 `next` 函数，可以控制导航行为：
        - `next()`: 继续导航到下一个位置。
        - `next(false)`: 中断当前导航。
        - `next('/path')` 或 `next({ path: '/path' })`: 重定向到不同的地址。
        - `next(error)`: 如果传递了一个 `Error` 实例给 `next`，则导航会被终止，并且错误会被传递给路由器的 `errorCallback`。


#### 3. 组件内的守卫

组件内的守卫是 Vue Router 提供的一种机制，允许你在特定的组件内控制路由导航的行为。这些守卫直接在组件内部定义，并针对该组件生效。它们对于处理组件级别的逻辑特别有用，比如数据获取、权限验证等。以下是三种主要的组件内的守卫：

- **`beforeRouteEnter`**
	- **使用**：在渲染该组件对应的路由被确认前调用，并且不能访问 `this`，因为当守卫执行时，组件实例尚未创建。可以通过传给 `next` 的回调获得组件实例。
	- **参数**：
		- `to`: 即将进入的目标路由对象。
		- `from`: 当前导航正要离开的路由对象。
		- `next`: 必须调用此函数来 resolve 守卫。可以通过给 `next` 函数传递一个回调来访问即将创建的组件实例。
  
- **`beforeRouteUpdate`**
	- **使用**：在当前路由改变但该组件被复用时调用。举例来说，对于一个带有动态参数的路径 `/foo/:id`，在 `/foo/1` 和 `/foo/2` 之间导航时，由于会重用已有的组件实例，因此可以在现有组件中复用此钩子来响应数据变化。
	- **参数**：
		- `to`: 即将进入的目标路由对象。
		- `from`: 当前导航正要离开的路由对象。
		- `next`: 必须调用此函数来 resolve 守卫。可以通过给 `next` 函数传递一个回调来访问即将创建的组件实例。

- **`beforeRouteLeave`**: 导航离开该组件对应的路由时调用。可用于阻止用户意外离开未保存编辑的页面等情况。
	- **定义**：导航离开该组件对应的路由时调用。可用于提示用户保存未保存的更改或确认是否真的要离开当前页面。
	- **参数**：
		- `to`: 即将进入的目标路由对象。
		- `from`: 当前导航正要离开的路由对象。
		- `next`: 必须调用此函数来 resolve 守卫。可以通过给 `next` 函数传递一个回调来访问即将创建的组件实例。

## 2.4 路由规则

Vue Router 的路由规则定义了应用如何响应不同的 URL 路径，以及当匹配到这些路径时应渲染哪些组件。

### 1. 基础路由配置
每个路由规则是一个对象，至少需要包含 `path` 和 `component` 属性：

```
const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About }
];
```

- **path**: 定义路由的路径模式。
- **component**: 当路径匹配时要渲染的组件。

### 2. 动态路径参数

使用动态路径参数（以冒号开头）来创建带有可变段的路径：

```
{ path: '/user/:id', component: User }
```

在组件内可以通过 `$route.params.id` 访问这个参数值。例如：

```
export default {
  created() {
    console.log(this.$route.params.id); // 输出当前用户ID
  }
};
```

### 3. 路由命名

给路由命名可以使导航更加方便和直观：
```
{ path: '/user/:id', name: 'user', component: User }
```

使用名称进行导航：
```
router.push({ name: 'user', params: { id: 123 }});
```

### 4. 别名

为路由设置别名，使得同一个组件可以响应多个路径：
```
{ path: '/a', component: A, alias: '/b' }
```

这样，访问 `/a` 和 `/b` 都会显示组件 `A` 的内容。

### 5. 嵌套路由

适用于具有层次结构的应用界面，通过 `children` 属性定义子路由：
```
const routes = [
  {
    path: '/user/:id',
    component: User,
    children: [
      {
        // UserProfile 将在 /user/:id/profile 下渲染
        path: 'profile',
        component: UserProfile
      }
    ]
  }
];
```

>注意：子路由的路径不需要加斜杠前缀。

### 6. 路由元信息

通过 `meta` 字段添加自定义元信息，可用于存储任意数据，比如权限控制所需的标志位：

```
{ path: '/admin', component: Admin, meta: { requiresAuth: true }}
```

可以在导航守卫中检查这些元信息：

```
router.beforeEach((to, from, next) => {
  if (to.matched.some(record => record.meta.requiresAuth)) {
    // 权限验证逻辑
  }
  next();
});
```

### 7. 重定向和别名

**重定向**用于自动将一个路径跳转到另一个路径：
```
{ path: '/a', redirect: '/b' }
```

**别名**允许一个路径有多个URL：
```
{ path: '/a', component: A, alias: '/b' }
```


## 2.5 路由匹配

在 Vue Router 中，路由匹配是指根据当前浏览器的 URL 来决定渲染哪个组件或执行哪些操作的过程。Vue Router 使用定义好的路由规则来解析 URL，并找到与之匹配的路由配置。以下是关于路由匹配的一些关键概念和细节：

### 1. 路由匹配过程

1. **路径匹配**: 根据 `path` 属性值来匹配当前 URL。Vue Router 支持静态路径、动态路径参数、通配符等不同形式的路径。

2. **嵌套路由匹配**: 如果使用了嵌套路由，Vue Router 会递归地检查每个层级的路由配置，直到找到最深层级的匹配。

3. **导航守卫**: 在匹配过程中，可以使用全局前置守卫 (`beforeEach`)、路由独享的守卫 (`beforeEnter`) 和组件内的守卫 (`beforeRouteEnter`, `beforeRouteUpdate`, `beforeRouteLeave`) 来控制或修改导航行为。

4. **异步组件加载**: 如果路由配置中指定了异步加载的组件，Vue Router 会在匹配到该路由时自动加载对应的组件。



### 2. 静态路径匹配

最基本的路由匹配是基于静态路径的匹配：

```javascript
const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About }
];
```

当用户访问 `/` 或 `/about` 时，Vue Router 将分别渲染 `Home` 和 `About` 组件。

### 3. 动态路径参数

通过在路径中添加冒号（`:`）前缀来定义动态段，允许捕获 URL 中的部分作为参数。

```javascript
{ path: '/user/:id', component: User }
```

例如，访问 `/user/123` 会匹配此规则，并且可以通过 `$route.params.id` 获取 `'123'`。

### 4. 可选参数

通过在参数后加问号（`?`），可以让该参数成为可选项。

```javascript
{ path: '/user/:id?', component: User }
```

这意味着 `/user/` 和 `/user/123` 都能匹配这条规则。

### 5. 正则表达式

可以在路径参数中使用正则表达式限制参数格式。

```javascript
{ path: '/user/:id(\\d+)', component: User }
```

这里的 `(\\d+)` 表示 `id` 参数必须是一个或多个数字。

### 6. 通配符

用于处理未定义的路径，通常用来显示404页面。

```javascript
{ path: '*', component: NotFound }
```

任何未被其他路由规则匹配的路径都将由这个规则处理。

### 7. 嵌套路由匹配

嵌套路由允许你定义具有层次结构的应用界面。父级路由可以包含子路由，子路由的路径不需要再包含父级路径部分。

```javascript
{
  path: '/user/:id',
  component: User,
  children: [
    { path: 'profile', component: UserProfile }, // 匹配 /user/:id/profile
    { path: 'posts', component: UserPosts }     // 匹配 /user/:id/posts
  ]
}
```

这里，子路由 `profile` 和 `posts` 的 `path` 相对父级路径 `/user/:id` 定义。

### 8. 导航守卫对匹配的影响

- **全局前置守卫** (`beforeEach`)：在每次路由跳转前触发，可用于权限验证、设置页面加载状态等。
- **路由独享的守卫** (`beforeEnter`)：仅当导航到特定路由时触发，适用于需要针对具体路由进行额外逻辑处理的情况。
- **组件内的守卫** (`beforeRouteEnter`, `beforeRouteUpdate`, `beforeRouteLeave`)：允许你在组件级别控制导航行为。

这些守卫可以根据条件阻止或改变导航行为，从而影响最终的路由匹配结果。

### 总结

Vue Router 的路由匹配机制非常灵活，支持多种路径模式以适应不同的应用需求。通过合理配置静态路径、动态路径参数、正则表达式、通配符以及嵌套路由，你可以构建出复杂而有序的单页应用导航系统。同时，利用导航守卫，还可以进一步增强路由的安全性和用户体验。 

请注意，为了确保所有可能的路径都能正确匹配，特别是当你使用 HTML5 History 模式时，你需要适当地配置你的服务器端设置，以便将所有请求指向你的应用入口文件（通常是 `index.html`），这样 Vue Router 才能接管并正确地匹配和渲染相应的组件。如果服务器端没有正确配置，直接访问某个深层链接可能会导致 404 错误。











## 2.6 路由传参

在 Vue Router 中，路由传参是一个非常重要的功能，它允许你在不同的页面或视图之间传递数据。Vue Router 提供了几种不同的方式来实现路由传参，主要包括通过路径参数（动态路由）、查询参数以及编程式导航时直接传递参数等方式。

### 1. 动态路由参数

动态路由参数是通过在路由的 `path` 中使用冒号（`:`）前缀定义的变量来实现的。这种方式非常适合用于需要根据某个ID或其他标识符来加载特定资源的场景。

#### 配置示例
```javascript
const routes = [
  { path: '/user/:id', component: User }
]
```
在这个例子中，`:id` 是一个动态段，表示这部分路径可以是任何值。

#### 访问参数

在组件内部，你可以通过 `$route.params` 来访问这些参数：
```javascript
export default {
  created() {
    console.log(this.$route.params.id); // 输出当前用户ID
  }
}
```

### 2. 查询参数

查询参数是URL中`?`后面的部分，通常以键值对的形式出现（如`/user?id=123`）。它们不会影响路由匹配结果，但可以在不改变路由配置的情况下轻松地传递额外信息。

#### 编程式导航示例

```javascript
this.$router.push({ path: '/user', query: { id: 123 }})
```
这将导致 URL 变为 `/user?id=123`。

#### 访问查询参数

在组件内部，可以通过 `$route.query` 来访问这些参数：
```javascript
export default {
  created() {
    console.log(this.$route.query.id); // 输出 '123'
  }
}
```

### 3. 命名路由与参数传递

当使用命名路由时，可以通过 `params` 或 `query` 直接传递参数。

#### 配置示例
```javascript
const routes = [
  { 
    path: '/user/:id', 
    name: 'user', 
    component: User 
  }
]
```

#### 编程式导航示例

- 使用 `params`:
```javascript
this.$router.push({ name: 'user', params: { id: 123 }})
```

### 4. Props 传递

为了更简洁地向组件传递参数，Vue Router 支持直接通过 `props` 将参数作为属性传递给组件。

#### 配置示例
```javascript
const routes = [
  { path: '/user/:id', component: User, props: true }
]
```
设置 `props: true` 后，所有路径参数（路由参数）将会作为 props 传递给 `User` 组件。

#### 在组件中接收 props

```javascript
export default {
  props: ['id'],
  created() {
    console.log(this.id); // 输出当前用户ID
  }
}
```

这种方式不仅限于路径参数，也可以结合函数使用来决定如何转换或添加额外的 props。

### 总结

Vue Router 提供了多种灵活的方式来进行路由传参，包括动态路由参数、查询参数、命名路由参数传递以及通过 `props` 直接传递参数到组件。选择哪种方式取决于具体的应用场景和需求。合理利用这些传参方法，可以使你的应用更加动态和响应式。






